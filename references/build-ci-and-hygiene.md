# Build, CI & Code Hygiene

Domain: Makefile prerequisite ordering, Cargo workspace dependency hoisting, public API visibility (`pub const` surface hygiene), and structural complexity hygiene.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `CI-01` | [Makefile Dependency Gate Order](#ci-01-makefile-dependency-gate-order) | Declare explicit file target prerequisites before tool execution |
| `CI-02` | [Workspace Dependency Hoisting](#ci-02-workspace-dependency-hoisting) | Hoist shared Cargo deps to `[workspace.dependencies]` |
| `CI-03` | [Leaked Internal Visibility & `pub const` Pollution](#ci-03-leaked-internal-visibility--unnecessary-public-constants-pub-const-pollution) | Keep internal masks/lengths private or `pub(crate)` |
| `CI-04` | [Branch Accretion in Monolithic Entrypoints](#ci-04-branch-accretion-in-monolithic-entrypoints) | Extract self-contained subsystem branching into focused helpers |

---

## `CI-01`: Makefile Dependency Gate Order

* **The Pitfall**: Makefile targets like `make lint` running tools before verifying or compiling the tool binaries (e.g., running `buf lint` when `bin/buf` does not exist).
* **The Rule**: Declare explicit file target prerequisites (`lint: $(BIN_DIR)/buf`) so Make builds/downloads tool dependencies prior to execution.

---

## `CI-02`: Workspace Dependency Hoisting

* **The Pitfall**: Member crates hardcoding different minor versions of a core dependency (e.g., `object_store = "0.12"` in a subcrate while the workspace uses `0.13.2`).
* **The Rule**: Hoist shared dependencies to root `Cargo.toml` under `[workspace.dependencies]` and reference them in subcrates via `<crate>.workspace = true`.

---

## `CI-03`: Leaked Internal Visibility & Unnecessary Public Constants (`pub const` Pollution)

* **The Pitfall**: Exposing internal protocol framing lengths, intermediate buffer scratchpad sizes, or parser bitmasks as `pub const` (e.g., `pub const WS_ACCEPT_LEN: usize = 28;`) instead of private `const` or `pub(crate) const`.
* **Why It Breaks**: Unnecessary `pub` items permanently expand the crate's external Semver API surface. Downstream consumers can bind to internal implementation details, preventing future internal refactors, optimizations, or algorithmic changes without breaking public Semver contracts.
* **The Rule**:
  - Keep internal implementation constants, scratchpad capacities, and protocol bitmasks strictly private (`const FOO: usize = ...;`) or module/crate-scoped (`pub(crate) const`).
  - Only mark constants as `pub` if external callers explicitly require them in public function signatures, trait configurations, or public protocol negotiation types.

---

## `CI-04`: Branch Accretion in Monolithic Entrypoints

* **The Pitfall**: Bolting a new feature's or subsystem's branching logic—default resolution, config/path checks, mode switches, or guard clauses—inline into an already branch-heavy shared entrypoint (such as a top-level `Validate()`, initialization routine, or dispatcher) instead of isolating it in a dedicated helper.
* **Why It Breaks**:
  - **Compounding Cyclomatic Complexity**: Every appended `if`, `switch` branch, and boolean conjunction (`&&`/`||`) multiplies execution paths inside one function, elevating change risk (CRAP score) and cognitive load across unrelated concerns.
  - **Coupled Test Fixtures**: Testing the new subsystem's edge cases requires assembling and satisfying unrelated preconditions of the parent function (unrelated flags, policies, or runtime state), producing brittle fixtures or leaving branches uncovered.
* **The Rule**:
  - When adding a cohesive, self-contained block of conditionals touching a single subsystem's fields, extract it into a focused private helper (e.g., `validate<Subsystem>()` or `init<Subsystem>()`) and call it from the parent through a single guard clause.
  - Unit-test the extracted helper directly for its edge cases without constructing unrelated parent preconditions.
