# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Mission

Compute **scalar neuromodulator concentrations** from an abstract environment so downstream plasticity (e.g. reward-modulated STDP) can use them. The crate is domain-agnostic: apps implement `Environment`; critics map observations to `ModulatorVector`.

```text
your Environment  ──assess──►  SimpleCritic | TDCritic  ──►  ModulatorVector
                                      │
                                      ▼
                    bridge (plasticity-lab) → NeuroModulators
                                      │
                                      ▼
                              neuromod::rm_stdp / SNN step
```

## Owns

- Reward shaping / TD-style credit signals
- `Environment` trait
- Local `ModulatorVector` (not a Cargo dep on neuromod)

## Does not own

- Training loops or SNN model definitions
- Domain rewards (mining, trading, games)
- Environment implementations
- Neuromodulator **dynamics / decay** (SNN crates)

## Forbidden

- Cargo dependencies on sibling SNN crates (`neuromod`, `plasticity-lab`, …)
- I/O / networking / hardware crates
- Domain-specific calculators

## Related

- [Boundary Matrix](Boundary-Matrix)
- [Ecosystem](Ecosystem)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
