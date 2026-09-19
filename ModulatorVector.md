# ModulatorVector

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/modulators.rs` — local output type (not a neuromod crate type).

```rust
pub struct ModulatorVector {
    pub dopamine: f32,         // reward / prediction error
    pub serotonin: f32,        // risk / volatility
    pub acetylcholine: f32,    // focus / surprise
    pub norepinephrine: f32,   // stress / instability
}
```

`Debug`, `Clone`, `Copy`, `PartialEq`, `Default` (all zeros).

## Field semantics

| Field | Role | Typical range after critics |
|-------|------|-----------------------------|
| dopamine | Reinforce / weaken recent activity | Simple: [0,1] · TD: [-1,1] |
| serotonin | Uncertainty / risk load | [0, 1] |
| acetylcholine | Attention / learning boost on novelty | [0, 1] |
| norepinephrine | System pressure | [0, 1] |

## Integration

Map to neuromod’s `NeuroModulators` (dopamine, cortisol, acetylcholine, tempo, …) in a **bridge** crate (e.g. plasticity-lab) — field names differ (`norepinephrine` vs historical `cortisol` naming in other stacks).

CHANGELOG 0.2.0: critic output field renamed **cortisol → norepinephrine**; volatility wires to serotonin.

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
