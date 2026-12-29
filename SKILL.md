---
name: systems-and-code-audit
description: Systems anti-patterns, bug detection, and code improvement auditor. Use when reviewing, refactoring, writing, or auditing Rust, Go, TypeScript, cloud storage (S3/object store), async/concurrency, networking/RFC protocols, API/auth/serialization, or build/CI code. Routes to domain-specific reference files for progressive loading.
---

# Systems & Code Audit (Anti-Patterns & Improvement Auditing)

Unified skill hub for finding anti-patterns, bugs, spec violations, and structural code improvements across **Rust**, **Go**, **TypeScript**, and **Build/CI**, learned from maintainer reviews and production incidents (Apache Iceberg, Actix-Web, BanyanDB, OpenDAL, Turso, Grafana).

## How to Use (Progressive Disclosure)

1. **Identify the target domain(s)** from the code or PR you are auditing.
2. **Load only the matching file(s)** from `references/` using the Domain Index below—do not dump unrelated domains into context.
3. **For full codebase or PR audits**, also load [audit-methodology.md](./references/audit-methodology.md) and execute Layers 0–4 with its checklist.
4. **Cite Rule IDs** (e.g., `S3-01`, `ASYNC-07`, `PROTO-03`, `GO-05`) in review findings so every issue maps to an exact invariant.

---

## Domain Index

| Domain | Reference File | IDs | Load When Auditing |
| --- | --- | --- | --- |
| **Cloud Storage & S3** | [references/storage-and-s3.md](./references/storage-and-s3.md) | `S3-01`..`S3-07` | S3/MinIO/OpenDAL/`object_store`, multipart uploads, FileIO, cloud test assertions |
| **Concurrency & Async** | [references/concurrency-and-async.md](./references/concurrency-and-async.md) | `ASYNC-01`..`ASYNC-07` | `futures::Stream`, Tokio tasks, cancellation safety, sockets, RAII `.take()`, mutex/lock scopes |
| **Protocols & Networking** | [references/protocols-and-networking.md](./references/protocols-and-networking.md) | `PROTO-01`..`PROTO-06` | RFC compliance, HTTP/1.1, HTTP/2, WebSocket, MIME multipart, TLS handshakes |
| **API, Auth & Serialization** | [references/api-auth-and-serialization.md](./references/api-auth-and-serialization.md) | `API-01`..`API-05` | Auth error mapping, JSON `int64` precision, Node.js/SSE aborts, LLM tool-call harnesses |
| **Memory & Allocation** | [references/memory-and-allocation.md](./references/memory-and-allocation.md) | `MEM-01` | Object/buffer pools, in-place allocation reuse, checkout/reset heap churn |
| **Rust 101** | [references/rust/rust-101.md](./references/rust/rust-101.md) | `RUST-01`..`RUST-08` | `Drop`/allocators, zero-copy `Bytes`, `.expect()`, `#[non_exhaustive]`, newtypes, `#[must_use]`, `Arc<[T]>`, std/external library function selection by internal cost |
| **Rust Known Optimizations** | [references/rust/known-optimizations.md](./references/rust/known-optimizations.md) | `RUSTOPT-01`..`RUSTOPT-06` | `BufWriter` logs, non-blocking loggers, `swap_remove`, `sort_by_cached_key`, `SmallVec`, `binary_search` on sorted slices |
| **Go Systems & Idioms** | [references/go-systems-and-idioms.md](./references/go-systems-and-idioms.md) | `GO-01`..`GO-07` | Line-of-sight guards, scaffolds, secret expansion, BOM/slice bounds, `rows.Err()`, `pgzip`, validation/normalization |
| **Build, CI & API Hygiene** | [references/build-ci-and-hygiene.md](./references/build-ci-and-hygiene.md) | `CI-01`..`CI-04` | Makefile targets, Cargo workspace hoisting, `pub const` visibility leaks, branch accretion in monolithic entrypoints |
| **Audit Workflow & Checklist** | [references/audit-methodology.md](./references/audit-methodology.md) | Layers 0–4 | Structured end-to-end systems/PR audits and final verification gates |

---

## Master Rule Index

### Cloud Storage & S3 (`references/storage-and-s3.md`)
- `S3-01`: Error Mapping Fidelity (401/403 != `DataInvalid`)
- `S3-02`: 0-Byte / Empty File Multipart Upload (`400 MalformedXML`)
- `S3-03`: S3 Multipart 5 MiB Minimum Part Size (`EntityTooSmall`)
- `S3-04`: Multipart Upload Resource Leak on Error / Drop (RAII abort)
- `S3-05`: Writer State Machine Guards (`write` after `close`, idempotent `close`)
- `S3-06`: S3 URL & Path Parsing (leading `/` trim, percent-encoding)
- `S3-07`: False-Positive Substring Leak in Cloud Test Assertions

