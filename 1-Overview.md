<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [src/error.rs](src/error.rs)
- [src/lib.rs](src/lib.rs)

</details>



The `limbic-critic` crate serves as the computational "limbic system" within the Limen-Neural ecosystem. Its primary function is **reward shaping**: translating abstract objective metrics from an external environment into biological neuromodulator concentrations used to drive synaptic plasticity in Spiking Neural Networks (SNNs) [README.md:1-7]().

This library acts as a pure-computation bridge between high-level performance indicators and neuromodulatory mechanisms [README.md:9-13](). By abstracting the "critic" logic, it allows SNN models to remain agnostic to the specific domain they are operating in, whether it be a physical simulation, financial data, or robotic control [README.md:15-21]().

### System Context Diagram

The following diagram illustrates how `limbic-critic` interacts with the broader ecosystem and maps natural language concepts to specific code entities.

**Limbic-Critic Integration Flow**
```mermaid
graph TD
    subgraph "External_Domain"
        [Environment] ["Environment Trait Implementation"]
    end

    subgraph "limbic-critic_Crate"
        [Critic] ["SimpleCritic / TDCritic"]
        [ModulatorVector] ["ModulatorVector"]
    end

    subgraph "Supervisor_App_Layer"
        [Bridge] ["Bridge Adapter (plasticity-lab)"]
    end

    subgraph "neuromod_Crate"
        [RMSTDP] ["neuromod::rm_stdp"]
    end

    [Environment] -- "provides objective/volatility/stress" --> [Critic]
    [Critic] -- "assess() / try_assess()" --> [ModulatorVector]
    [ModulatorVector] -- "dopamine/serotonin/norepinephrine" --> [Bridge]
    [Bridge] -- "NeuroModulators" --> [RMSTDP]
```
Sources: [src/lib.rs:5-13](), [README.md:46-57](), [docs/ARCHITECTURE.md:24-35]()

---

### Project Purpose and Mission

The mission of `limbic-critic` is to provide a generalized engine for neuromodulatory signals. It does not handle I/O or SNN simulation itself; instead, it focuses on the mathematical mapping of "error" and "success" into constrained `f32` vectors representing biological modulators like Dopamine, Serotonin, Acetylcholine, and Norepinephrine [README.md:9-21](). It is explicitly **not** a full actor-critic framework, learned value function, or RL training framework [README.md:8-9]().

For details on the crate's mission, its role as a pure-computation reward shaping primitive, and its position in the Limen-Neural stack, see **[Project Purpose and Mission](#1.1)**.

Sources: [README.md:7-24](), [docs/ARCHITECTURE.md:15-21]()

---

### Core Components and Public API

The codebase is organized into four core modules (`critic`, `environment`, `error`, and `modulators`) that define the interaction between the external world and the agent's internal reward state [src/lib.rs:5-8]().

| Module | Primary Code Entities | Responsibility |
| :--- | :--- | :--- |
| **Environment** | `trait Environment` | Defines the interface for external objectives, volatility, surprise, and stress signals [src/lib.rs:11](), [src/environment.rs:1-40]() |
| **Critic** | `struct SimpleCritic`, `struct TDCritic`, `enum InvalidAlpha` | Implements reward mapping and Temporal Difference shaping algorithms [src/lib.rs:10](), [src/critic.rs:1-50]() |
| **Error** | `enum CriticError`, `enum CriticField`, `enum NonFiniteKind` | Provides typed error handling for checked critic assessments (`try_assess`) [src/lib.rs:12](), [src/error.rs:1-135]() |
| **Modulators** | `struct ModulatorVector` | Data structure representing the biological neuromodulator concentrations [src/lib.rs:13](), [src/modulators.rs:1-40]() |

**Code Entity Relationship**
```mermaid
graph LR
    subgraph "src/environment.rs"
        [Environment] ["Environment Trait"]
    end

    subgraph "src/critic.rs"
        [SimpleCritic] ["SimpleCritic"]
        [TDCritic] ["TDCritic"]
    end

    subgraph "src/error.rs"
        [CriticError] ["CriticError"]
    end

    subgraph "src/modulators.rs"
        [ModulatorVector] ["ModulatorVector"]
    end

    [UserDomain] -. "Implements" .-> [Environment]
    [Environment] -- "Passed to assess() / try_assess()" --> [SimpleCritic]
    [Environment] -- "Passed to assess() / try_assess()" --> [TDCritic]
    [SimpleCritic] -- "returns" --> [ModulatorVector]
    [TDCritic] -- "returns" --> [ModulatorVector]
    [SimpleCritic] -- "may return" --> [CriticError]
    [TDCritic] -- "may return" --> [CriticError]
```
Sources: [src/lib.rs:5-13](), [src/error.rs:125-133]()

For details on the crate root re-exports and module declarations, see **[Public API Surface (src/lib.rs)](#1.3)**.

---

### Repository Structure and Build Configuration

The repository follows standard Rust conventions, utilizing `Cargo.toml` for dependency management and build optimization.

*   **Zero Runtime Dependencies**: The crate has no runtime dependencies to ensure it remains domain-agnostic and portable [README.md:109-112](). Notably, `neuromod` is a forbidden direct dependency to maintain architectural boundaries [README.md:97-101]().
*   **Build Metadata**: The crate specifies an MSRV of Rust 1.98.1 (`rust-version` in `Cargo.toml`), edition 2024, and release LTO profiles [README.md:40]().
*   **Artifacts & Packaging**: Closed-by-default crates.io include surface and strict packaging checks are enforced in CI.

For a full breakdown of the directory layout, Cargo configuration, and docs.rs metadata, see **[Repository Structure and Build Configuration](#1.2)**.

Sources: [README.md:40](), [docs/BOUNDARY_MATRIX.md:1-50]()

---

### Usage Overview

Integrating `limbic-critic` involves implementing the `Environment` trait for your specific domain, selecting an appropriate critic (`SimpleCritic` or `TDCritic`), handling validation via `try_assess`, and passing the resulting `ModulatorVector` to an application bridge [README.md:63-75]().

For a practical guide, step-by-step implementation examples, and version history, see **[Usage Guide](#3)**.

Sources: [README.md:63-75](), [examples/generic_environment.rs:1-30]()
