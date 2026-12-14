# API, Auth, Serialization & Streaming Harnesses

Domain: HTTP API auth error propagation, cross-language JSON `int64` serialization (RFC 8259 / IEEE 754), Node.js/Express SSE abort lifecycle, and multi-turn LLM tool-call harnesses.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `API-01` | [Authentication Failure Swallowing](#api-01-authentication-failure-swallowing-distinguish-401403-vs-5xx) | Distinguish explicit 401/403 rejections from 5xx/network failures |
| `API-02` | [JSON Integer Precision Truncation](#api-02-json-integer-precision-truncation-ieee-754-vs-go--rust-int64) | String-encode 64-bit integer IDs/timestamps for JS clients |
| `API-03` | [Premature Streaming Abort via `req.on("close")`](#api-03-premature-streaming-abort-via-reqonclose) | Listen to `res.on("close")` + `!res.writableFinished`, not `req` |
| `API-04` | [Dropping Tool-Call Cryptographic Signatures](#api-04-dropping-provider-tool-call-cryptographic-signatures-thoughtsignature) | Preserve `thoughtSignature` & `id` across multi-turn transcripts |
| `API-05` | [Strict Gemini Role Alternation & Turn Merging](#api-05-strict-gemini-role-alternation--turn-merging) | Merge consecutive turns sharing the same role |

---

## `API-01`: Authentication Failure Swallowing (Distinguish 401/403 vs 5xx)

* **The Pitfall**: Collapsing all API auth verification errors into `null` or `401`.
* **The Rule**:
  - Return `null` / `401 Unauthorized` / `403 Forbidden` **only** for explicit credential rejections (invalid key / revoked token).
  - Propagate upstream network blips, 5xx internal errors, and database timeouts as `500`/`503` errors so clients can retry.

---

## `API-02`: JSON Integer Precision Truncation (IEEE 754 vs Go / Rust `int64`)

* **Observed In**: Cross-language SDKs (Go SDK, JavaScript TUI harness, Rust `serde`).
* **The Pitfall**: Emitting raw 64-bit integers (snowflake IDs, nanosecond timestamps, values > 2^53 - 1) as raw JSON numbers.
* **Why It Breaks**: JSON (RFC 8259) does not distinguish floats from integers. JavaScript / JSON runtimes parse numbers as IEEE 754 double-precision floats (`Number`) with only **53 bits of mantissa precision** (safe integer range `[-9007199254740991, 9007199254740991]`). `9007199254740993` silently truncates to `9007199254740992`, corrupting IDs.
* **The Rule**: Encode 64-bit integer IDs and high-precision timestamps as JSON strings.

```go
// BAD: Emitting 64-bit IDs/nanoseconds directly as raw JSON numbers
type Event struct {
    ID        int64 `json:"id"`        // BUG: Loses precision in JS/web clients
    Timestamp int64 `json:"timestamp"` // BUG: Nanoseconds exceed 2^53-1
}

// GOOD: Encode 64-bit integer IDs as string-tagged fields
type Event struct {
    ID        int64 `json:"id,string"` // Emits "9007199254740993"
    Timestamp int64 `json:"timestamp,string"`
}
```

```rust
// GOOD (Rust serde):
#[derive(Serialize, Deserialize)]
struct Event {
    #[serde(with = "serde_as_string")]
    id: i64,
}
```

---

## `API-03`: Premature Streaming Abort via `req.on("close")`

* **Observed In**: Node.js SSE servers, Express.js streaming handlers, AI agent harnesses.
* **The Pitfall**: Attaching an `AbortController` to `req.on("close")` in an HTTP POST streaming handler.
* **Why It Breaks**: In Node.js `http.IncomingMessage`, `req`'s `"close"` event fires as soon as the client finishes uploading its POST body stream. At that moment `res.writableEnded` is still `false`, so `abortController.abort()` fires immediately (~1ms) on every valid request and cancels the downstream stream/agent loop before it can produce output.
* **The Rule**: Monitor the response stream lifecycle (`res.on("close")`) and check `!res.writableFinished`.

```typescript
// BAD: Listening to req.on("close") in an HTTP POST streaming handler
const abortController = new AbortController();
req.on("close", () => {
  if (!res.writableEnded) {
    abortController.abort(); // BUG: Aborts immediately after POST body arrives!
  }
});

// GOOD: Monitor the response stream lifecycle or socket drop
const abortController = new AbortController();
res.on("close", () => {
  // Only abort if the client dropped the connection before the response finished
  if (!res.writableFinished) {
    abortController.abort();
  }
});
await engine.run({ prompt, signal: abortController.signal });
```

---

## `API-04`: Dropping Provider Tool-Call Cryptographic Signatures (`thoughtSignature`)

* **Observed In**: Multi-turn LLM agent loops (Google Antigravity Code Assist, Gemini 3.x).
* **The Pitfall**: Stripping provider metadata (`part.thoughtSignature`) when persisting assistant tool calls to the conversation transcript.
* **Why It Breaks**: Reasoning models embed a cryptographic `thoughtSignature` inside each `functionCall` part. On Turn 2 (re-sending assistant `functionCall` + user `functionResponse`), missing signatures cause the provider to reject with `HTTP 400: Function call is missing a thought_signature in functionCall parts`, stalling the conversation.
* **The Rule**: Preserve `thoughtSignature` (and `id`) on tool calls in transcripts and re-emit them verbatim on continuation turns.

```typescript
// GOOD: Preserve thoughtSignature and id across transcript turns
for (const part of candidate.content.parts) {
  if (part.functionCall) {
    messages.push({
      role: "assistant",
      content: [{
        type: "toolCall",
        id: part.functionCall.id || generateId(),
        name: part.functionCall.name,
        arguments: part.functionCall.args,
        thoughtSignature: part.thoughtSignature, // PRESERVED
      }],
    });
  }
}

// When formatting contents for Turn 2:
parts.push({
  functionCall: {
    name: block.name,
    args: block.arguments,
    ...(block.id ? { id: block.id } : {}),
  },
  ...(block.thoughtSignature ? { thoughtSignature: block.thoughtSignature } : {}),
});
```

---

## `API-05`: Strict Gemini Role Alternation & Turn Merging

* **Observed In**: Multi-turn LLM agent harnesses emitting multiple tool results back-to-back.
* **The Pitfall**: Pushing consecutive turns with identical roles (e.g., two `role: "user"` entries for `toolA` and `toolB` `functionResponse` parts), which triggers `HTTP 400` (Consecutive User Turns).
* **The Rule**: Merge consecutive turns that share the same role into a single turn's `parts` array.

```typescript
// GOOD: Merge consecutive turns with identical roles
function mergeConsecutiveTurns(contents: Array<{ role: "user" | "model"; parts: any[] }>) {
  const merged: Array<{ role: "user" | "model"; parts: any[] }> = [];
  for (const turn of contents) {
    const last = merged[merged.length - 1];
    if (last && last.role === turn.role) {
      last.parts.push(...turn.parts);
    } else {
      merged.push({ role: turn.role, parts: [...turn.parts] });
    }
  }
  return merged;
}
```
