# limbic-critic

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/limbic-critic?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Neuromodulatory reward-shaping primitive for SNN plasticity systems (not a full actor-critic or RL framework).**

**Version:** 0.3.0 (first crates.io publish) | **Edition:** 2024 | **MSRV:** 1.98.1 | **License:** MIT OR Apache-2.0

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
| [Overview](Overview) | Wiki map and sources |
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

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main, through PR #36)*

*Devin DeepWiki: [limbic-critic](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/limbic-critic?branch=main) @ `bf948a7`*
