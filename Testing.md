# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
```

## Coverage areas (in-module)

| Module | Examples |
|--------|----------|
| SimpleCritic | positive/negative objective, clamping, stress, serotonin/volatility, surprise → ACh |
| TDCritic | improvement raises dopamine, signed range, EMA behavior |
| Environment | defaults, overrides, trait objects |

## Example

`examples/generic_environment.rs` is runnable smoke (not a unit test).

## Coverage tooling

CI uses `cargo llvm-cov nextest` → lcov + Codecov (see [CI and Quality](CI-and-Quality)).

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main)*
