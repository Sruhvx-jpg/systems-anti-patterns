# Rust Memory, Types & Allocation Safety

Domain: Rust `Drop` & allocator invariants, zero-copy buffers (`bytes::Bytes`), `.expect()` invariant contracts, `#[non_exhaustive]`, strong newtypes, `#[must_use]`, and `Arc<[T]>` pointer indirection.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `RUST-01` | [Panic During Unwinding & Custom Allocators](#rust-01-panic-during-unwinding--custom-allocators) | Zero panics in `Drop`; `abort()` on allocator corruption |
| `RUST-02` | [Zero-Copy Byte Slicing](#rust-02-zero-copy-byte-slicing) | Use `bytes::Bytes` / `BytesMut` instead of `.to_vec()` |
| `RUST-03` | [Bare `.unwrap()` Without Invariant Documentation](#rust-03-bare-unwrap-without-invariant-documentation) | Replace bare `.unwrap()` with `.expect("invariant")` |
| `RUST-04` | [Missing `#[non_exhaustive]` on Public Domain Types](#rust-04-missing-non_exhaustive-on-public-domain-structs--enums) | Guard public structs/enums against Semver breaks |
| `RUST-05` | [Primitive Obsession vs Strong Newtypes](#rust-05-primitive-obsession-vs-strong-newtypes) | Wrap domain IDs/URIs in validated zero-cost newtypes |
| `RUST-06` | [Silent Discard of Builders & Pure Types](#rust-06-silent-discard-of-builders--pure-types-missing-must_use) | Annotate builders, fluent methods, and error factories `#[must_use]` |
| `RUST-07` | [Double Indirection on Static Collections](#rust-07-double-indirection-on-static-collections-arcvect-vs-arct) | Use `Arc<[T]>` instead of `Arc<Vec<T>>` for immutable shared slices |

---

## `RUST-01`: Panic During Unwinding & Custom Allocators

* **The Pitfall**: Calling `panic!()` inside `Drop` implementations or custom memory allocators.
* **Why It Breaks**: Formatting error strings during panic unwinding triggers heap allocation. If the allocator is corrupted, formatting causes a double-panic and instant process crash.
* **The Rule**:
  - Zero panics in `Drop`.
  - If a low-level allocator encounters unrecoverable corruption, call `std::process::abort()` directly.

---

## `RUST-02`: Zero-Copy Byte Slicing

* **The Pitfall**: Calling `.to_vec()` or copying byte slices when passing buffers down storage/network pipelines.
* **The Rule**: Use `bytes::Bytes` / `BytesMut` for cheap reference-counted slicing (`bytes.slice(start..end)`).

---

## `RUST-03`: Bare `.unwrap()` Without Invariant Documentation

* **Observed In**: High-throughput network engines, routing runtimes, protocol parsers (Tokio, Actix-Web, Tower, Arrow-DataFusion).
* **The Pitfall**: Calling `.unwrap()` on `Option` or `Result` without documenting why failure is impossible.
* **Why It Breaks**: Production stack traces only print `called Option::unwrap() on a None value` with zero insight into the violated engineering contract, and future refactors silently break hidden assumptions.
* **The Rule**: Replace bare `.unwrap()` with `.expect(...)` articulating the exact safety invariant.

```rust
// BAD: Unwrapping without documenting why it cannot fail
let fallback_response = Response::builder()
    .status(StatusCode::INTERNAL_SERVER_ERROR)
    .body(Bytes::from(r#"{"error":"Internal Error"}"#))
    .unwrap();

// GOOD: Explicit, assertable engineering invariant
let fallback_response = Response::builder()
    .status(StatusCode::INTERNAL_SERVER_ERROR)
    .body(Bytes::from(r#"{"error":"Internal Error"}"#))
    .expect("static fallback response template contains only valid status and body invariants");
```

---

## `RUST-04`: Missing `#[non_exhaustive]` on Public Domain Structs & Enums

* **The Pitfall**: Exposing library structs with public fields or public enums without `#[non_exhaustive]`.
* **Why It Breaks**: Adding a field or enum variant breaks external exhaustive pattern matches (`let QueryPlanMetadata { query_id, execution_time_ms } = plan;`) and permits direct struct literal construction bypassing constructors and future invariants, turning minor releases into Semver breaking changes.
* **The Rule**: Annotate publicly exposed structs with public fields and public enums with `#[non_exhaustive]`, forcing consumers to use factory constructors and wildcard matches (`..` / `_ =>`).

```rust
// GOOD: Protect public types against breaking expansions
#[non_exhaustive]
#[derive(Debug, Clone, Serialize)]
pub struct QueryPlanMetadata {
    pub query_id: String,
    pub execution_time_ms: u64,
}

#[non_exhaustive]
#[derive(Debug, thiserror::Error)]
pub enum EngineError {
    #[error("I/O failure: {0}")]
    Io(#[from] std::io::Error),
    #[error("Parse error: {0}")]
    Parse(String),
}
```

---

## `RUST-05`: Primitive Obsession vs Strong Newtypes

* **The Pitfall**: Passing raw primitive types (`String`, `u64`) across domain boundaries (table names, partition IDs, storage paths, resource IDs).
* **Why It Breaks**: Arguments sharing the same primitive type are easily transposed at call sites with zero compiler diagnostics, and validation logic must be repeated at every leaf function.
* **The Rule**: Wrap domain identifiers in zero-cost newtype tuple structs (`pub struct TableName(pub String);`) and enforce validation in constructor methods.

```rust
// BAD: Transposing partition_id and storage_path compiles cleanly
pub fn register_partition(table_name: String, partition_id: String, storage_path: String, max_bytes: u64) -> Result<(), Error> { ... }

// GOOD: Zero-cost tuple struct newtypes with constructor validation
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct TableName(pub String);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct StorageUri(pub String);

impl TableName {
    pub fn new(raw: impl Into<String>) -> Result<Self, ValidationError> {
        let name = raw.into();
        if name.is_empty() || name.contains('/') || name.contains("..") {
            return Err(ValidationError::InvalidTableName);
        }
        Ok(Self(name))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}
```

---

## `RUST-06`: Silent Discard of Builders & Pure Types (Missing `#[must_use]`)

* **The Pitfall**: Omitting `#[must_use]` on builder structs, chained configuration methods, and pure constructor/error factories.
* **Why It Breaks**: Callers accidentally discard newly modified builders (e.g., `builder.header(...)` without reassigning) or newly constructed error values with zero compiler warnings.
* **The Rule**: Annotate builder structs, fluent methods, and error factories with `#[must_use = "message explaining consumption invariant"]`.

```rust
// GOOD: Annotate builders and pure constructors with #[must_use]
#[must_use = "builders do nothing unless .finish() or .body() is called"]
pub struct RequestBuilder { ... }

impl RequestBuilder {
    #[must_use = "this returns the modified builder without modifying the original in-place"]
    pub fn header(mut self, k: HeaderName, v: HeaderValue) -> Self { ... }
}

impl ApiError {
    #[must_use = "constructing an error does nothing unless returned or converted into a response"]
    pub fn bad_request(message: impl Into<String>) -> Self { ... }
}
```

---

## `RUST-07`: Double Indirection on Static Collections (`Arc<Vec<T>>` vs `Arc<[T]>`)

* **The Pitfall**: Storing static, read-only collections as `Arc<Vec<T>>`.
* **Why It Breaks**: Forces two pointer hops on every access (`Arc` -> heap `Vec` header -> contiguous elements buffer) and wastes 8 bytes on an unused `capacity` field.
* **The Rule**: Use `Arc<[T]>` for immutable shared collections (`targets.into()`), flattening to a single contiguous allocation and single pointer hop.

```rust
// BAD: Double pointer indirection for an immutable shared collection
pub struct Dispatcher {
    targets: Arc<Vec<TargetServer>>,
}

// GOOD: Flatten into a boxed slice inside Arc
pub struct Dispatcher {
    targets: Arc<[TargetServer]>,
}

impl Dispatcher {
    pub fn new(targets: Vec<TargetServer>) -> Self {
        Self { targets: targets.into() }
    }
}
```
