# limbic-critic

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Neuromodulatory reward shaping and RL critic functions for SNNs.**

**Version:** 0.2.0 | **Edition:** 2024 | **MSRV:** 1.85 | **License:** MIT OR Apache-2.0

Translates any external objective into biological neuromodulator concentrations for reward-modulated learning (e.g. neuromod `rm_stdp`). Pure computation: **zero crate dependencies**, no I/O, no domain-specific environments.

## Architecture (condensed)

| Piece | Role |
|-------|------|
| **`Environment` trait** | Any measurable external system (score, PnL, loss, …) |
| **Critics** | `SimpleCritic` (stateless) · `TDCritic` (EMA of TD error) |
| **`ModulatorVector`** | dopamine, serotonin, acetylcholine, norepinephrine |

## Start Here

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Install, example, develop |
| [Project Structure](Project-Structure) | Modules and layout |
| [Architecture](Architecture) | Ownership and pipeline |
| [Environment Trait](Environment-Trait) | Signals and defaults |
| [Critics](Critics) | SimpleCritic vs TDCritic mappings |
| [ModulatorVector](ModulatorVector) | Output fields and ranges |
| [Public API](Public-API) | Crate exports |
| [Testing](Testing) | Unit coverage notes |
| [CI and Quality](CI-and-Quality) | GHA, Codecov, Qodana |
| [Boundary Matrix](Boundary-Matrix) | LIM-9 ownership |
| [Ecosystem](Ecosystem) | Sibling crates |
| [Glossary](Glossary) | Terms |

## Quick Commands

```bash
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
cargo run --example generic_environment
cargo doc --no-deps --all-features
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main, through PR #36)*
