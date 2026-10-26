![Banner](images/banner.jpg)

# limbic-critic

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/limbic-critic?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Neuromodulatory reward-shaping primitive for SNN plasticity systems (not a full actor-critic or RL framework).**

**Version:** 0.3.0 (first crates.io publish) | **Edition:** 2024 | **MSRV:** 1.99.0 (`Cargo.toml` `rust-version`, `rust-toolchain.toml`, `ci.yml`, `coverage.yml` in lockstep) | **Runtime deps:** none | **License:** MIT OR Apache-2.0

> **Install:** `limbic-critic` 0.3.0 is on crates.io (`cargo add limbic-critic`). The published 0.3.0 declares `rust_version` **1.98.1**. `main` now pins **1.99.0**, so the next release will need Rust 1.99.0 or later. (The README's Getting Started still says "Until published on crates.io, depend on the git repository". That is out of date: 0.3.0 was published 2026-09-16.)

README badges: CI · Codecov · Qlty Maintainability · License ([details](5-Quality-CI-and-Release-Infrastructure)).

### Since 0.3.0 (on `main`, unreleased)

| Change | PR | What it means |
|---|---|---|
| MSRV 1.98.1 → **1.99.0** | #79 (LIM-1510) | All four pins moved together. Contributors need Rust 1.99.0. |
| Private critic domain types | #78 (LIM-1491) | `src/critic.rs` uses newtypes (`Objective`, `TdError`, `EmaReward`, `Alpha`, …) and observation structs internally. Public API unchanged. See [Critic Implementations](2.2-Critic-Implementations). |
| README badges | #77 | CI, Codecov, and Qlty Maintainability badges. |




> Originally mirrored from **Devin DeepWiki** (generated 2026-09-19, commit `bf948a71`) by **Devin (Cognition)**. Refreshed 2026-10-20 against `main` @ `9e36ce2` by Wiki Keeper (Grok Bot): the code wins wherever it disagrees with the mirror.
> Source: [Devin wiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/Limen-Neural/limbic-critic?branch=main)

## Start here

| Section | What's inside |
|---------|---------------|
| [1. Overview](1-Overview) | The limbic-critic crate serves as the computational "limbic system" within the Limen-Neural ecosystem. Its pri… |
| [2. Core Architecture](2-Core-Architecture) | The limbic-critic crate is structured around a unidirectional data flow: an external system implements the The… |
| [3. Usage Guide](3-Usage-Guide) | Practical guide for integrating limbic-critic into your codebase: implementing the Environment trait, choosing… |
| [4. Ecosystem Boundaries and Governance](4-Ecosystem-Boundaries-and-Governance) | This page defines the operational, architectural, and governance limits of limbic-critic within the Limen-Neur… |
| [5. Quality, CI and Release Infrastructure](5-Quality-CI-and-Release-Infrastructure) | This page provides a high-level overview of the testing methodologies, continuous integration workflows, cover… |
| [6. Licensing and REUSE Compliance](6-Licensing-and-REUSE-Compliance) | The limbic-critic crate is distributed under a dual-license model (MIT OR Apache-2.0) and adopts the REUSE sta… |
| [7. Glossary](7-Glossary) | This page provides technical definitions for codebase-specific terms, biological metaphors, reinforcement lear… |

<details>
<summary><b>Full index</b> — 29 pages</summary>

- [1. Overview](1-Overview)
- [1.1. Project Purpose and Mission](1.1-Project-Purpose-and-Mission)
- [1.2. Repository Structure and Build Configuration](1.2-Repository-Structure-and-Build-Configuration)
- [1.3. Public API Surface (src/lib.rs)](1.3-Public-API-Surface-srclibrs)
- [2. Core Architecture](2-Core-Architecture)
- [2.1. The Environment Trait](2.1-The-Environment-Trait)
- [2.2. Critic Implementations](2.2-Critic-Implementations)
- [2.2.1. SimpleCritic: Stateless Reward Mapping](2.2.1-SimpleCritic-Stateless-Reward-Mapping)
- [2.2.2. TDCritic: Temporal Difference Learning](2.2.2-TDCritic-Temporal-Difference-Learning)
- [2.2.3. Error Handling and Numerical Safety](2.2.3-Error-Handling-and-Numerical-Safety)
- [2.3. ModulatorVector Output Structure](2.3-ModulatorVector-Output-Structure)
- [2.4. Architecture Contract (docs/ARCHITECTURE.md)](2.4-Architecture-Contract)
- [3. Usage Guide](3-Usage-Guide)
- [3.1. Implementing the Environment Trait](3.1-Implementing-the-Environment-Trait)
- [3.2. GenericEnv Example Walkthrough](3.2-GenericEnv-Example-Walkthrough)
- [3.3. Version History and Migration](3.3-Version-History-and-Migration)
- [4. Ecosystem Boundaries and Governance](4-Ecosystem-Boundaries-and-Governance)
- [4.1. Boundary Matrix and Ownership Rules](4.1-Boundary-Matrix-and-Ownership-Rules)
- [4.2. Related Crates and Integration Points](4.2-Related-Crates-and-Integration-Points)
- [4.3. Contributing and Agent Guidelines](4.3-Contributing-and-Agent-Guidelines)
- [5. Quality, CI and Release Infrastructure](5-Quality-CI-and-Release-Infrastructure)
- [5.1. Unit Tests: Critic and Environment](5.1-Unit-Tests-Critic-and-Environment)
- [5.2. CI Pipeline and Package Surface Enforcement](5.2-CI-Pipeline-and-Package-Surface-Enforcement)
- [5.3. Coverage and Static Analysis](5.3-Coverage-and-Static-Analysis)
- [5.4. Linear Release Automation](5.4-Linear-Release-Automation)
- [6. Licensing and REUSE Compliance](6-Licensing-and-REUSE-Compliance)
- [6.1. MIT and Apache-2.0 Dual License](6.1-MIT-and-Apache-20-Dual-License)
- [6.2. REUSE.toml and SPDX Annotations](6.2-REUSEtoml-and-SPDX-Annotations)
- [7. Glossary](7-Glossary)

</details>

---

*Last updated: 2026-10-20*
*Updated by: Wiki Keeper (Grok Bot): REUSE lint CI job (#93, ca5e830), GH#84 changelog citation (#94), MSRV 1.99.0 (#79), critic domain types (#78), README badges (#77), citation line remap, 13 Mermaid fixes. Earlier mirror by Devin (Cognition)*
*Package tip reference: `4f04c49` (main)*
