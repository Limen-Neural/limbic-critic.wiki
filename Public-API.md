# Public API

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```rust
pub mod critic;
pub mod environment;
pub mod modulators;

pub use critic::{SimpleCritic, TDCritic};
pub use environment::Environment;
pub use modulators::ModulatorVector;
```

Crate-level docs include the README via `#![doc = include_str!("../README.md")]`.

No free functions beyond inherent methods on the critics. No features.

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `103e85c` (main)*
