<!-- DeepWiki source=Limen-Neural/limbic-critic branch=main locale=en commit=bf948a71 generated_at=2026-09-19T01:10:52.150840 -->

# Licensing and REUSE Compliance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0)
- [LICENSE-MIT](LICENSE-MIT)
- [REUSE.toml](REUSE.toml)

</details>



The `limbic-critic` crate is distributed under a dual-license model (**MIT OR Apache-2.0**) and adopts the **REUSE** standard to manage licensing and copyright metadata across the repository. This guarantees complete clarity for users, downstream integrators, and automated compliance tooling regarding terms of use, patent grants, and contribution conditions [REUSE.toml:1-41]().

This is a PARENT page. For detailed breakdowns of the legal terms or the annotation configuration, refer to the following child pages:
- [MIT and Apache-2.0 Dual License](#6.1) — Terms of `LICENSE-MIT` and `LICENSE-APACHE-2.0`, and what the dual-license model means for users and contributors.
- [REUSE.toml and SPDX Annotations](#6.2) — `REUSE.toml` structure, package metadata, the four annotation domains, and how compliance is validated.

---

## Dual-License Structure

The crate is offered under a dual-license model to maximize compatibility across both open-source and proprietary ecosystems. Users may choose to operate under either the MIT License or the Apache License, Version 2.0 [LICENSE-MIT:1-21](), [LICENSE-APACHE-2.0:1-201]().

| Feature | MIT License | Apache License 2.0 |
| :--- | :--- | :--- |
| **Permissiveness** | Highly permissive; minimal restrictions. | Permissive, but with structured requirements. |
| **Patent Grant** | Implicit. | Explicit (Section 3). |
| **Notice Requirement** | Must include original copyright notice. | Must include license, notices, and change markers. |
| **Contribution** | Not explicitly defined. | Explicitly covers "Submitted" work (Section 1). |

Sources: [LICENSE-MIT:1-21](), [LICENSE-APACHE-2.0:1-201](), [REUSE.toml:2-14]()

For full terms and contribution policies, see [MIT and Apache-2.0 Dual License](#6.1).

---

## REUSE and SPDX Compliance Tooling

The repository uses the **REUSE** specification to ensure every file contains machine-readable copyright and license information. The configuration is centralized in `REUSE.toml`, which defines package-level metadata and annotations across four distinct file domains (source/examples, documentation/configuration, workflows, and binary assets) [REUSE.toml:1-41]().

For full details on the TOML schema and validation rules, see [REUSE.toml and SPDX Annotations](#6.2).

Sources: [REUSE.toml:1-41]()

---

## Code and Legal Entity Mapping

The following diagram bridges the "Natural Language Space" of the licenses to the "Code Entity Space" of the repository, showing how legal concepts apply to specific files and actors.

**License Entity Association**
```mermaid
graph TD
    subgraph "Legal_Space"
        MIT["MIT License"]
        APACHE["Apache 2.0 License"]
        CONTRIBUTOR_ENTITY["Limen-Neural Contributors"]
    end

    subgraph "Code_Entity_Space_Files"
        CRATE["limbic-critic Crate"]
        MIT_FILE["LICENSE-MIT"]
        APACHE_FILE["LICENSE-APACHE-2.0"]
        REUSE_CONFIG["REUSE.toml"]
    end

    subgraph "Implementation_Entities"
        CRITIC_MOD["src/critic.rs"]
        ENV_MOD["src/environment.rs"]
        MOD_MOD["src/modulators.rs"]
    end

    MIT_FILE -- "Contains" --> MIT
    APACHE_FILE -- "Contains" --> APACHE
    REUSE_CONFIG -- "Aggregates" --> MIT
    REUSE_CONFIG -- "Aggregates" --> APACHE
    CONTRIBUTOR_ENTITY -- "Holds Copyright 2026" --> CRATE
    
    CRATE -- "Governs" --> CRITIC_MOD
    CRATE -- "Governs" --> ENV_MOD
    CRATE -- "Governs" --> MOD_MOD
```
Sources: [LICENSE-MIT:3](), [LICENSE-APACHE-2.0:1-5](), [REUSE.toml:10-41]()

---

## Contribution and Redistribution Workflow

This diagram illustrates the data flow for code contributions and subsequent redistribution under the Apache 2.0 and MIT terms, highlighting the lifecycle from submission to downstream usage.

**Contribution and Redistribution Flow**
```mermaid
flowchart TD
    subgraph "Contributor_Action"
        DEV["Developer"]
        SUBMISSION["Contribution Submission"]
    end

    subgraph "Repository_Limen_Neural"
        REPO["limbic-critic Source"]
        REUSE_LINT["REUSE Lint Check"]
    end

    subgraph "Downstream_User"
        USER["You / Legal Entity"]
        DERIVATIVE["Derivative Work"]
    end

    DEV -- "Submits to Licensor" --> SUBMISSION
    SUBMISSION -- "Incorporated via Section 1" --> REPO
    REPO -- "Validated by" --> REUSE_LINT
    REPO -- "Grant of Copyright and Patent" --> USER
    USER -- "Creates" --> DERIVATIVE
    
    DERIVATIVE -- "Section 4b Change Notices" --> MOD_FILES["Modified Files"]
    DERIVATIVE -- "Section 4c Retain Notices" --> REPO
```
Sources: [LICENSE-APACHE-2.0:48-64](), [LICENSE-APACHE-2.0:89-121](), [REUSE.toml:1-41]()
