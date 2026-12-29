# Memory & Allocation

Domain: Language-agnostic heap allocation, object/buffer pooling, and in-place memory reuse patterns across hot paths (Rust, Go, C/C++, Zig, Java).

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `MEM-01` | [Pool-Defeating Overwrite (Broken Allocation Reuse)](#mem-01-pool-defeating-overwrite-broken-allocation-reuse) | Reset pooled inner heap fields in place; never overwrite them with fresh allocations on checkout |

---

## `MEM-01`: Pool-Defeating Overwrite (Broken Allocation Reuse)

* **The Pitfall**: Pooling and clearing an outer struct on release (`Drop`, `Put`, `release()`), then unconditionally allocating and assigning a brand-new heap object to one of its inner fields on checkout (`pop`, `Get`, `acquire()`)—or dropping a reusable heap-backed resource on reset only to reallocate it on the next cycle.
* **Why It Breaks**:
  - **Silent Pool Nullification**: Clearing the inner container on release becomes pure wasted work; checkout immediately frees the recycled backing memory and calls the allocator again, turning an *O*(0)-alloc pool back into per-operation `malloc`/`free` churn.
  - **Lost Backing Capacity**: Even when the replacement value starts empty (e.g., an empty map or slice), overwriting the field discards the warmed hash table or buffer capacity built up by prior requests, forcing repeated resize/rehash allocations.
  - **Invisible in Correctness Tests**: Behavior is identical—only allocation counters, heap profilers, or CPU profiles (`drop`/`free`/`malloc`) expose the regression.
* **Real-World Incidents (`actix-web` audit)**:
  - `AppInitService::call` unconditionally ran `Rc::new(RefCell::new(req.take_req_data()))` and overwrote `inner.extensions` on pooled `HttpRequest`s right after `HttpRequest::drop` carefully called `inner.extensions.clear()` for reuse (introduced accidentally in PR `#2487`).
  - `h2::Dispatcher` popped a pooled `RequestHead` with an existing `HeaderMap`, then immediately replaced `head.headers = parts.headers.into()`, dropping the pooled table on every HTTP/2 request.
  - `h1::TimerState` dropped its `Pin<Box<Sleep>>` on `clear()` and reallocated `Box::pin(timer)` on every HTTP/1.1 keep-alive request instead of calling `.reset()`.
* **The Rule**:
  - **Audit Release and Checkout as a Pair**: For every field cleared or preserved when returning an object to a pool, verify the checkout path mutates/reuses that field in place rather than overwriting it with a fresh allocation.
  - **Reset In Place, Guard Empty Transfers**: Keep the inner container's allocation alive (`clear()`, `s = s[:0]`, `.reset()`); only overwrite or copy into it when the incoming payload is actually non-empty—or drain incoming entries into the existing backing storage.
  - **Guard Against Unbounded Retention**: When retaining backing capacity across pooled checkouts, cap retained capacity above a high-water mark (shrink or discard outlier buffers) so one huge request does not pin oversized memory on every idle pool slot.

```rust
// BAD (Rust): allocates a new Rc every request and drops the pooled one Drop just cleared
let extensions = Rc::new(RefCell::new(req.take_req_data()));
if let Some(mut pooled) = pool.pop() {
    pooled.inner.extensions = extensions; // frees pooled Rc + HashMap capacity!
}

// GOOD (Rust): reuse pooled Rc + HashMap capacity unless incoming data exists
let req_data = req.take_req_data();
if let Some(mut pooled) = pool.pop() {
    if !req_data.is_empty() {
        *Rc::get_mut(&mut pooled.inner.extensions).unwrap().get_mut() = req_data;
    }
}
```

```go
// BAD (Go): Put() clears headers, but Get() overwrites the map/slice with a fresh allocation
ctx := ctxPool.Get().(*RequestCtx)
ctx.Headers = make(map[string]string) // throws away pooled map buckets!
ctx.Buf = make([]byte, 0, 4096)       // throws away pooled backing array!

// GOOD (Go): reset backing storage in place on release/checkout (with cap guard)
clear(ctx.Headers)
if cap(ctx.Buf) > maxRetainedCap {
    ctx.Buf = make([]byte, 0, defaultCap)
} else {
    ctx.Buf = ctx.Buf[:0]
}
```
