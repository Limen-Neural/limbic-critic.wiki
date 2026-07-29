# Critics

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

`src/critic.rs`

## `SimpleCritic` (stateless)

```rust
SimpleCritic::assess(env: &impl Environment) -> ModulatorVector
```

| Field | Source | Range |
|-------|--------|-------|
| `dopamine` | positive `objective`, else 0 | **[0, 1]** |
| `serotonin` | `volatility()` | [0, 1] |
| `acetylcholine` | `surprise()` | [0, 1] |
| `norepinephrine` | `stress()` | [0, 1] |

No history. Negative objectives → dopamine 0 (no signed reward).

## `TDCritic` (stateful)

```rust
TDCritic::new(alpha: f32)  // EMA learning rate in (0, 1]
td.assess(env: &impl Environment) -> ModulatorVector  // &mut self
```

### State

| Field | Meaning |
|-------|---------|
| `prev_objective` | Last objective (starts 0) |
| `ema_reward` | EMA of TD errors (starts 0) |
| `alpha` | EMA rate |

### Algorithm

1. `td_error = objective - prev_objective`
2. Update `prev_objective`
3. `acetylcholine = abs(td_error).tanh()` → [0, 1]
4. `ema_reward ← (1-α)·ema + α·td_error`
5. `dopamine = ema_reward.tanh()` → **[-1, 1]**
6. serotonin / norepinephrine from volatility / stress

**Does not** use `Environment::surprise` for ACh — surprise is purely TD-derived.

First call treats previous objective as `0.0`.

## Choosing

| Need | Use |
|------|-----|
| Absolute non-negative reward | SimpleCritic |
| Improvement / worsening over time | TDCritic |
| Explicit env surprise signal | SimpleCritic + override `surprise` |
| Signed prediction-error style DA | TDCritic |

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main)*
