# Public API

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```rust
pub mod critic;
pub mod environment;
pub mod modulators;
pub mod error;

pub use critic::{InvalidAlpha, SimpleCritic, TDCritic};
pub use error::{CriticError, CriticField, NonFiniteKind};
pub use environment::Environment;
pub use modulators::ModulatorVector;
```

Crate-level docs include the README via `#![doc = include_str!("../README.md")]`.

No free functions beyond inherent methods on the critics. No features.

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
