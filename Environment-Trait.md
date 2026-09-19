# Environment Trait

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/environment.rs`

```rust
pub trait Environment {
    fn objective(&self) -> f32;           // required
    fn volatility(&self) -> f32 { 0.0 }   // optional → serotonin
    fn surprise(&self) -> f32 { 0.0 }     // optional → SimpleCritic ACh
    fn stress(&self) -> f32 { 0.0 }       // optional → norepinephrine
}
```

## Signals

| Method | Meaning | Critic use |
|--------|---------|------------|
| `objective` | Primary performance metric | reward / TD target |
| `volatility` | Risk / uncertainty | serotonin |
| `surprise` | Novelty / residual | ACh for **SimpleCritic only** |
| `stress` | Instability / pressure | norepinephrine |

## Implementation notes

- Only `objective` is required; others default to `0.0`.
- Prefer domain-normalized scales; critics still clamp / `tanh`.
- Trait objects work (`Box<dyn Environment>`).
- Domain examples in docs (trading PnL, hardware temp, loss variance) are **illustrative** — implementations live in apps/adapters.

## Related

- [Critics](Critics)
- [ModulatorVector](ModulatorVector)

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
