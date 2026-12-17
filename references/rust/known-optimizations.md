# Rust Known Optimizations

Domain: Low-cost, well-known Rust performance wins in hot paths: buffered log I/O, non-blocking loggers, `Vec` removal, cached sort keys, inline small vectors, and lookups on sorted slices.

> **Credit**: Rules `RUSTOPT-01`, `RUSTOPT-03`..`RUSTOPT-06` are adapted from [*7 Must Know Rust Optimizations* — Let's Get Rusty](https://www.youtube.com/watch?v=y_BPiW1oSoE).

> **Parent Rule**: Every rule here is an instance of [`RUST-08`](./rust-101.md#rust-08-standard-and-external-library-function-selection-by-internal-cost). For std or external library functions not listed here, apply the `RUST-08` procedure.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `RUSTOPT-01` | [Unbuffered Log / File Writes](#rustopt-01-unbuffered-log--file-writes) | Wrap file/socket log sinks in `BufWriter`; `flush()` explicitly |
| `RUSTOPT-02` | [Blocking Logger on the Hot Path](#rustopt-02-blocking-logger-on-the-hot-path) | Move log I/O to a background worker (`tracing-appender::non_blocking`) |
| `RUSTOPT-03` | [`Vec::remove` When Order Does Not Matter](#rustopt-03-vecremove-when-order-does-not-matter) | Use `swap_remove` (*O*(1)) instead of `remove` (*O*(n)) |
| `RUSTOPT-04` | [Expensive Key in `sort_by_key`](#rustopt-04-expensive-key-in-sort_by_key) | Use `sort_by_cached_key`; costs one extra `Vec<(K, usize)>` |
| `RUSTOPT-05` | [Heap `Vec` for Small, Frequently Filled Collections](#rustopt-05-heap-vec-for-small-frequently-filled-collections) | Use `smallvec::SmallVec<[T; N]>` to keep small fills inline |
| `RUSTOPT-06` | [Linear `contains` on a Sorted Slice](#rustopt-06-linear-contains-on-a-sorted-slice) | Use `binary_search` (*O*(log n)) instead of `contains` (*O*(n)) |

---

## `RUSTOPT-01`: Unbuffered Log / File Writes

* **The Pitfall**: Calling `write!` / `writeln!` directly on a `File` or `TcpStream` for every log line.
* **Why It Breaks**: Each write is one syscall. 100k log lines = 100k syscalls.
* **The Rule**:
  - Wrap the sink in `std::io::BufWriter` so many lines go out in one syscall.
  - Call `flush()` explicitly before drop. Std docs: drop *attempts* a flush, but any error during drop is ignored (silent log loss).

```rust
// BAD: one syscall per line
let mut f = File::create("app.log")?;
for line in lines { writeln!(f, "{line}")?; }

// GOOD: batched syscalls, explicit flush surfaces errors
let mut f = BufWriter::new(File::create("app.log")?);
for line in lines { writeln!(f, "{line}")?; }
f.flush()?;
```

---

## `RUSTOPT-02`: Blocking Logger on the Hot Path

* **The Pitfall**: The logger writes to stdout/file on the calling thread (request handler, async task, tight loop).
* **Why It Breaks**: Every log call waits on I/O. On an async runtime this blocks the executor thread and stalls unrelated tasks.
* **The Rule**: Send log lines through a channel to a dedicated writer thread (`tracing_appender::non_blocking`).
  - Bind the returned `WorkerGuard` to a named variable (`_guard`) in `main`. Binding to `_` drops it at once, so buffered lines are not flushed on exit.
  - Default mode is **lossy**: when the queue is full (default 128,000 lines), new lines are dropped. Use `NonBlockingBuilder::default().lossy(false)` when every line must survive (audit logs) and accept backpressure.

```rust
// GOOD: I/O happens on a background worker; guard flushes on exit
let (writer, _guard) = tracing_appender::non_blocking(std::io::stdout());
tracing_subscriber::fmt().with_writer(writer).init();
```

---

## `RUSTOPT-03`: `Vec::remove` When Order Does Not Matter

* **The Pitfall**: `v.remove(i)` on a collection whose order is irrelevant (active connection IDs, task pools, entity lists).
* **Why It Breaks**: `remove` shifts every element after `i` one slot left: *O*(n).
* **The Rule**: Use `v.swap_remove(i)`. It moves the last element into slot `i`: *O*(1). Only valid when callers never depend on element order or stored indices of the last element.

```rust
let mut v = vec!["a", "b", "c", "d"];
v.swap_remove(1);            // removes "b"; "d" moves into index 1
assert_eq!(v, ["a", "d", "c"]);
```

---

## `RUSTOPT-04`: Expensive Key in `sort_by_key`

* **The Pitfall**: `v.sort_by_key(|x| expensive(x))` where the key allocates or computes (`to_string()`, hashing, parsing, lowercase).
* **Why It Breaks**: `sort_by_key` calls the key function on every comparison, so each element's key is recomputed about log(n) times.
* **The Rule**: Use `v.sort_by_cached_key(|x| expensive(x))`. The key is computed **once** per element.
* **Memory Note**: Caching is not free. Std allocates temporary storage `Vec<(K, usize)>` with the length of the slice (worst case). For large slices or large `K`, this is a real extra allocation. Keep `sort_by_key` when the key is cheap (field access, `Copy` integers): the cache costs more than it saves.

```rust
// BAD: to_string() runs on every comparison
v.sort_by_key(|k| k.to_string());

// GOOD: to_string() runs n times total; costs n * (String + usize) temp memory
v.sort_by_cached_key(|k| k.to_string());
```

---

## `RUSTOPT-05`: Heap `Vec` for Small, Frequently Filled Collections

* **The Pitfall**: Creating and filling many short-lived `Vec`s that usually hold only a few items (per-request headers, per-token children, per-row small lists).
* **Why It Breaks**: Every new `Vec` that gets items does a heap allocation. In a hot loop, allocator calls dominate.
* **The Rule**: Use `smallvec::SmallVec<[T; N]>`. Up to `N` items live inline (no heap). Above `N`, it spills to the heap and acts like a `Vec`.
  - Pick `N` from measured typical size. If most fills exceed `N`, `SmallVec` is slower than `Vec` (extra inline/heap branch, larger struct size).
  - Large `N * size_of::<T>()` makes the struct itself big (costly moves, stack pressure).

```rust
use smallvec::{SmallVec, smallvec};

// GOOD: <= 4 items never touch the heap
let mut ids: SmallVec<[u32; 4]> = smallvec![];
ids.push(1);
ids.push(2);
assert!(!ids.spilled());
```

---

## `RUSTOPT-06`: Linear `contains` on a Sorted Slice

* **The Pitfall**: Calling `slice.contains(&x)` on data that is already sorted.
* **Why It Breaks**: `contains` scans linearly: *O*(n). It ignores the sort order.
* **The Rule**: Use `slice.binary_search(&x).is_ok()`: *O*(log n).
  - Only valid if the slice is sorted by the same `Ord`. On unsorted data the result is unspecified (wrong answers, no panic).
  - For tiny slices (few elements), a linear scan can be equal or faster; benchmark before changing.

```rust
let sorted = [1, 3, 5, 7, 9, 11];

// BAD: O(n) scan
let found = sorted.contains(&7);

// GOOD: O(log n)
let found = sorted.binary_search(&7).is_ok();
```
