# Glossary

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

| Term | Definition |
|------|------------|
| **Environment** | Trait for external objective (+ optional vol/surprise/stress) |
| **SimpleCritic** | Stateless non-negative dopamine mapping |
| **TDCritic** | Stateful TD + EMA critic; signed dopamine |
| **ModulatorVector** | Local 4-float neuromod output |
| **TD error** | `objective_t − objective_{t−1}` |
| **EMA** | Exponential moving average of TD errors (`alpha`) |
| **Norepinephrine** | Stress channel (was named cortisol in older docs) |
| **Serotonin** | Volatility / risk channel |
| **Acetylcholine** | Surprise / focus channel |
| **Zero-dep** | Empty Cargo dependencies |

## See Also

- [Home](Home)
- [Critics](Critics)
- [Environment Trait](Environment-Trait)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
