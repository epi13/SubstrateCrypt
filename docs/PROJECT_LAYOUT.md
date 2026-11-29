# Project layout

SubstrateCrypt is organized around studies and evidence. Instrumentation and analysis code will be added only when a preregistered research need defines what the code measures.

| Path | Purpose |
| --- | --- |
| README.md | Project introduction, boundaries, and navigation |
| docs/ | Research charter, threat model, methods, roadmap, literature, and study plans |
| experiments/ | Experiment index and protocol templates; each study receives its own protocol and version |
| experiments/templates/ | Blank preregistration and capture metadata templates |
| analysis/ | Future analysis tools, versions, and reproducible instructions; no cryptographic library API |
| evidence/ | Evidence policy, manifests, and reviewed research artifacts |
| evidence/<study-id>/ | Future study-specific reports and manifests; private or large raw data may remain in controlled external storage |
| AGENTS.md | Instructions for coding agents and research assistants |
| CONTRIBUTING.md | Contribution and review standards |
| .gitignore | Local-only captures, secrets, and generated artifacts |

No cryptographic package or measurement runner is present at setup. The project may later include read-only capture adapters and analysis utilities under a study-defined protocol. A future implementation must not make security claims from its existence or from passing tests alone.

## Relationship to sibling repositories

dSense, SenseTrace, and ClockPressure are method references. Their data formats, host inventories, results, and software remain owned by their respective projects. This repository cites their practices but does not copy their code or promote their findings into SubstrateCrypt evidence.
