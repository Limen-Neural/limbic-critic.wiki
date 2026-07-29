# Project Structure

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```text
limbic-critic/
├── src/
│   ├── lib.rs              # re-exports + README as crate docs
│   ├── environment.rs      # Environment trait
│   ├── critic.rs           # SimpleCritic, TDCritic
│   └── modulators.rs       # ModulatorVector
├── examples/
│   └── generic_environment.rs
├── docs/
│   ├── BOUNDARY_MATRIX.md
│   └── logo.png
├── .github/workflows/
│   ├── ci.yml
│   ├── coverage.yml
│   └── qodana_code_quality.yml
├── codecov.yml / qodana.yaml
├── Cargo.toml              # rust-version = "1.85", no deps
└── LICENSE-MIT / LICENSE-APACHE-2.0
```

## Crate metadata

| Field | Value |
|-------|-------|
| package | `limbic-critic` |
| lib | `limbic_critic` |
| version | `0.2.0` |
| edition | `2024` |
| MSRV | `1.85` |
| dependencies | **none** |
| release | opt-level 3, LTO, codegen-units 1 |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main)*
