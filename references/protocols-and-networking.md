# Protocols, Networking & Wire Parsers

Domain: RFC verification, HTTP/1.1 (RFC 9110 / 9112), HTTP/2 (RFC 9113), WebSocket (RFC 6455), MIME multipart streaming (RFC 7578 / 2046), TLS handshakes (`actix-tls`, `tokio-rustls`, `openssl`).

## Index

| ID | Rule | Governing Spec |
| --- | --- | --- |
| `PROTO-01` | [Dynamic Parallel RFC Discovery & Verbatim Quotes](#proto-01-dynamic-parallel-rfc-discovery-multi-spec-cross-referencing--verbatim-quotes) | All governing IETF RFCs |
| `PROTO-02` | [WebSocket Control Frame Limits & Protocol Errors](#proto-02-websocket-control-frame-limits--protocol-errors) | RFC 6455 §5.4, §5.5, §7.1.7, §7.4.1 |
| `PROTO-03` | [HTTP/1.1 Request Smuggling, Host Header & Final Chunked](#proto-03-http11-request-smuggling-host-header--transfer-encoding-final-chunked) | RFC 9112 §6.3, §7.1 |
| `PROTO-04` | [HTTP/2 Flow Control & DATA Frame Budget](#proto-04-http2-flow-control-data-frame-budget--stream-window-starvation) | RFC 9113 §5.2, §6.9.1 |
| `PROTO-05` | [MIME Multipart Streaming Chunk Split Boundaries](#proto-05-mime-multipart-streaming-parser-boundaries-across-tcp-chunks) | RFC 7578 / RFC 2046 |
| `PROTO-06` | [TLS Handshake Timeouts & Corrupted Cert Rejection](#proto-06-tls-handshake-timeouts-slowloris--corrupted-certificate-rejection) | TLS acceptors (`actix-tls`, `rustls`, `openssl`) |

---

## `PROTO-01`: Dynamic Parallel RFC Discovery, Multi-Spec Cross-Referencing & Verbatim Quotes

* **Observed In**: Actix-Web PR #4295 (fabricated RFC 6455 §4.4 quote vs real RFC 6455 §4.2.2 Step 4 + RFC 9110 §15.5.22).
* **The Pitfall**: Auditing an isolated RFC section in a vacuum, treating informal tutorial examples as normative mandates, or synthesizing/paraphrasing RFC clauses inside quotation marks (`""`) from memory.
* **The Rule**:
  1. **Dynamic RFC Discovery & Multi-Spec Cross-Referencing**:
     - Autonomously identify and resolve the complete graph of governing IETF RFCs, updates, obsoletions, and foundational HTTP/URI specs directly from codebase context (wire protocols, framing bytes, handshake tokens, header definitions, docstrings, protocol state machines).
     - Cross-reference companion baseline RFCs in parallel (e.g., RFC 9110 HTTP Semantics, RFC 9112 HTTP/1.1, RFC 9113 HTTP/2, RFC 6455 WebSocket, RFC 3986 URI Generic Syntax, RFC 7230/7231 historical mappings).
  2. **Direct Verbatim Quotes Only (Zero Fabrications)**:
     - **NEVER** synthesize, summarize from memory, or paraphrase RFC clauses inside quotation marks (`""`).
     - Fetch exact raw ASCII/HTML text directly from `rfc-editor.org` or IETF datatracker to confirm line-by-line verbatim match, section number, heading, and clause.
  3. **Normative Requirements vs Non-Normative Examples**:
     - Strictly separate normative requirements (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `REQUIRED`) from non-normative guidance, illustrative diagrams, and non-exhaustive recommendations (`such as ...`, `for example`).
  4. **Cross-Check Parser Invariants**:
     - Verify parser tokens against raw ABNF grammar (whitespace `OWS`/`BWS`, delimiters, CRLF `\r\n`), field ordering, forbidden frame/header rules, and state machine transitions.

### Verified Reference Case (Actix-Web PR #4295 — WebSocket Version Rejection)
* **RFC 6455 §4.2.2 Step 4 (`/version/`)**:
  ```text
  If this version does not match a version understood by the server, the
  server MUST abort the WebSocket handshake described in this section and
  instead send an appropriate HTTP error code (such as 426 Upgrade Required)
  and a |Sec-WebSocket-Version| header field indicating the version(s) the
  server is capable of understanding.
  ```
* **RFC 9110 §15.5.22 (HTTP Semantics — 426 Upgrade Required)**:
  ```text
  The 426 (Upgrade Required) status code indicates that the server
  refuses to perform the request using the current protocol but might
  be willing to do so after the client upgrades to a different
  protocol. The server MUST send an Upgrade header field in a 426
  response to indicate the required protocol(s) (Section 7.8).
  ```
* **Implementation Invariant**: Return `426 Upgrade Required` + `Sec-WebSocket-Version: 13` + `Upgrade: websocket` + `Connection: Upgrade`, and reject obsolete draft versions (e.g., hybi-07, hybi-08) when only RFC 6455 framing is implemented.

```rust
HandshakeError::UnsupportedVersion => {
    #[allow(clippy::declare_interior_mutable_const)]
    const HV_13: HeaderValue = HeaderValue::from_static("13");
    #[allow(clippy::declare_interior_mutable_const)]
    const HV_WEBSOCKET: HeaderValue = HeaderValue::from_static("websocket");
    let mut res = Response::new(StatusCode::UPGRADE_REQUIRED);
    res.head_mut().set_connection_type(ConnectionType::Upgrade);
    res.headers_mut().insert(header::UPGRADE, HV_WEBSOCKET);
    res.headers_mut().insert(header::SEC_WEBSOCKET_VERSION, HV_13);
    res.head_mut().reason = Some("Unsupported WebSocket version");
    res
}
```

---

## `PROTO-02`: WebSocket Control Frame Limits & Protocol Errors

* **Normative Specifications (RFC 6455)**:
  - **RFC 6455 §5.5 (Control Frames)**:
    ```text
    All control frames MUST have a payload length of 125 bytes or less
    and MUST NOT be fragmented.
    ```
  - **RFC 6455 §5.4 (Fragmentation)**:
    ```text
    Control frames (see Section 5.5) MAY be injected in the middle of
    a fragmented message. Control frames themselves MUST NOT be fragmented.
    ```
  - **RFC 6455 §7.4.1 (Defined Status Codes)**:
    ```text
    1002 indicates that an endpoint is terminating the connection due
    to a protocol error.
    ```
  - **RFC 6455 §7.1.7 (Fail the WebSocket Connection)**: Any base protocol framing violation requires failing the connection with status code `1002`.
* **The Pitfall**: Allowing arbitrary payload lengths (> 125 bytes) or ignoring the `FIN` bit on control frames (Close `0x8`, Ping `0x9`, Pong `0xA`).

```rust
// BAD: Allowing arbitrary payload length or ignoring FIN bit on control frames
if frame.is_control() {
    if frame.payload_len > 1024 { // WRONG: Max is 125 bytes, not arbitrary buffer size
        return Err(Error::FrameTooLarge);
    }
    // BUG: Missing check for frame.fin == true (control frames cannot be fragmented)
}

// GOOD: Strict RFC 6455 §5.5 & §5.4 enforcement
if opcode.is_control() {
    // 1. Control frame payloads MUST be <= 125 bytes
    if payload_len > 125 {
        return Err(ProtocolError::ControlFrameTooLarge); // fails connection with 1002
    }

    // 2. Control frames MUST NOT be fragmented (FIN bit must be 1)
    if !fin {
        return Err(ProtocolError::ControlFrameFragmented); // fails connection with 1002
    }
}
```

---

## `PROTO-03`: HTTP/1.1 Request Smuggling, Host Header & Transfer-Encoding Final Chunked

* **Normative Specifications (RFC 9112)**:
  - **RFC 9112 §6.3 (Transfer-Encoding)**:
    ```text
    If a Transfer-Encoding header field is present in a request and the
    chunked transfer coding is not the final encoding, the message body
    length cannot be determined reliably; the server MUST respond with
    the 400 (Bad Request) status code and then close the connection.
    ```
  - **RFC 9112 §7.1 (Host Header Validation)**:
    ```text
    A client MUST send a Host header field in all HTTP/1.1 request
    messages... A server MUST respond with a 400 (Bad Request) status code
    to any HTTP/1.1 request message that lacks a Host header field and to
    any request message that contains more than one Host header field or
    a Host header field with an invalid field value.
    ```
  - **Chunk Size Parsing**: Empty chunk sizes (`\r\n` without hex digits) or invalid hex sizes MUST be rejected immediately with `400 Bad Request`.
* **The Pitfall**: Only checking `host_count == 0` while allowing duplicate `Host` headers, or matching `te.contains("chunked")` instead of verifying `chunked` is the **final** transfer coding.

```rust
// BAD: Ignoring duplicate Host headers or accepting non-final chunked encoding
let host_count = req.headers().get_all(header::HOST).count();
if host_count == 0 && req.version() == Version::HTTP_11 {
    // Missing: what if host_count > 1? Request smuggling vulnerability!
}

if let Some(te) = req.headers().get(header::TRANSFER_ENCODING) {
    if te.to_str().unwrap().contains("chunked") {
        // BUG: "gzip, chunked, gzip" contains "chunked", but chunked is NOT final!
        parse_chunked();
    }
}

// GOOD: Strict RFC 9112 §7.1 and §6.3 enforcement
// 1. Host Header: Exactly one Host header required in HTTP/1.1
if req.version() == Version::HTTP_11 {
    let mut host_iter = req.headers().get_all(header::HOST);
    match (host_iter.next(), host_iter.next()) {
        (None, _) => return Err(ParseError::MissingHostHeader), // 400
        (Some(_), Some(_)) => return Err(ParseError::DuplicateHostHeader), // 400
        (Some(host), None) => validate_host_value(host)?,
    }
}

// 2. Transfer-Encoding: Chunked MUST be the last coding
if let Some(te_values) = req.headers().get_all(header::TRANSFER_ENCODING).last() {
    let encodings: Vec<_> = te_values.to_str()?.split(',').map(|s| s.trim()).collect();
    if let Some(&last) = encodings.last() {
        if !last.eq_ignore_ascii_case("chunked") {
            return Err(ParseError::ChunkedNotFinal); // 400 + Close
        }
    }
}
```

---

## `PROTO-04`: HTTP/2 Flow Control, DATA Frame Budget & Stream Window Starvation

* **Normative Specifications (RFC 9113)**:
  - **RFC 9113 §5.2 (Flow Control)**:
    ```text
    Flow control is directional with overall control provided by the receiver.
    A receiver MAY choose to set any window size that it desires for each
    stream and for the overall connection.
    ```
  - **RFC 9113 §6.9.1 (The Flow-Control Window)**:
    ```text
    A sender MUST NOT send a flow-controlled frame with a length that exceeds
    the space available in either of the flow-control windows advertised by
    the receiver.
    ```
* **The Pitfall**: Calculating DATA frame size using only the per-stream window without bounding against the connection-level window and `max_frame_size`, triggering `FLOW_CONTROL_ERROR` and connection termination.

```rust
// BAD: Allocating frame budget only against stream window without checking connection window
let stream_window = stream.available_window();
let frame_size = std::cmp::min(data.len(), stream_window);

// GOOD: Frame budget MUST be bounded by MIN(stream_window, connection_window, max_frame_size)
let available_budget = std::cmp::min(
    stream.available_window(),
    connection.available_window(),
);
let max_frame_size = peer_settings.max_frame_size();
let sendable_bytes = std::cmp::min(data.len(), std::cmp::min(available_budget, max_frame_size));

if sendable_bytes > 0 {
    stream.consume_window(sendable_bytes);
    connection.consume_window(sendable_bytes);
    send_data_frame(stream.id(), &data[..sendable_bytes]);
}
```

---

## `PROTO-05`: MIME Multipart Streaming Parser Boundaries Across TCP Chunks

* **Observed In**: RFC 7578 / RFC 2046 MIME multipart streaming parsers (e.g., `actix-multipart`).
* **The Pitfall**: Searching for boundary markers (e.g., `\r\n--boundary_xyz\r\n`) only within each individual received TCP chunk (`Chunk 1: "...\r\n--bound"`, `Chunk 2: "ary_xyz\r\n..."`).
* **Why It Breaks**: Naive per-chunk search either misses a split boundary (corrupting the binary payload) or truncates prematurely and hangs waiting for more bytes.
* **The Rule**: Maintain a lookahead search window of at least `boundary.len() + 6` bytes (`\r\n--` + `boundary` + `--\r\n`) across chunks before yielding payload bytes downstream.

```rust
// BAD: Searching for boundary only within the currently received chunk
fn process_chunk(chunk: &[u8], boundary: &[u8]) {
    if let Some(pos) = find_subsequence(chunk, boundary) {
        // BUG: Misses boundary if split across chunk boundaries!
    }
}

// GOOD: Retain lookahead window across stream chunks before yielding payload
fn poll_next_field(
    buffer: &mut BytesMut,
    boundary: &[u8],
) -> Poll<Option<Result<Field, MultipartError>>> {
    let min_lookahead = boundary.len() + 6; // \r\n-- + boundary + --\r\n
    if buffer.len() < min_lookahead {
        return Poll::Pending;
    }
    match find_boundary(buffer, boundary) {
        BoundaryResult::Found(pos) => {
            let data = buffer.split_to(pos);
            Poll::Ready(Some(Ok(data)))
        }
        BoundaryResult::Partial | BoundaryResult::NotFound => {
            let yieldable = buffer.len() - min_lookahead;
            let data = buffer.split_to(yieldable);
            Poll::Ready(Some(Ok(data)))
        }
    }
}
```

---

## `PROTO-06`: TLS Handshake Timeouts (Slowloris) & Corrupted Certificate Rejection

* **Observed In**: `actix-tls`, `tokio-rustls`, `openssl`.
* **The Pitfall**:
  1. **TLS Handshake Slowloris**: Awaiting `acceptor.accept(tcp_stream).await` without an explicit timeout pins worker tasks indefinitely if a peer never sends `ClientHello` or trickles bytes.
  2. **Corrupted Certificate Panic / Swallow**: Unhandled malformed DER/PEM or SNI cert chain errors panicking the acceptor or logging misleading errors.
* **The Rule**: Wrap TLS handshakes in a strict timeout deadline and map both timeout and TLS handshake errors cleanly.

```rust
// BAD: Awaiting TLS handshake without a timeout guard
let tls_stream = acceptor.accept(tcp_stream).await?; // Hangs forever on stalled client!

// GOOD: Enforce strict TLS handshake timeout with proper error mapping
let handshake_timeout = Duration::from_secs(5);
let tls_stream = tokio::time::timeout(handshake_timeout, acceptor.accept(tcp_stream))
    .await
    .map_err(|_| TlsError::HandshakeTimeout)? // 408 / connection close
    .map_err(TlsError::from)?;
```
