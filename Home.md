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

## Devin DeepWiki mirror

Mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `bf948a7`, branch `main`) by **Devin (Cognition)**.

- [1. Overview](deepwiki/1-Overview)
- [1.1. Project Purpose and Mission](deepwiki/1.1-Project-Purpose-and-Mission)
- [1.2. Repository Structure and Build Configuration](deepwiki/1.2-Repository-Structure-and-Build-Configuration)
- [1.3. Public API Surface (src/lib.rs)](deepwiki/1.3-Public-API-Surface-srclibrs)
- [2. Core Architecture](deepwiki/2-Core-Architecture)
- [2.1. The Environment Trait](deepwiki/2.1-The-Environment-Trait)
- [2.2. Critic Implementations](deepwiki/2.2-Critic-Implementations)
- [2.2.1. SimpleCritic: Stateless Reward Mapping](deepwiki/2.2.1-SimpleCritic-Stateless-Reward-Mapping)
- [2.2.2. TDCritic: Temporal Difference Learning](deepwiki/2.2.2-TDCritic-Temporal-Difference-Learning)
- [2.2.3. Error Handling and Numerical Safety](deepwiki/2.2.3-Error-Handling-and-Numerical-Safety)
- [2.3. ModulatorVector Output Structure](deepwiki/2.3-ModulatorVector-Output-Structure)
- [3. Usage Guide](deepwiki/3-Usage-Guide)
- [3.1. Implementing the Environment Trait](deepwiki/3.1-Implementing-the-Environment-Trait)
- [3.2. GenericEnv Example Walkthrough](deepwiki/3.2-GenericEnv-Example-Walkthrough)
- [3.3. Version History and Migration](deepwiki/3.3-Version-History-and-Migration)
- [4. Ecosystem Boundaries and Governance](deepwiki/4-Ecosystem-Boundaries-and-Governance)
- [4.1. Boundary Matrix and Ownership Rules](deepwiki/4.1-Boundary-Matrix-and-Ownership-Rules)
- [4.2. Related Crates and Integration Points](deepwiki/4.2-Related-Crates-and-Integration-Points)
- [4.3. Contributing and Agent Guidelines](deepwiki/4.3-Contributing-and-Agent-Guidelines)
- [5. Quality, CI and Release Infrastructure](deepwiki/5-Quality-CI-and-Release-Infrastructure)
- [5.1. Unit Tests: Critic and Environment](deepwiki/5.1-Unit-Tests-Critic-and-Environment)
- [5.2. CI Pipeline and Package Surface Enforcement](deepwiki/5.2-CI-Pipeline-and-Package-Surface-Enforcement)
- [5.3. Coverage and Static Analysis](deepwiki/5.3-Coverage-and-Static-Analysis)
- [5.4. Linear Release Automation](deepwiki/5.4-Linear-Release-Automation)
- [6. Licensing and REUSE Compliance](deepwiki/6-Licensing-and-REUSE-Compliance)
- [6.1. MIT and Apache-2.0 Dual License](deepwiki/6.1-MIT-and-Apache-20-Dual-License)
- [6.2. REUSE.toml and SPDX Annotations](deepwiki/6.2-REUSEtoml-and-SPDX-Annotations)
- [7. Glossary](deepwiki/7-Glossary)
