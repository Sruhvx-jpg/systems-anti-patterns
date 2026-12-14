# Systems & Code Audit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Antigravity%20%7C%20Claude%20%7C%20Codex-blueviolet.svg)](#installation)

Domain-indexed agent skill for catching systems anti-patterns, bugs, RFC violations, and code improvements across **Rust**, **Go**, **TypeScript**, and **Build/CI**.

## Skill Index

```text
systems-and-code-audit/
├── SKILL.md                                   # Skill router + master rule index
└── references/
    ├── storage-and-s3.md                      # S3-01..S3-07   Cloud storage, S3 multipart, error mapping
    ├── concurrency-and-async.md               # ASYNC-01..07   Streams, Tokio, cancellation, lock scopes
    ├── protocols-and-networking.md            # PROTO-01..06   RFC verification, HTTP/1.1, HTTP/2, WS, MIME, TLS
    ├── api-auth-and-serialization.md          # API-01..05     Auth errors, JSON int64, SSE aborts, LLM harnesses
    ├── rust-memory-and-types.md               # RUST-01..07    Drop/allocators, Bytes, expect, non_exhaustive, newtypes, Arc<[T]>
    ├── go-systems-and-idioms.md               # GO-01..07      Line of sight, secret expansion, BOM bounds, rows.Err, pgzip, validation
    ├── build-ci-and-hygiene.md                # CI-01..03      Makefile deps, Cargo workspace hoisting, pub const hygiene
    └── audit-methodology.md                   # Layers 0-4     5-layer audit methodology & comprehensive checklist
```

## Installation

```bash
# Antigravity CLI
git clone https://github.com/Sruhvx-jpg/systems-anti-patterns.git ~/.gemini/config/skills/systems-and-code-audit

# Claude / Agent Skills Standard
git clone https://github.com/Sruhvx-jpg/systems-anti-patterns.git ~/.agents/skills/systems-and-code-audit
```

## Contributing

Contributions are welcome — no formal rules. If you want to add or improve something, just submit a PR. If you spot a problem with an existing rule or skill, open an issue.

## License

[MIT License](LICENSE) © 2026 Sruhvx-jpg
