# Concurrency, Async & Stream Safety

Domain: Rust `futures::Stream`, Tokio tasks & cancellation safety, listener socket teardown, RAII drop guards across `.await`, mutex/lock contention and critical sections (Rust & Go).

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `ASYNC-01` | [Lazy Stream Execution & Uncollected Result Streams](#async-01-lazy-stream-execution--uncollected-result-streams) | Drive lazy streams to completion and propagate errors |
| `ASYNC-02` | [Stream Grouping Panics](#async-02-stream-grouping-panics-expect--unwrap-on-map) | Use fallible lookups for stream-derived map keys |
| `ASYNC-03` | [Unbounded In-Memory Stream Buffering](#async-03-unbounded-in-memory-stream-buffering-collectvec_) | Process streams in bounded chunks, never unbounded `.collect()` |
| `ASYNC-04` | [Unbounded Tokio Task Spawning](#async-04-unbounded-tokio-task-spawning) | Bound concurrency with `Semaphore` or `buffer_unordered` |
| `ASYNC-05` | [Server Cancellation & Socket Leak](#async-05-server-cancellation--socket-leak) | Guard cleanup on actual handles (`.take()`), not boolean flags |
| `ASYNC-06` | [Premature `.take()` Across `.await` Points](#async-06-premature-take-across-await-points-destroying-raii-drop-guards) | Borrow via `as_mut()` across `.await`; `.take()` only after success |
| `ASYNC-07` | [Lock Scope Minimization & Critical Section Hygiene](#async-07-lock-scope-minimization--critical-section-hygiene) | Acquire late, release early, never hold locks across I/O or `.await` |

---

## `ASYNC-01`: Lazy Stream Execution & Uncollected Result Streams

* **The Pitfall**: Calling methods like `store.delete_stream(stream)` (which return `Stream<Item = Result<Path>>`) and dropping or failing to drive the stream to completion.
* **Why It Breaks**: In Rust `futures::Stream`, streams are lazy state machines. If the stream is not polled/collected, **no HTTP DELETE requests are dispatched**, or errors are silently discarded.
* **The Rule**: Always consume and drive result streams to completion with proper error propagation.

```rust
// BAD: Dropping a stream without driving it to completion
let delete_stream = store.delete_stream(paths_stream);
// delete_stream dropped here -> NO HTTP requests are dispatched!

// GOOD: Drive result stream to completion with proper error propagation
let results = store.delete_stream(location_stream);
results.try_for_each(|res| async move {
    res.map(|_| ())
}).await?;
```

---

## `ASYNC-02`: Stream Grouping Panics (`.expect()` / `.unwrap()` on Map)

* **The Pitfall**: Calling `stores.remove(&bucket).expect("store must exist")` inside stream batch loops.
* **The Rule**:
  - Streams are external inputs. Never assume a key exists in a cache or store map.
  - Use fallible lookups: `stores.get(&bucket).ok_or_else(|| Error::new(ErrorKind::Unexpected, "missing store for bucket"))`.

---

## `ASYNC-03`: Unbounded In-Memory Stream Buffering (`.collect::<Vec<_>>()`)

* **The Pitfall**: Collecting an unbounded stream (e.g., 500,000 table manifest paths) into a `Vec<String>` before processing.
* **Why It Breaks**: Blows up heap memory, kills async streaming backpressure, and turns a streaming pipeline into an OOM vulnerability.
* **The Rule**: Process streams in bounded chunks using `stream.chunks(batch_size)` or `ready_chunks` with `try_for_each_concurrent(concurrency_limit, ...)`.

---

## `ASYNC-04`: Unbounded Tokio Task Spawning

* **The Pitfall**: Calling `tokio::spawn` inside a high-throughput loop without backpressure.
* **The Rule**: Always bound task concurrency using `tokio::sync::Semaphore` or stream adapters like `buffer_unordered(max_concurrent)`.

---

## `ASYNC-05`: Server Cancellation & Socket Leak

* **Observed In**: Async networking frameworks (Actix-Net, Tokio, Hyper, Actix-Web #966).
* **The Pitfall**: Checking boolean flags like `if self.stopping` during cancellation rather than checking actual handles (`if let Some(h) = self.accept_handle.take()`).
* **Why It Breaks**: If graceful shutdown is interrupted or the server object is dropped, listener sockets remain bound to the OS port in `LISTEN` state, preventing daemon restarts with `EADDRINUSE`.
* **The Rule**:
  - Always guard resource cleanup on the actual resource handle, not lifecycle state flags.
  - Close bound raw TCP listener sockets immediately upon cancellation.

```rust
// BAD: Checking a boolean flag during cancellation
impl Server {
    pub fn cancel(&mut self) {
        if self.stopping {
            return;
        }
        self.stopping = true;
        // BUG: TCP listener sockets remain bound to the OS port
    }
}

// GOOD: Guard resource cleanup on the actual resource handle via .take()
impl Server {
    pub fn cancel(&mut self) {
        if let Some(handles) = self.listeners.take() {
            for listener in handles {
                drop(listener); // closes raw OS socket immediately
            }
        }
    }
}
```

---

## `ASYNC-06`: Premature `.take()` Across `.await` Points Destroying RAII Drop Guards

* **The Pitfall**: Taking ownership of a guarded resource out of `self` via `.take()` at the start of an async method before awaiting fallible I/O.
* **Why It Breaks**: In Rust async execution, any `.await` point is a potential cancellation point (e.g., caller wraps call in `tokio::time::timeout` or `tokio::select!`). When cancelled mid-await, the local resource variable is dropped without aborting, while `self.upload` is already `None`, rendering `impl Drop` powerless to clean up the orphaned cloud/OS resource.
* **The Rule**: Borrow mutably with `as_mut()` across all `.await` points, and only `.take()` once the terminal operation succeeds.

```rust
// BAD: Taking ownership out of the struct at the beginning of an async method
async fn close(&mut self) -> Result<()> {
    let mut upload = self.upload.take().ok_or(...)?; // self.upload is now None!

    upload.flush().await?;      // If cancelled here (timeout or select!),
    upload.complete().await?;   // self.upload is already None.
    Ok(())                      // Drop sees None and uncompleted upload leaks on S3!
}

// GOOD: Keep resource in self.upload until completion succeeds
async fn close(&mut self) -> Result<()> {
    let upload = self.upload.as_mut().ok_or(...)?;

    upload.flush().await?;
    upload.complete().await?;

    // Only take ownership once terminal success is guaranteed
    let _ = self.upload.take();
    Ok(())
}
```

---

## `ASYNC-07`: Lock Scope Minimization & Critical Section Hygiene

* **The Pitfall**: Acquiring a mutex/lock too early (before validation, hashing, serialization, or allocation), releasing it too late (e.g., lazy `defer mu.Unlock()` in a long Go function or keeping a `MutexGuard` alive through downstream logging/formatting), or holding a lock across `.await` / blocking I/O.
* **Why It Breaks**: Oversized critical sections serialize concurrent callers into a single-file bottleneck and tank throughput under contention; holding `std::sync::Mutex` across `.await` stalls async executor threads and risks deadlocks.
* **The Rule**:
  - **Acquire late, release early**: Do independent pre-work (parsing, hashing, building payloads) *before* locking, and release immediately once the shared-state read or mutation finishes—never keep a lock held when no shared state is being touched.
  - **Never hold locks across I/O or `.await`**: In Rust, wrap critical sections in tight `{ ... }` blocks or `drop(guard)` before any `.await` or I/O; in Go, extract critical sections into small helper functions so `defer mu.Unlock()` releases when the helper returns instead of waiting for a long outer function.
  - **Match primitive to access pattern**: Use `RwLock` for read-heavy state, lock-free atomics for counters/flags, or sharded locks for hot keys instead of a single coarse global `Mutex`.
  - **Preserve atomic invariants (No TOCTOU splits)**: Never split a single read-modify-write invariant across two separate lock acquisitions—shrink lock scope *around* independent work, never *inside* an atomic transition.
