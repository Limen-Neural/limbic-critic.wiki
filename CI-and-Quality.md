# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## `ci.yml` — Build & Test

On push/PR to `main`:

- Checkout SHA-pinned, no credentials persist
- Pinned Rust 1.98.1 everywhere (`rust-version`, `rust-toolchain.toml`, CI/coverage pins must agree — CI fails otherwise)
- Swatinem rust-cache
- Build and Test matrix: ubuntu, macOS, Windows (`fail-fast: false`); fmt/doc Linux-only
- `cargo fmt --check`
- `cargo clippy --all-targets --all-features -- -D warnings`
- **`cargo doc --no-deps --all-features`** with `RUSTDOCFLAGS=-D warnings` (PR #36)
- `cargo build` / `cargo test --all-features`
- `cargo package` job: closed-by-default exact-inventory diff of `cargo package --list` (GH#72)

## `coverage.yml` — Codecov

Separate observability workflow:

- llvm-tools, cargo-llvm-cov, nextest
- `cargo llvm-cov nextest --all-features --profile ci --lcov`
- Upload lcov + JUnit via Codecov actions (token when present)

## SonarQube + Linear Release

`sonarqube.yml` (SonarQube Cloud, needs `SONAR_TOKEN`) and `linear-release.yml` (syncs GitHub into the Linear `limbic-critic 0.3.0` release; completes on `v*` tags).

## Removed

Qodana Cloud scan (was `qodana_code_quality.yml` + `qodana.yaml`) — membership expired and removed; Clippy and Codecov remain.

## Local bar

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo doc --no-deps --all-features
```

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
