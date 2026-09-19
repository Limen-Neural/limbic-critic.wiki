<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Usage Guide

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [examples/generic_environment.rs](examples/generic_environment.rs)

</details>



Practical guide for integrating `limbic-critic` into your codebase: implementing the `Environment` trait, choosing between `SimpleCritic` and `TDCritic`, handling errors safely with `try_assess`, and running the bundled example. This is a parent page; detailed code walkthroughs and migration paths are delegated to the child pages.

### Integration Workflow

The following diagram illustrates how the `limbic-critic` entities bridge the gap between your simulation or application environment and the SNN learning logic.

**Limbic-Critic Integration Flow**
```mermaid
graph TD
    subgraph "Natural Language Space"
        UserEnv["User Environment"]
        RL_Logic["RL Learning Logic"]
    end

    subgraph "Code Entity Space"
        EnvTrait["Environment"]
        Simple["SimpleCritic"]
        TD["TDCritic"]
        MV["ModulatorVector"]
    end

    UserEnv -- "implements" --> EnvTrait
    EnvTrait -- "passed to" --> Simple
    EnvTrait -- "passed to" --> TD
    Simple -- "returns" --> MV
    TD -- "returns" --> MV
    MV -- "consumed by" --> RL_Logic
```
Sources: [README.md:7-18](), [examples/generic_environment.rs:9-28](), [examples/generic_environment.rs:37-51]()

---

### 1. Implementing the Environment Trait

To use the library, you must implement the `Environment` trait for your state container. This trait acts as the abstraction layer, ensuring that the critics remain domain-agnostic [README.md:28-29]().

*   **Objective**: A scalar value representing the current success or score of the state (e.g., PnL, accuracy, game score) [examples/generic_environment.rs:11-16](). It serves as the primary metric for reward or TD target calculation [README.md:20-24]().
*   **Volatility**: Represents the rate of change or risk in the environment, mapping to **serotonin** [README.md:36-38]().
*   **Surprise**: Represents environmental novelty or unexpected transitions, mapping to **acetylcholine** [README.md:36-38]().
*   **Stress**: Represents system instability or pressure (such as hardware metrics or telemetry), mapping to **norepinephrine** [README.md:36-38]().

For a step-by-step guide on normalization ranges, default implementations, and trait object usage, see **[Implementing the Environment Trait](#3.1)**.

Sources: [README.md:27-39](), [examples/generic_environment.rs:11-28]()

---

### 2. Choosing a Critic Implementation

The library provides two primary ways to assess an environment. Both return a `ModulatorVector` struct, which contains bounded `f32` fields for dopamine, serotonin, acetylcholine, and norepinephrine [README.md:36-38]().

| Feature | `SimpleCritic` | `TDCritic` |
| :--- | :--- | :--- |
| **State** | Stateless | Stateful (tracks `prev_objective` and `ema_reward`) [README.md:20-22]() |
| **Dopamine Logic** | Direct clamped mapping of `objective()` [README.md:30-31]() | TD error from successive objective deltas [README.md:20-24]() |
| **Primary Use Case** | Reflex-based rewards / direct state evaluation | Tasks requiring incremental "improvement" signals |
| **Complexity** | Low | Medium (requires initialization with `alpha`) [README.md:44-44]() |

#### SimpleCritic
`SimpleCritic` translates environmental observations directly into neuromodulators without considering historical states. It is ideal for environments where the current absolute state is its own reward signal [README.md:30-31]().

#### TDCritic
`TDCritic` tracks an exponential moving average (EMA) of objective deltas (`objective − prev_objective`) [README.md:20-22](). It maps the resulting prediction error into signed dopamine via a `tanh` activation, and `|delta|.tanh()` into acetylcholine [README.md:20-24](). Note that this is a reward-shaping primitive, not an actor-critic learning loop [README.md:7-9]().

Sources: [README.md:7-38](), [examples/generic_environment.rs:31-53]()

---

### 3. Running the Bundled Example

The bundled example, `generic_environment.rs`, demonstrates how to use both critics with a generic state container. It shows how a sequence of objective values (e.g., `[0.0, 0.4, 0.3, 0.9]`) produces varying dopamine responses in a `TDCritic` due to shifting expectations [examples/generic_environment.rs:43-53]().

**Code to Natural Language Mapping**
```mermaid
graph LR
    subgraph "Domain Data (GenericEnv)"
        ObjVal["objective"]
        StrVal["stress"]
        VolVal["volatility"]
    end

    subgraph "Environment Trait Implementation"
        ObjFn["objective"]
        VolFn["volatility"]
        StrFn["stress"]
    end

    ObjVal -- "returns" --> ObjFn
    StrVal -- "returns" --> StrFn
    VolVal -- "returns" --> VolFn
```
Sources: [examples/generic_environment.rs:11-28]()

To run the example and observe the printed neuromodulator concentrations:
```bash
cargo run --example generic_environment
```

For a deep dive into the `GenericEnv` implementation, error handling (`try_assess`), and interpreting the output values, see **[GenericEnv Example Walkthrough](#3.2)**.

Sources: [README.md:57-61](), [examples/generic_environment.rs:30-54]()

---

### Child Pages
*   **[Implementing the Environment Trait](#3.1)**: Detailed requirements for `objective`, `volatility`, `surprise`, and `stress`, including trait object usage and normalization recommendations.
*   **[GenericEnv Example Walkthrough](#3.2)**: A line-by-line analysis of the provided `generic_environment.rs` example, demonstrating sequential objective processing and the differences between `SimpleCritic` and `TDCritic`.
*   **[Version History and Migration](#3.3)**: Digest of CHANGELOG.md including `try_assess` error handling, `ModulatorVector` updates, and migration guidance.

Sources: [README.md:76-96]()
