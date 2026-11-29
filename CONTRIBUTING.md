# Contributing

SubstrateCrypt welcomes documentation, literature review, protocol design, measurement tooling, and analysis contributions. Scientific clarity and claim boundaries apply to every contribution.

## Before proposing a study or code

- Read the [research charter](docs/RESEARCH_CHARTER.md), [threat model](docs/THREAT_MODEL.md), and [experimental methodology](docs/EXPERIMENTAL_METHODOLOGY.md).
- State the hypothesis, adversary observations, source definition, controls, outcome measures, and uncertainty plan.
- Identify prior work and cite primary literature, standards, code, and data sources with versions or dates.
- Keep pilots, exploratory analyses, and preregistered evidence distinct.
- Use the experiment and evidence templates. Do not add fabricated data or results.

## Research conduct

- Obtain explicit owner permission before running workloads or privileged instrumentation on a host.
- Bound load and define abort conditions before acquisition.
- Preserve raw data provenance, checksums, missingness, and failed or partial runs.
- Pseudonymize infrastructure. Keep credentials, private keys, unrelated user data, and sensitive raw captures out of Git.
- Do not state that failed predictors or statistical test suites establish entropy or security.
- Describe assumptions and limitations in the same document as each result.
- Treat any key-generation demonstration as non-production research.

## Pull requests

A pull request should explain the research or documentation change, evidence affected, protocol compatibility, and review needs. Changes to a frozen protocol require a new version and clear migration note; retain the prior version. Claims about entropy, secrecy, agreement, or authentication require review of the source model and evidence, not only code review.

## Licensing and provenance

The repository retains Apache-2.0. Contributors must identify the provenance and license of imported material, keep required notices, and avoid copying sibling-project data or code without an explicit compatible basis.
