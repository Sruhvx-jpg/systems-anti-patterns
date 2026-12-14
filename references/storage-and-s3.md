# Cloud Storage & S3 / Object Store Internals

Domain: AWS S3, MinIO, OpenDAL, `object_store`, Apache Iceberg FileIO, multipart uploads, cloud storage error mapping and test assertions.

## Index

| ID | Rule | Focus |
| --- | --- | --- |
| `S3-01` | [Error Mapping Fidelity](#s3-01-error-mapping-fidelity-no-misleading-error-kinds) | Never map 401/403 auth errors to `DataInvalid` |
| `S3-02` | [0-Byte / Empty File Multipart Upload](#s3-02-0-byte--empty-file-multipart-upload-400-malformedxml) | Avoid `CompleteMultipartUpload` with 0 parts |
| `S3-03` | [S3 Multipart 5 MiB Minimum Part Size](#s3-03-s3-multipart-5-mib-minimum-part-size-rule) | Buffer non-final parts to >= 5 MiB |
| `S3-04` | [Multipart Upload Resource Leak on Error / Drop](#s3-04-multipart-upload-resource-leak-on-error--drop) | Abort in-flight uploads via RAII drop guards |
| `S3-05` | [Writer State Machine Guards](#s3-05-writer-state-machine-guards) | Reject `write()` after `close()`, make `close()` idempotent |
| `S3-06` | [S3 URL & Path Parsing](#s3-06-s3-url--path-parsing-leading-slashes--percent-encoding) | Trim leading `/` and prevent percent-encoding double-decode |
| `S3-07` | [False-Positive Substring Leak in Cloud Test Assertions](#s3-07-false-positive-substring-leak-in-cloud-test-assertions) | Match deterministic server codes, not URI substrings |

---

## `S3-01`: Error Mapping Fidelity (No Misleading Error Kinds)

* **Observed In**: Apache Iceberg Rust, OpenDAL, AWS S3 SDK integrations.
* **The Pitfall**: Mapping HTTP `401 Unauthorized` or `403 Forbidden` (`object_store::Error::PermissionDenied` / `Unauthenticated`) to `ErrorKind::DataInvalid`.
* **Why It Breaks**: Misleads database query engines and callers into assuming the stored Parquet/metadata file is corrupt on disk, triggering data recovery routines instead of alerting operators on expired AWS IAM credentials or IAM role misconfigurations.
* **The Rule**:
  - `NotFound` -> `ErrorKind::NotFound`
  - `AlreadyExists` -> `ErrorKind::AlreadyExists`
  - `PermissionDenied` / `Unauthenticated` -> `ErrorKind::PermissionDenied` (or preserved with clear context in `ErrorKind::Unexpected`)
  - **Never** convert auth/permission failures into `DataInvalid`.

```rust
// BAD: Converting HTTP 401/403 or permission denied into DataInvalid
match err {
    object_store::Error::PermissionDenied { .. } => {
        Error::new(ErrorKind::DataInvalid, "failed to read manifest")
    }
}

// GOOD: Preserve permission and authentication errors
match err {
    object_store::Error::NotFound { .. } => Error::new(ErrorKind::NotFound, err),
    object_store::Error::AlreadyExists { .. } => Error::new(ErrorKind::AlreadyExists, err),
    object_store::Error::PermissionDenied { .. } | object_store::Error::Unauthenticated { .. } => {
        Error::new(ErrorKind::PermissionDenied, err)
    }
    _ => Error::new(ErrorKind::Unexpected, err),
}
```

---

## `S3-02`: 0-Byte / Empty File Multipart Upload (`400 MalformedXML`)

* **The Pitfall**: Calling `upload.complete()` (`CompleteMultipartUpload`) with zero parts when a writer is closed without writing any bytes (e.g., creating an empty `.parquet` or `.touch` file).
* **Why It Breaks**: AWS S3 Multipart Upload specification requires at least **1 part** (or using single `put_object`). Calling `CompleteMultipartUpload` with `<CompleteMultipartUpload></CompleteMultipartUpload>` (empty part list) causes S3 to reject with `400 MalformedXML`.
* **The Rule**: If `writer.close()` is called and 0 bytes / 0 parts were flushed, handle empty files via direct `put_object` (single-shot PUT) or upload a 0-byte part #1 before calling `complete()`.

```rust
// GOOD: Handle 0-byte closes explicitly
pub async fn close(&mut self) -> Result<()> {
    if self.uploaded_parts.is_empty() && self.buffer.is_empty() {
        // Upload a 0-byte part or fallback to direct put_object
        self.upload_empty_part().await?;
    }
    self.complete_multipart().await
}
```

---

## `S3-03`: S3 Multipart 5 MiB Minimum Part Size Rule

* **The Pitfall**: Flushing intermediate multipart upload parts smaller than **5 MiB (5,242,880 bytes)**.
* **Why It Breaks**: AWS S3 enforces that every part in a multipart upload **except the last part** must be >= 5 MiB. Emitting smaller intermediate parts causes S3 to fail `CompleteMultipartUpload` with `EntityTooSmall`.
* **The Rule**:
  - Buffer written byte chunks in memory until the buffer reaches >= 5 MiB.
  - Only flush intermediate parts once buffer >= 5 MiB.
  - Only the final chunk flushed during `close()` is permitted to be < 5 MiB.

---

## `S3-04`: Multipart Upload Resource Leak on Error / Drop

* **The Pitfall**: Holding an in-flight `MultipartUpload` session and dropping the writer or returning early on error without calling `abort()`.
* **Why It Breaks**: Uploaded parts remain stored in AWS S3 indefinitely, accumulating silent cloud storage billing unless aborted or cleaned by an S3 bucket lifecycle policy.
* **The Rule**:
  - Implement RAII Drop Guards or explicit cleanup on error paths.
  - Log abort failures with `tracing::warn!`—**never panic inside `Drop`**.
  - Cross-reference `ASYNC-06` (`concurrency-and-async.md`) to avoid premature `.take()` across `.await` points defeating this guard.

```rust
// GOOD: RAII drop cleanup
if let Some(upload) = self.upload.take() {
    tokio::spawn(async move {
        if let Err(e) = upload.abort().await {
            tracing::warn!(error = %e, "failed to abort orphaned multipart upload");
        }
    });
}
```

---

## `S3-05`: Writer State Machine Guards

* **The Pitfall**: Calling `write()` after `close()` or calling `close()` twice corrupting state, panicking, or firing duplicate network calls.
* **The Rule**:
  - Model writer state explicitly (`Open`, `Closing`, `Closed`, `Failed`) or take the inner writer/upload handle via `.take()` upon terminal completion.
  - Calling `write()` after `close()` must return `Err(ErrorKind::Unexpected)`.
  - Calling `close()` on an already closed writer must be a safe, idempotent no-op `Ok(())`.

---

## `S3-06`: S3 URL & Path Parsing (Leading Slashes & Percent Encoding)

* **The Pitfall**:
  1. Using `url.path()` directly without trimming leading `/` -> S3 key becomes `//my-folder/file.parquet` instead of `my-folder/file.parquet`. S3 treats leading slashes as a literal empty folder key.
  2. Double-decoding percent-encoded paths (e.g., `path%20with%20spaces` decoded twice or broken).
* **The Rule**:
  - Always `url.path().trim_start_matches('/')`.
  - Parse bucket and key in a single helper (`parse_s3_url`) returning a structured `StoreAndPath { bucket, path, scheme }` to avoid repeated string slicing across calls.

---

## `S3-07`: False-Positive Substring Leak in Cloud Test Assertions

* **Observed In**: Apache Iceberg Rust S3/MinIO SSE-KMS integration tests.
* **The Pitfall**: Matching a generic substring (e.g., `err_str.contains("kms")`) when asserting that a cloud emulator (like MinIO) rejected an unconfigured feature.
* **Why It Breaks**: When `iceberg::Error` displays the failed request URL, the test filename/key (e.g., `s3://bucket/test_file_io_s3_sse_kms_default`) embeds `"kms"`. Any failure—connection refused, `403 Forbidden`, `404 NoSuchBucket`—stringifies with `"kms"` and passes green without the client ever sending the encryption header.
* **The Rule**: Match **only** deterministic server status codes or unambiguous error payloads, never generic tokens that can appear in request URIs.

```rust
// BAD: "kms" appears inside the test URL path ("s3://bucket/test_sse_kms_default")
fn assert_minio_kms_rejection(err: &iceberg::Error) {
    let err_str = err.to_string();
    assert!(
        err_str.contains("501")
            || err_str.contains("NotImplemented")
            || err_str.contains("kms") // BUG: Matches the request URL in iceberg::Error!
    );
}

// GOOD: Match only explicit KES-less server rejection signals
fn assert_minio_kms_rejection(err: &iceberg::Error) {
    let err_str = err.to_string();
    assert!(
        err_str.contains("501")
            || err_str.contains("NotImplemented")
            || err_str.contains("KMS is not configured")
            || err_str.contains("ServerNotInitialized")
            || err_str.contains("A header you provided implies functionality that is not implemented"),
        "Expected KMS rejection from KES-less MinIO confirming SSE header was sent, got: {err_str}"
    );
}
```
