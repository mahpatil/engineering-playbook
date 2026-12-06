# Rust Standards

Extends `01-general-coding-standards.md`.

## Tooling

- Toolchain pinned via `rust-toolchain.toml`. CI runs `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo deny`, `cargo audit`.
- Clippy cognitive complexity threshold ≤ 15; `too_many_arguments` at 4; keep functions ≤ 40 lines, files ≤ 400.

## Rules

- Each file opens with a `//!` doc comment: `Purpose: ...`. One primary type or concern per module.
- Workspace layout: small crates with clear dependency direction (domain → application → adapters → binary). The domain crate has no I/O dependencies.
- No `unwrap()` or `expect()` in production paths; allowed in tests and for provable invariants with a comment explaining why. Return `Result` with typed errors (`thiserror` for libraries, `anyhow` only at the binary edge).
- `unsafe` is forbidden by default (`#![forbid(unsafe_code)]`). If required, isolate it in one small module with a safety comment per block and tests.
- Prefer borrowing and iterators over cloning; clone deliberately and visibly.
- Use newtypes and enums to make invalid states unrepresentable. Prefer exhaustive `match` over wildcard arms for domain enums.
- Async: bound every channel and task set; apply timeouts (`tokio::time::timeout`); make cancellation safety explicit; never hold a lock across `.await`.
- SQL via compile-time-checked or parameterised queries only.
- Logging/tracing with structured, allowlisted fields. Do not derive `Debug` on types holding secrets; use a redacting wrapper.
- Tests: unit tests beside code, integration tests in `tests/`, property tests for parsers and validators.
