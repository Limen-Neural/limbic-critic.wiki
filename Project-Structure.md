# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
limbic-critic/
├── src/
│   ├── lib.rs              # re-exports + README as crate docs
│   ├── environment.rs      # Environment trait
│   ├── critic.rs           # SimpleCritic, TDCritic
│   ├── error.rs            # CriticError, CriticField, NonFiniteKind
│   └── modulators.rs       # ModulatorVector
├── examples/
│   └── generic_environment.rs
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BOUNDARY_MATRIX.md
│   └── logo.png
├── .github/workflows/
│   ├── ci.yml
│   ├── coverage.yml
│   ├── linear-release.yml
│   └── sonarqube.yml
├── codecov.yml
├── Cargo.toml              # rust-version = "1.98.1", closed-by-default include, no deps
└── LICENSE-MIT / LICENSE-APACHE-2.0
```

## Crate metadata

| Field | Value |
|-------|-------|
| package | `limbic-critic` |
| lib | `limbic_critic` |
| version | `0.3.0` (first crates.io publish) |
| edition | `2024` |
| MSRV | `1.98.1` (lockstep: Cargo.toml + toolchain + CI) |
| dependencies | **none** |
| release | opt-level 3, LTO, codegen-units 1 |

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
