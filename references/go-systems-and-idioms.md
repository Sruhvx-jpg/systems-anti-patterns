# Go Systems Idioms & Safety

Domain: Go control-flow hygiene (line of sight), minimal scaffolds, config/secret expansion, slice bounds after stripping, `database/sql` cursors, `pgzip`/compression writer leaks, and validation/normalization separation.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `GO-01` | [Pure Left-Margin Guard Clauses](#go-01-pure-left-margin-guard-clauses-zero-else-after-err--nil) | No `else` after `if err != nil`; keep happy path on left margin |
| `GO-02` | [Zero Mock Route Pollution](#go-02-zero-mock-route-pollution) | Minimal baseline skeletons only; zero dummy CRUD endpoints |
| `GO-03` | [Double Expansion & Re-Interpolation Pitfall](#go-03-double-expansion--re-interpolation-pitfall-opaque-secret-invariant) | Never pipe resolved secrets through a second expander (`os.ExpandEnv`) |
| `GO-04` | [Unchecked Indexing After BOM / Whitespace Stripping](#go-04-unchecked-indexing-after-bom--whitespace-stripping) | Guard `len(cleanData) == 0` before indexing `[0]` |
| `GO-05` | [Database Row Iteration Error Propagation](#go-05-database-row-iteration-error-propagation-rowserr--defer-rowsclose) | Pair `defer rows.Close()` with `rows.Err()` after every loop |
| `GO-06` | [Deferred Cleanup for Stream / Compression Writers](#go-06-deferred-cleanup-for-stream--compression-writers-pgzip-leak) | Always `defer w.Close()` and skip compression on `HEAD`/`OPTIONS` |
| `GO-07` | [Separate Normalization from Validation](#go-07-separate-normalization-from-validation-zero-inline-normalization-duplication) | Extract pure normalization helpers instead of duplicating inline transforms |

---

## `GO-01`: Pure Left-Margin Guard Clauses (Zero `else` After `err != nil`)

* **The Pitfall**: Nesting the happy path inside an `else` block after checking `if err != nil`.
* **The Rule**: Return or handle errors immediately on the left margin and keep the happy path unindented.

```go
// BAD: Nested happy path
val, err := doSomething()
if err != nil {
    log.Error(err)
} else {
    process(val)
}

// GOOD: Left-margin line of sight
val, err := doSomething()
if err != nil {
    return fmt.Errorf("doSomething: %w", err)
}
process(val)
```

---

## `GO-02`: Zero Mock Route Pollution

* **The Pitfall**: Generating mock CRUD routes, fake user models, or dummy endpoints in baseline skeletons.
* **The Rule**: Production scaffolds must contain only the minimal baseline skeleton (config, router wiring, telemetry). Zero fake sample endpoints.

---

## `GO-03`: Double Expansion & Re-Interpolation Pitfall (Opaque Secret Invariant)

* **Observed In**: Grafana plugins, BanyanDB, Go systems services.
* **The Pitfall**: Running an interpolation engine (e.g., `setting.ExpandVar` for `$__file{}`, `$__env{}`) and then blindly piping the expanded string into a secondary general-purpose expander (e.g., `os.ExpandEnv(expanded)`).
* **Why It Breaks**: If a resolved secret (password, API key, JWT) contains literal `$` characters (e.g., `Pa$sw0rd` / `P@$$w0rd`), the secondary pass interprets `$sw0rd` as an empty environment variable and silently truncates the secret.
* **The Rule**:
  - Treat resolved expansion output as **opaque literals**.
  - Never run a second expansion pass over the output of a prior resolver.
  - If bare variables (`$VAR`) must be supported alongside braced expanders (`$__file{}`), skip the secondary expander whenever the first pass resolved a variable.

```go
// BAD: Blindly piping resolved secrets into a secondary expansion pass
func ResolveConfig(raw string) string {
    expanded := customResolver.Expand(raw) // e.g. resolves "$__file{/etc/secret}" to "P@$$w0rd"
    return os.ExpandEnv(expanded)          // BUG: interprets "$w0rd" as empty env var -> truncates to "P@"!
}

// GOOD: Treat resolved expansion output as opaque literals
func ResolveConfig(raw string) string {
    if isCustomTemplate(raw) {
        return customResolver.Expand(raw) // Do not run a second expansion pass!
    }
    return os.ExpandEnv(raw)
}
```

---

## `GO-04`: Unchecked Indexing After BOM / Whitespace Stripping

* **The Pitfall**: Calling `StripBOMFromBytes(data)` or `bytes.TrimSpace(data)` and immediately indexing `cleanData[0]` to inspect headers or magic bytes.
* **Why It Breaks**: Empty files or BOM-only files (`0xEF, 0xBB, 0xBF`) return `[]byte{}` with length 0. Unconditionally indexing `cleanData[0]` triggers an immediate runtime panic `index out of range [0] with length 0`, crash-looping daemons and sync workers.
* **The Rule**: Always guard slice indexing with a `len == 0` check after stripping or decoding.

```go
// BAD: Unconditionally indexing index 0 after stripping
cleanData := StripBOMFromBytes(data)
if cleanData[0] == '{' { // CRASH: panic: index out of range [0] with length 0
    return parseJSON(cleanData)
}

// GOOD: Always guard slice length before indexing
cleanData := StripBOMFromBytes(data)
if len(cleanData) == 0 {
    return nil, ErrEmptyOrInvalidPayload
}
if cleanData[0] == '{' {
    return parseJSON(cleanData)
}
```

---

## `GO-05`: Database Row Iteration Error Propagation (`rows.Err()` & `defer rows.Close()`)

* **The Pitfall**: Iterating database cursors (`for rows.Next()`) without checking `rows.Err()` after the loop.
* **Why It Breaks**: In Go `database/sql` and ORMs (xorm, gorm), `rows.Next()` returns `false` on both clean EOF **and** connection drops / cursor failures mid-query. Omitting `rows.Err()` causes functions to silently return truncated, partial data with a `nil` error.
* **The Rule**: Always pair `defer rows.Close()` with an explicit `rows.Err()` check immediately after the loop.

```go
// GOOD: Always check rows.Err() and defer rows.Close()
rows, err := db.QueryContext(ctx, query)
if err != nil {
    return nil, err
}
defer rows.Close()

for rows.Next() {
    if err := rows.Scan(&item); err != nil {
        return nil, err
    }
    items = append(items, item)
}
if err := rows.Err(); err != nil {
    return nil, fmt.Errorf("row iteration failed: %w", err)
}
return items, nil
```

---

## `GO-06`: Deferred Cleanup for Stream / Compression Writers (`pgzip` Leak)

* **The Pitfall**: Instantiating background-spawned stream writers (e.g., `pgzip.NewWriter(w)` which allocates channel workers per block) and calling `w.Close()` sequentially without `defer`, or wrapping requests that have no body (`HEAD`, `OPTIONS`).
* **Why It Breaks**: Handler panics, client resets (`ECONNRESET`), or bodyless HTTP methods bypass sequential `Close()` calls. Block listener goroutines remain blocked on channels indefinitely, permanently leaking ~2 MiB heap buffers per request until OOM.
* **The Rule**:
  - Always guarantee `Close()` via `defer func() { _ = w.Close() }()`.
  - Skip body-compression wrappers entirely for methods without response bodies (`HEAD`, `OPTIONS`).

---

## `GO-07`: Separate Normalization from Validation (Zero Inline Normalization Duplication)

* **The Pitfall**: Cramming inline field normalization (`strings.ToLower(strings.TrimSpace(string(x)))`) directly inside validation blocks and repeating it across multiple fields, or packing normalization, default enforcement, and per-item loop checks into one monolithic validator.
* **Why It Breaks**: Duplicated inline transforms drift across branches (one field trims/lowercases, another forgets), bloat cyclomatic complexity, and tangle input cleanup with validation logic so neither is readable or testable in isolation.
* **The Rule**: Extract repeated normalization into a dedicated pure helper called upfront before checking validity, and split per-item checks into their own helper.

```go
func normalizeAction(action PolicyAction) PolicyAction {
    return PolicyAction(strings.ToLower(strings.TrimSpace(string(action))))
}

func validateRule(rule *PolicyRule, index int) error {
    rule.Action = normalizeAction(rule.Action)
    if rule.Action != ActionAllow && rule.Action != ActionDeny {
        return fmt.Errorf("rules[%d].action %q is invalid", index, rule.Action)
    }
    return nil
}
```
