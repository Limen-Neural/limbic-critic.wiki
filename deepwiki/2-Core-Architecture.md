<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Core Architecture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [src/critic.rs](src/critic.rs)
- [src/error.rs](src/error.rs)

</details>



The `limbic-critic` crate is structured around a unidirectional data flow: an external system implements the [The Environment Trait](#2.1) trait, a [Critic Implementations](#2.2) (`SimpleCritic` or `TDCritic`) evaluates the observations, and the output is encapsulated in a [ModulatorVector Output Structure](#2.3). 

This architecture maintains a strict separation of concerns, keeping the crate domain-agnostic and focused entirely on mapping environment feedback into bounded neuromodulatory control signals for spiking neural networks [docs/ARCHITECTURE.md:15-21]().

### High-Level Data Flow and Code Entities

The following diagram bridges natural language architectural concepts to concrete code symbols defined across the crate's modules (`src/environment.rs`, `src/critic.rs`, `src/modulators.rs`, and `src/error.rs`).

**Core Data Flow and Code Mapping**
```mermaid
graph TD
    subgraph "src/environment.rs"
        Env["trait Environment"]
        Obj["objective()"]
        Vol["volatility()"]
        Sur["surprise()"]
        Str["stress()"]
    end

    subgraph "src/critic.rs"
        SC["struct SimpleCritic"]
        TC["struct TDCritic"]
        SAssess["assess() / try_assess()"]
        TAssess["assess() / try_assess()"]
    end

    subgraph "src/error.rs"
        Err["enum CriticError"]
    end

    subgraph "src/modulators.rs"
        MV["struct ModulatorVector"]
    end

    Env --> Obj
    Env --> Vol
    Env --> Sur
    Env --> Str
    
    Obj --> SAssess
    Vol --> SAssess
    Sur --> SAssess
    Str --> SAssess

    Obj --> TAssess
    Vol --> TAssess
    Str --> TAssess

    SC --> SAssess
    TC --> TAssess

    SAssess --> MV
    TAssess --> MV
    SAssess -.->|"on non-finite"| Err
    TAssess -.->|"on non-finite"| Err
```
Sources: [src/critic.rs:3-70](), [src/error.rs:55-134](), [src/modulators.rs:35-75]()

---

### The Environment Trait

The `Environment` trait defines the observation boundary between the external world and the critic engines [docs/ARCHITECTURE.md:43-48](). It requires a single primary objective method and provides default implementations for secondary volatility, surprise, and stress signals [src/critic.rs:71-73]().

For a comprehensive deep dive into required vs. optional methods, normalization guidelines, default values, and trait-object usage, see [The Environment Trait](#2.1).

Sources: [src/critic.rs:71-73](), [docs/ARCHITECTURE.md:43-48]()

---

### Critic Implementations

The crate provides two primary critic implementations in `src/critic.rs`: [SimpleCritic: Stateless Reward Mapping](#2.2.1) for stateless reward mapping and [TDCritic: Temporal Difference Learning](#2.2.2) for temporal difference learning with exponential moving averages [src/critic.rs:3-16](). Both critics support both compatibility evaluation (`assess`) and checked validation (`try_assess`) which interacts with [Error Handling and Numerical Safety](#2.2.3) [src/critic.rs:58-69]().

The following diagram illustrates how the two critic variants process environment signals and handle checked validation paths.

**Critic Assessment and Execution Paths**
```mermaid
graph TD
    subgraph "Environment Input"
        E["Environment"]
    end

    subgraph "SimpleCritic (src/critic.rs)"
        SC_Assess["SimpleCritic::assess"]
        SC_Try["SimpleCritic::try_assess"]
    end

    subgraph "TDCritic (src/critic.rs)"
        TC_Assess["TDCritic::assess"]
        TC_Try["TDCritic::try_assess"]
    end

    subgraph "Validation (src/error.rs)"
        ReqFin["require_finite()"]
        Err["CriticError::NonFinite"]
    end

    subgraph "Output"
        Vec["ModulatorVector"]
    end

    E --> SC_Assess
    E --> SC_Try
    E --> TC_Assess
    E --> TC_Try

    SC_Assess --> Vec
    TC_Assess --> Vec

    SC_Try --> ReqFin
    TC_Try --> ReqFin

    ReqFin -->|Valid| Vec
    ReqFin -->|Invalid| Err
```
Sources: [src/critic.rs:3-70](), [src/error.rs:173-179]()

For detailed breakdowns of each critic type, their internal states, validation rules, and error handling, see [Critic Implementations](#2.2).

Sources: [src/critic.rs:3-70](), [src/error.rs:1-180]()

---

### ModulatorVector Output Structure

The `ModulatorVector` struct represents the unified output contract of the `limbic-critic` crate [docs/ARCHITECTURE.md:37-41](). It packages four floating-point modulator fields representing dopamine, serotonin, acetylcholine, and norepinephrine, each constrained to defined per-critic clamp ranges [docs/ARCHITECTURE.md:72-84]().

Because `limbic-critic` enforces a zero-dependency boundary and forbids direct Cargo links to downstream neuromorphic crates, the `ModulatorVector` is consumed via application-layer bridges [docs/ARCHITECTURE.md:98-112]().

For a complete specification of field semantics, clamp ranges, derived traits, and integration bridge patterns, see [ModulatorVector Output Structure](#2.3).

Sources: [docs/ARCHITECTURE.md:37-112](), [src/modulators.rs:35-75]()
