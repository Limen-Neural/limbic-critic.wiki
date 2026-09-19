<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Ecosystem Boundaries and Governance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/linear-release.yml](.github/workflows/linear-release.yml)
- [CLAUDE.md](CLAUDE.md)
- [docs/BOUNDARY_MATRIX.md](docs/BOUNDARY_MATRIX.md)

</details>



This page defines the operational, architectural, and governance limits of `limbic-critic` within the Limen-Neural ecosystem. As a pure computation library, it occupies a specific niche in the stack, strictly separated from hardware I/O, domain-specific application logic, and sibling spiking neural network (SNN) primitives [docs/BOUNDARY_MATRIX.md:7-9]().

### Purpose and Scope
The primary role of `limbic-critic` is to act as a bridge between abstract environmental observations and biological neuromodulator concentrations [docs/BOUNDARY_MATRIX.md:7-9](). It provides the mathematical framework for reward shaping and credit assignment without coupling to specific sensors, actuators, or deployment targets [docs/BOUNDARY_MATRIX.md:21-25]().

For details on individual child topics, see:
- [Boundary Matrix and Ownership Rules](#4.1)
- [Related Crates and Integration Points](#4.2)
- [Contributing and Agent Guidelines](#4.3)

Sources: [docs/BOUNDARY_MATRIX.md:7-25]()

### Three-Tier Boundary Model
The ecosystem is organized into three distinct layers, each with specific responsibilities and ownership rules. `limbic-critic` resides exclusively in the **Core Library** tier.

**System Architecture and Code Entity Mapping**
```mermaid
graph TD
    subgraph "Deployment_Hardware_Layer"
        direction TB
        Hardware["Spikenaut-Hardware"]
        Bridge["silicon-bridge"]
    end

    subgraph "Supervisor_App_Layer"
        direction TB
        Daemon["brainstem-daemon"]
        EnvImpl["GenericEnv (Environment Impl)"]
    end

    subgraph "Core_Library_Layer"
        direction TB
        CriticCrate["limbic-critic (struct_TDCritic / struct_SimpleCritic)"]
        NeuromodCrate["neuromod (struct_NeuroModulators)"]
    end

    Hardware -- "Sensor Data" --> Bridge
    Bridge -- "Raw Signals" --> Daemon
    Daemon -- "Implements" --> EnvImpl
    EnvImpl -- "trait_Environment" --> CriticCrate
    CriticCrate -- "struct_ModulatorVector" --> AppAdapter["App-Layer Bridge Adapter"]
    AppAdapter -- "Maps to" --> NeuromodCrate
    NeuromodCrate -- "rm_stdp" --> Daemon
```
*Sources: [docs/BOUNDARY_MATRIX.md:44-48](), [docs/BOUNDARY_MATRIX.md:59-59](), [CLAUDE.md:46-54]()*

### Boundary Matrix and Ownership Rules
The `limbic-critic` crate enforces strict ownership rules to remain domain-agnostic and portable across different SNN applications. Notably, it maintains zero runtime dependencies; even sibling crates like `neuromod` are forbidden as direct dependencies to prevent circular coupling [docs/BOUNDARY_MATRIX.md:33-35](), [CLAUDE.md:16-18]().

*   **Owned by Limbic-Critic**: Reward shaping algorithms (`SimpleCritic`, `TDCritic`), the `Environment` trait definition, checked numerical assessment (`try_assess`), and the `ModulatorVector` output structure [docs/BOUNDARY_MATRIX.md:11-17]().
*   **Not Owned**: Actor-critic loops, domain-specific reward calculations, I/O, networking, hardware access, or SNN training loops [docs/BOUNDARY_MATRIX.md:19-25]().

For a complete breakdown of allowed dependencies (such as `serde` and `rand`) versus forbidden dependencies, domain leak risks, and migration guidance, see [Boundary Matrix and Ownership Rules](#4.1).

Sources: [docs/BOUNDARY_MATRIX.md:11-41](), [CLAUDE.md:16-18]()

### Related Crates and Integration Points
`limbic-critic` is part of a broader workspace context that includes several sibling crates and integration targets:

*   **`neuromod`**: The conceptual consumer of neuromodulator concentrations, defining `struct NeuroModulators` and `rm_stdp` plasticity rules [docs/BOUNDARY_MATRIX.md:25-25](), [CLAUDE.md:52-54]().
*   **`plasticity-lab`**: Hosts the app-layer bridge adapter that converts local `ModulatorVector` instances into `neuromod::NeuroModulators` [docs/BOUNDARY_MATRIX.md:26-26]().
*   **`brainstem-daemon`**: The supervisor layer orchestrating training and providing concrete `Environment` implementations [docs/BOUNDARY_MATRIX.md:47-47]().
*   **`silicon-bridge`** and **`Spikenaut-Hardware`**: Manage FPGA integration, sensor input, and real-time control loops [docs/BOUNDARY_MATRIX.md:48-49]().

For detailed data flow and integration pathways, see [Related Crates and Integration Points](#4.2).

Sources: [docs/BOUNDARY_MATRIX.md:25-26](), [docs/BOUNDARY_MATRIX.md:47-49]()

### Contributing and Agent Guidelines
Governance within `limbic-critic` is strictly enforced via automated CI checks and repository guidelines:
- **Neuromorphic Relevance Gate**: Proposed features must pass the five-question relevance test in `CONTRIBUTING.md` to prevent scope drift [CLAUDE.md:11-15]().
- **Invariants**: Core asymmetries between `SimpleCritic` and `TDCritic` must not be "harmonized" [CLAUDE.md:60-61]().
- **REUSE Compliance**: Source files require standard SPDX headers (`// SPDX-License-Identifier: MIT OR Apache-2.0`) and path annotations in `REUSE.toml` [CLAUDE.md:88-89]().
- **MSRV Lockstep**: `Cargo.toml`, `rust-toolchain.toml`, and workflow configurations are strictly pinned and validated in lockstep [CLAUDE.md:79-81]().

For instructions on pull request expectations, templates, and agent workflows, see [Contributing and Agent Guidelines](#4.3).

Sources: [CLAUDE.md:11-15](), [CLAUDE.md:60-61](), [CLAUDE.md:79-89]()

### Code Entity Integration Map
The following diagram bridges abstract natural language domains to concrete code symbols and data structures across ecosystem boundaries.

**Natural Language to Code Entity Space Bridge**
```mermaid
graph LR
    subgraph "NaturalLanguageSpace"
        EnvConcept["External Environment"]
        CriticConcept["Reward Shaper"]
        ModulatorConcept["Neuromodulator Levels"]
    end

    subgraph "CodeEntitySpace"
        TraitEnv["trait Environment\n(src/environment.rs)"]
        StructCritic["struct TDCritic / struct SimpleCritic\n(src/critic.rs)"]
        StructMod["struct ModulatorVector\n(src/modulators.rs)"]
        StructNeuro["struct NeuroModulators\n(neuromod crate)"]
    end

    EnvConcept --> TraitEnv
    CriticConcept --> StructCritic
    ModulatorConcept --> StructMod
    TraitEnv -- "fed into" --> StructCritic
    StructCritic -- "produces" --> StructMod
    StructMod -- "bridged at app layer" --> StructNeuro
```
*Sources: [CLAUDE.md:46-54](), [docs/BOUNDARY_MATRIX.md:11-17]()*

---

## 4.1 Boundary Matrix and Ownership Rules
*This is a parent page reference.*

For detailed coverage of the crate's ownership boundaries, allowed versus forbidden dependencies (`docs/BOUNDARY_MATRIX.md`), domain leak risks, and migration guidance, consult the child page [Boundary Matrix and Ownership Rules](#4.1).

Sources: [docs/BOUNDARY_MATRIX.md:1-74]()

## 4.2 Related Crates and Integration Points
*This is a parent page reference.*

For detailed information on sibling crates (`neuromod`, `plasticity-lab`, `brainstem-daemon`, `silicon-bridge`, `Spikenaut-Hardware`) and how `ModulatorVector` is bridged to app-layer plasticity rules, consult the child page [Related Crates and Integration Points](#4.2).

Sources: [docs/BOUNDARY_MATRIX.md:43-50](), [CLAUDE.md:52-54]()

## 4.3 Contributing and Agent Guidelines
*This is a parent page reference.*

For guidelines on the neuromorphic relevance gate (`CONTRIBUTING.md`), strict MSRV lockstep requirements, REUSE/SPDX compliance, and pull request expectations, consult the child page [Contributing and Agent Guidelines](#4.3).

Sources: [CLAUDE.md:11-15](), [CLAUDE.md:79-89]()
