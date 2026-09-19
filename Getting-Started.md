# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

```toml
[dependencies]
limbic-critic = "0.3.0"
```

No features; empty `[dependencies]` on the library.

## Minimal usage

```rust
use limbic_critic::{Environment, SimpleCritic, TDCritic, ModulatorVector};

struct StubEnv {
    objective: f32,
    surprise: f32,
}

impl Environment for StubEnv {
    fn objective(&self) -> f32 { self.objective }
    fn surprise(&self) -> f32 { self.surprise }
}

let env = StubEnv { objective: 0.75, surprise: 0.3 };
let simple: ModulatorVector = SimpleCritic::assess(&env);
// dopamine in [0, 1], acetylcholine == surprise (clamped)

let mut td = TDCritic::new(0.1).expect("alpha in (0, 1]");
let first = td.assess(&env); // dopamine in [-1, 1] after tanh(EMA)

// Poisoning-safe path: rejects NaN / +-inf without updating TDCritic state
let checked = SimpleCritic::try_assess(&env).expect("finite observation");
```

## Example binary

```bash
cargo run --example generic_environment
```

Domain-agnostic demo: `SimpleCritic` once, then `TDCritic` over a short objective sequence.

## Develop

```bash
cargo check
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
cargo doc --no-deps --all-features   # RUSTDOCFLAGS=-D warnings in CI

# Coverage (matches CI)
cargo llvm-cov --all-features --lcov --output-path lcov.info
```

## Next

- [Environment Trait](Environment-Trait)
- [Critics](Critics)
- [Boundary Matrix](Boundary-Matrix)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
