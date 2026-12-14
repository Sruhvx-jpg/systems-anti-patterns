# Dynamic Multi-Dimensional Systems Audit Methodology

Use this 5-layer workflow and checklist whenever running a structured codebase, PR, or architecture audit. Pair each layer with the domain-specific reference files indexed in `../SKILL.md`.

---

## 5-Layer Audit Workflow

### Layer 0: Autonomous Specification & Domain Discovery
* **Action**: Dynamically resolve all governing specifications, protocol standards, IETF RFCs, storage contracts, and data format definitions by inspecting wire framing, headers, APIs, and dependencies.
* **Scope**: Identify every applicable RFC (network/framing), cloud storage contract (S3/GCS/Azure), OS API model (`epoll`/`kqueue`/`io_uring`/signals), and serialization standard (UTF-8, Parquet, Protobuf, JSON).

### Layer 1: Protocol & Specification Invariant Matrix
* **Normative Clause Extraction**: Map every `MUST`, `MUST NOT`, `REQUIRED`, `SHALL NOT` clause directly to code branches. Mark missing rejections as spec violations.
* **ABNF & Framing Strictness**: Check exact delimiters, forbidden control characters, whitespace stripping, and smuggling/desync vectors.
* **Multiplicity & Conflicts**: Verify illegal duplicate headers/frames and mutually exclusive fields are rejected.
* **Version Partitioning**: Ensure deprecated features are barred and newer features are version-gated.
* **Error Fidelity**: Verify exact specification-mandated response codes and transport teardown semantics.

### Layer 2: Concurrency, Cancellation & Async Safety
* **Async Cancellation Safety**: Audit all `.await` points to verify state remains consistent if futures are dropped mid-execution. Prevent orphaned network/file descriptors and dangling locks.
* **Lock Contention & Critical Sections**: Verify locks are acquired as late as possible and released immediately after shared-state access, with zero I/O, `.await`, or unrelated work inside the critical section.
* **Backpressure & Buffer Bounds**: Detect unbounded queues (`VecDeque`, unbounded `mpsc`), unconstrained `tokio::spawn` loops, and lazy streams dropped without consumption.
* **Reactor Thread Hygiene**: Verify no blocking CPU/disk operations stall async event loops.

### Layer 3: Memory Safety, Bit Widths & State Machines
* **Architecture & Bit-Width Invariants**: Flag 64-bit to 32-bit truncations (`u64 as usize`), integer overflows in slice indexing or capacity allocations, and bitmask sign extensions.
* **Zero-Copy & Heap Churn**: Audit buffer lifetimes, reference-counted byte slicing (`bytes::Bytes`), and hot-loop allocations.
* **State Machine Invariants**: Check guards against double-close, read/write after termination, out-of-order frame sequences, and illegal re-entry.
* **Drop & Panic Invariants**: Guarantee infallible `Drop` implementations and clean aborts on low-level memory corruption.

### Layer 4: Error Mapping, Security & Resource Bounds
* **Error Semantics**: Prevent misleading error kinds (e.g., auth failures mapped to `DataInvalid`).
* **Resource Exhaustion (DoS)**: Guard against huge memory pre-allocations from untrusted frame length headers, uncompressed payload bombs, and unbounded timeouts.
* **Boundary Validation**: Enforce strict validation on nonces, hashes, UTF-8 strings, and stripped prefixes before parsing payloads.

---

## Comprehensive Systems Audit Checklist

- [ ] **Autonomous Spec Discovery**: Are all governing RFCs, protocol standards, and storage contracts resolved? (`PROTO-01`)
- [ ] **Normative Spec Branches**: Are all `MUST` / `MUST NOT` constraints mapped to explicit error branches? (`PROTO-01`..`PROTO-04`)
- [ ] **Framing & ABNF Strictness**: Are strict delimiters, whitespace rules, and forbidden octets enforced? (`PROTO-02`, `PROTO-03`, `PROTO-05`)
- [ ] **Cancellation Safety**: Are sockets, handles, and locks safely cleaned up if async futures are cancelled? (`ASYNC-05`, `ASYNC-06`, `S3-04`)
- [ ] **Critical Section Hygiene**: Are locks acquired late, released immediately after shared-state access, and never held across I/O or `.await`? (`ASYNC-07`)
- [ ] **Backpressure & Queues**: Are all channels, streams, and internal queues strictly bounded? (`ASYNC-01`, `ASYNC-03`, `ASYNC-04`)
- [ ] **Bit-Width & Truncation**: Are 64-bit lengths safely converted to `usize` without 32-bit overflow, and 64-bit JSON IDs string-encoded? (`API-02`)
- [ ] **State Machine Soundness**: Are duplicate close calls, out-of-sequence events, and re-entry guarded? (`S3-05`, `API-05`)
- [ ] **Error Mapping Fidelity**: Are error variants preserved with exact semantic meaning and spec status codes? (`S3-01`, `API-01`)
- [ ] **Unbounded Buffering**: Is stream collection bounded (`chunks`/`ready_chunks`) instead of `.collect::<Vec<_>>()`? (`ASYNC-03`)
- [ ] **API Visibility Hygiene**: Are internal constants, masks, and scratchpad lengths private (`const` / `pub(crate)`) rather than leaked as `pub`? (`CI-03`, `RUST-04`)
- [ ] **Resource Limits (DoS)**: Are max frame sizes, payload allocations, and timeouts strictly enforced before processing? (`PROTO-02`, `PROTO-04`, `PROTO-06`)
- [ ] **Infallible Drop**: Are all `Drop` implementations panic-free with non-blocking logging? (`RUST-01`, `S3-04`)