### Concurrency & Async (`references/concurrency-and-async.md`)
- `ASYNC-01`: Lazy Stream Execution & Uncollected Result Streams
- `ASYNC-02`: Stream Grouping Panics (`.expect()` / `.unwrap()` on map)
- `ASYNC-03`: Unbounded In-Memory Stream Buffering (`.collect::<Vec<_>>()`)
- `ASYNC-04`: Unbounded Tokio Task Spawning
- `ASYNC-05`: Server Cancellation & Socket Leak (handle `.take()` vs boolean flag)
- `ASYNC-06`: Premature `.take()` Across `.await` Points Destroying RAII Drop Guards
- `ASYNC-07`: Lock Scope Minimization & Critical Section Hygiene

### Protocols & Networking (`references/protocols-and-networking.md`)
- `PROTO-01`: Dynamic Parallel RFC Discovery, Multi-Spec Cross-Referencing & Verbatim Quotes Only
- `PROTO-02`: WebSocket Control Frame Limits & Protocol Errors (RFC 6455)
- `PROTO-03`: HTTP/1.1 Request Smuggling, Host Header & Final Chunked (RFC 9112)
- `PROTO-04`: HTTP/2 Flow Control, DATA Frame Budget & Window Starvation (RFC 9113)
- `PROTO-05`: MIME Multipart Streaming Parser Boundaries Across TCP Chunks (RFC 7578 / 2046)
- `PROTO-06`: TLS Handshake Timeouts (Slowloris) & Corrupted Certificate Rejection

### API, Auth & Serialization (`references/api-auth-and-serialization.md`)
- `API-01`: Authentication Failure Swallowing (Distinguish 401/403 vs 5xx)
- `API-02`: JSON Integer Precision Truncation (IEEE 754 vs Go/Rust `int64`)
- `API-03`: Premature Streaming Abort via `req.on("close")` vs `res.on("close")`
- `API-04`: Dropping Provider Tool-Call Cryptographic Signatures (`thoughtSignature`)
- `API-05`: Strict Gemini Role Alternation & Turn Merging

### Memory & Allocation (`references/memory-and-allocation.md`)
- `MEM-01`: Pool-Defeating Overwrite (Broken Allocation Reuse)

### Rust 101 (`references/rust/rust-101.md`)
- `RUST-01`: Panic During Unwinding & Custom Allocators
- `RUST-02`: Zero-Copy Byte Slicing (`bytes::Bytes` / `BytesMut`)
- `RUST-03`: Bare `.unwrap()` Without Invariant Documentation
- `RUST-04`: Missing `#[non_exhaustive]` on Public Domain Structs & Enums
- `RUST-05`: Primitive Obsession vs Strong Newtypes
- `RUST-06`: Silent Discard of Builders & Pure Types (Missing `#[must_use]`)
- `RUST-07`: Double Indirection on Static Collections (`Arc<Vec<T>>` vs `Arc<[T]>`)
- `RUST-08`: Standard and External Library Function Selection by Internal Cost (read std/crate internals, match guarantees and memory to the requirement)

### Rust Known Optimizations (`references/rust/known-optimizations.md`)
- `RUSTOPT-01`: Unbuffered Log / File Writes (`BufWriter` + explicit `flush()`)
- `RUSTOPT-02`: Blocking Logger on the Hot Path (`tracing-appender::non_blocking`, hold `WorkerGuard`)
- `RUSTOPT-03`: `Vec::remove` When Order Does Not Matter (`swap_remove`)
- `RUSTOPT-04`: Expensive Key in `sort_by_key` (`sort_by_cached_key`, extra `Vec<(K, usize)>` memory)
- `RUSTOPT-05`: Heap `Vec` for Small, Frequently Filled Collections (`SmallVec<[T; N]>`)
- `RUSTOPT-06`: Linear `contains` on a Sorted Slice (`binary_search`)

### Go Systems & Idioms (`references/go-systems-and-idioms.md`)
- `GO-01`: Pure Left-Margin Guard Clauses (Zero `else` After `err != nil`)
- `GO-02`: Zero Mock Route Pollution in Baseline Scaffolds
- `GO-03`: Double Expansion & Re-Interpolation Pitfall (Opaque Secret Invariant)
- `GO-04`: Unchecked Indexing After BOM / Whitespace Stripping
- `GO-05`: Database Row Iteration Error Propagation (`rows.Err()` & `defer rows.Close()`)
- `GO-06`: Deferred Cleanup for Stream / Compression Writers (`pgzip` Leak)
- `GO-07`: Separate Normalization from Validation (Zero Inline Normalization Duplication)

### Build, CI & API Hygiene (`references/build-ci-and-hygiene.md`)
- `CI-01`: Makefile Dependency Gate Order
- `CI-02`: Workspace Dependency Hoisting (`[workspace.dependencies]`)
- `CI-03`: Leaked Internal Visibility & Unnecessary Public Constants (`pub const` Pollution)
- `CI-04`: Branch Accretion in Monolithic Entrypoints (Extract Cohesive Subsystem Helpers)
