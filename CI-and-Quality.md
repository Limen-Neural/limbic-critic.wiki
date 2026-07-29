# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `ci.yml` — Build & Test

On push/PR to `main`:

- Checkout SHA-pinned, no credentials persist
- Stable Rust + clippy + rustfmt
- Swatinem rust-cache
- `cargo fmt --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- **`cargo doc --no-deps --all-features`** with `RUSTDOCFLAGS=-D warnings` (PR #36)
- `cargo build` / `cargo test --all-features`

## `coverage.yml` — Codecov

Separate observability workflow:

- llvm-tools, cargo-llvm-cov, nextest
- `cargo llvm-cov nextest --all-features --profile ci --lcov`
- Upload lcov + JUnit via Codecov actions (token when present)

## Qodana

`qodana_code_quality.yml` + `qodana.yaml` for static analysis.

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo doc --no-deps --all-features
```

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main)*
