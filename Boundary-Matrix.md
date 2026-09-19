# Boundary Matrix

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Source of truth in-repo: [`docs/BOUNDARY_MATRIX.md`](https://github.com/Limen-Neural/limbic-critic/blob/main/docs/BOUNDARY_MATRIX.md) (LIM-9 / GH#9).

## Layer table

| Layer | Responsibility | Examples |
|-------|----------------|----------|
| **Core library** | Reward shaping, traits, modulator mapping | limbic-critic, neuromod |
| **Supervisor / app** | Environment impls, training orchestration | brainstem-daemon, apps |
| **Deployment / hardware** | FPGA, sensors, real-time I/O | silicon-bridge, Spikenaut-Hardware |

## Domain leaks (historical)

- Originally mining-oriented; `Environment` is now fully generic.
- Examples must stay abstract (simulation scores, not hashrates).

## Migration

| Risk | Mitigation |
|------|------------|
| Map to neuromod types | Bridge adapter in app / plasticity-lab |
| Example domain drift | Keep examples abstract |
| Feature creep | Review + lint |

## Open sequencing questions (from matrix)

1. Built-in example environments behind features vs all envs external?
2. Does silicon-bridge need a dedicated adapter or implement `Environment` directly?

## Related issues

- neuromod #11, brainstem-daemon #4, silicon-bridge #3, Spikenaut-Hardware #3

---

*Last updated: September 18, 2026*
*Updated by: Devin (Cognition)*
*Package tip reference: `bf948a7` (main)*
