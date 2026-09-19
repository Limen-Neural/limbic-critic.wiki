# Ecosystem

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Layer | Role | Repo |
|-------|------|------|
| Application | Implements `Environment` | your app / adapters |
| **limbic-critic** | `SimpleCritic` / `TDCritic` → `ModulatorVector` | [limbic-critic](https://github.com/Limen-Neural/limbic-critic) |
| Bridge | `ModulatorVector` → neuromod types | [plasticity-lab](https://github.com/Limen-Neural/plasticity-lab) |
| Plasticity | Consumes modulators (`rm_stdp`, …) | [neuromod](https://github.com/Limen-Neural/neuromod) |
| Hybrid orchestration | ANN → SNN forward | [hybrid-fusion](https://github.com/Limen-Neural/hybrid-fusion) |
| Runtime | Headless SNN daemon | [brainstem-daemon](https://github.com/Limen-Neural/brainstem-daemon) |

**No Cargo dependencies** from limbic-critic to those siblings — integration is application-side.

Published as `limbic-critic 0.3.0` on [crates.io](https://crates.io/crates/limbic-critic) with docs on [docs.rs](https://docs.rs/limbic-critic/0.3.0): `cargo add limbic-critic`.

## Related

- [Architecture](Architecture)
- [Boundary Matrix](Boundary-Matrix)
- [ModulatorVector](ModulatorVector)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
