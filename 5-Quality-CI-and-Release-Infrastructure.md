<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Quality, CI and Release Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [.github/workflows/coverage.yml](.github/workflows/coverage.yml)
- [rust-toolchain.toml](rust-toolchain.toml)

</details>



This page provides a high-level overview of the testing methodologies, continuous integration workflows, coverage reporting, static analysis tools, and release automation pipelines governing the `limbic-critic` crate. The quality infrastructure is structured around strict type safety, MSRV lockstep enforcement, supply-chain security via SHA-pinned actions, and automated package surface verification.

---

## 5.1 Unit Tests: Critic and Environment

Unit testing within `limbic-critic` is embedded directly alongside the implementation code in `src/critic.rs` and `src/environment.rs`. The test suite verifies mathematical correctness, clamping boundaries, numerical edge cases (such as non-finite values), and temporal difference sequences using dedicated mock environments like `ConstEnv`, `VolatileEnv`, `TestEnv`, and `MinimalEnv`.

**Test Environment to Critic Mapping**
```mermaid
graph TD
    subgraph "Code Entity Space (src/critic.rs)"
        SC["SimpleCritic"]
        TC["TDCritic"]
        CE["ConstEnv"]
        VE["VolatileEnv"]
    end

    subgraph "Natural Language Space"
        RO["Reward Objective"]
        ST["System Stress"]
        TD["Temporal Difference Error"]
    end

    CE -- "supplies static" --> RO
    VE -- "simulates dynamic" --> RO
    SC -- "assesses" --> CE
    TC -- "assesses" --> VE
    TC -- "computes" --> TD
    SC -- "maps" --> ST
```
Sources: [.github/workflows/ci.yml:109-111](), [rust-toolchain.toml:1-10]()

For detailed documentation on mock environments, clamping behaviors, TD calculation sequences, and trait-object safety tests, see [Unit Tests: Critic and Environment](#5.1).

---

## 5.2 CI Pipeline and Package Surface Enforcement

The automated validation pipeline is defined in `.github/workflows/ci.yml`. It runs across a multi-OS matrix (`ubuntu-latest`, `macos-latest`, `windows-latest`) using SHA-pinned GitHub Actions for supply-chain security [.github/workflows/ci.yml:10-27](). A dedicated MSRV lockstep script validates that `Cargo.toml`, `rust-toolchain.toml`, and workflow pins remain strictly aligned on Rust `1.99.0` [.github/workflows/ci.yml:42-83](). Additionally, the `package` job enforces a closed-by-default exact-inventory diff of `cargo package` contents to prevent unintended file leaks [.github/workflows/ci.yml:112-171]().

**CI Validation Workflow**
```mermaid
graph LR
    subgraph "Code Entity Space (.github/workflows/ci.yml)"
        V["validate job"]
        P["package job"]
        MSRV["Verify MSRV Script"]
        INV["Exact Inventory Diff"]
    end

    subgraph "Natural Language Space"
        SF["Supply-Chain Security"]
        LS["Toolchain Lockstep"]
        PS["Package Surface Control"]
    end

    V --> MSRV
    MSRV --> LS
    P --> INV
    INV --> PS
    R["reuse job"] --> RL["REUSE / SPDX licensing"]
```
Since [#93](https://github.com/Limen-Neural/limbic-critic/pull/93) a third job, `reuse`, runs `fsfe/reuse-action` (SHA-pinned v5.0.0) so licensing regressions fail CI ([5.2](5.2-CI-Pipeline-and-Package-Surface-Enforcement#the-reuse-job-reuse-lint)).

Sources: [.github/workflows/ci.yml:10-185]()

For details on the validate matrix, MSRV script logic, and the closed-by-default package inventory, see [CI Pipeline and Package Surface Enforcement](#5.2).

---

## 5.3 Coverage and Static Analysis

Code coverage and telemetry are handled independently via `.github/workflows/coverage.yml`, utilizing `cargo-llvm-cov` combined with `nextest` for unified test execution and lcov report generation for Codecov [.github/workflows/coverage.yml:37-62](). Toolchain pinning is enforced via `rust-toolchain.toml` [rust-toolchain.toml:1-10](). Static analysis is further reinforced through SonarQube and DeepSource configurations to maintain high code hygiene.

**Coverage and Analysis Architecture**
```mermaid
graph TD
    subgraph "Code Entity Space (.github/workflows/coverage.yml)"
        CC["cargo-llvm-cov"]
        NX["nextest"]
        COV["Codecov Action"]
    end

    subgraph "Natural Language Space"
        RG["Line Coverage Metrics"]
        TE["Test Execution Isolation"]
        SA["Static Code Quality"]
    end

    NX --> CC
    CC --> COV
    COV --> RG
```
Sources: [.github/workflows/coverage.yml:32-62](), [rust-toolchain.toml:7-10]()

For complete details on coverage thresholds, `nextest.toml` configuration, and static analysis integrations, see [Coverage and Static Analysis](#5.3).

---

### README status badges

Since PR #77 the README header carries four badges [README.md:3-6]():

| Badge | Target |
| :--- | :--- |
| CI | `ci.yml` workflow status on `main` |
| codecov | Codecov project for `Limen-Neural/limbic-critic` (fed by `coverage.yml`) |
| Maintainability | Qlty project page `qlty.sh/gh/Limen-Neural/projects/limbic-critic` |
| License | MIT OR Apache-2.0 |

The Qlty badge is a maintainability score from an external service. The repo has no Qlty config file. CodeScene code health is also tracked outside the repo: PR #78 refactored `src/critic.rs` to recover its CodeScene score (see [Critic Implementations](2.2-Critic-Implementations)).

---

## 5.4 Linear Release Automation

Release orchestration is managed through GitHub Actions workflows such as `.github/workflows/linear-release.yml`. This pipeline handles concurrency control, version resolution from git tags versus `workflow_dispatch` triggers, and synchronization with issue-tracking systems using the `linear-release-action`. Commits adhere strictly to the `RM-xxxx` naming convention.

**Release Pipeline Flow**
```mermaid
graph TD
    subgraph "Code Entity Space (.github/workflows/linear-release.yml)"
        TRIG["Workflow Triggers"]
        VR["Version Resolution"]
        LRA["linear-release-action"]
    end

    subgraph "Natural Language Space"
        RC["Release Candidate Sync"]
        TC["Tag Concurrency Queue"]
        RM["RM-xxxx Commit Governance"]
    end

    TRIG --> VR
    VR --> LRA
    LRA --> RC
```
Sources: [.github/workflows/ci.yml:4-8]()

For detailed specifications on triggers, version resolution mechanics, and release tracking commands, see [Linear Release Automation](#5.4).

---

Sources: [.github/workflows/ci.yml:1-171](), [.github/workflows/coverage.yml:1-62](), [rust-toolchain.toml:1-10]()
