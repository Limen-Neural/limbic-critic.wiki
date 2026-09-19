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
TDCritic::new(alpha: f32) -> Result<Self, InvalidAlpha>  // alpha in (0, 1]; NaN/inf rejected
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

## Checked path (`try_assess`)

`SimpleCritic::try_assess` and `TDCritic::try_assess` return `Result<ModulatorVector, CriticError>` and reject NaN / +-inf on every channel they read (`CriticField::Objective/Volatility/Surprise/Stress`, plus `TdError`/`EmaReward` intermediates for TD). A failed `try_assess` does **not** update `prev_objective` or the EMA, so later valid samples are unaffected. The plain `assess` methods keep IEEE `f32` passthrough for compatibility (a non-finite TD objective poisons later steps) — new callers should use `try_assess`.

## Choosing

| Need | Use |
|------|-----|
| Absolute non-negative reward | SimpleCritic |
| Improvement / worsening over time | TDCritic |
| Explicit env surprise signal | SimpleCritic + override `surprise` |
| Signed prediction-error style DA | TDCritic |

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
