# Reproducibility and evidence conventions

## Evidence principle

Raw measurements are the primary evidence. Derived summaries, plots, model outputs, and written interpretations must be reproducible from identified raw artifacts, protocol versions, analysis code, and environment descriptions. A checksum proves file identity after capture; it does not prove the measurement is valid.

## Claim statuses

Use one of these labels in reports and manifests:

- **hypothesis** — a proposed claim without a SubstrateCrypt measurement.
- **exploratory** — observed while developing a method or outside a frozen confirmatory protocol.
- **preregistered** — collected and analyzed under a frozen, identified protocol.
- **independently replicated** — repeated by an independent operator, session, or device appropriate to the claim.
- **refuted** — the declared prediction failed under the stated scope and controls.
- **inconclusive** — the evidence does not resolve the declared question.
- **unknown** — required evidence or analysis is unavailable.

These labels describe study maturity. They are not security certifications.

## Required provenance

For each study, preserve:

- study and run identifiers, protocol revision, preregistration time, repository commit, and protocol hash;
- UTC start and finish times, operator role, host pseudonym, OS, kernel, hardware summary, firmware or microcode details where safe, virtualization state, and relevant configuration;
- exact sample definition, units, clock or sensor source, dependency graph, calibration, resolution, and acquisition boundaries;
- condition, workload parameters and randomization seed, ambient state, observer instrumentation, and resource limits;
- raw artifact path or controlled-access URI, schema version, byte count, SHA-256 digest, and data classification;
- analysis revision, dependency versions, random seeds, exclusion rules, uncertainty method, and output hashes;
- failures, aborts, missing data, protocol deviations, restarts, and recovery state.

Pseudonymize worker identifiers. Do not commit secrets, credentials, private keys, exact machine identifiers, unrelated process data, or raw captures that expose private information. Keep large or sensitive raw data in access-controlled storage and publish a manifest with hashes and a clear access note.

## Suggested study bundle

A study bundle may contain a preregistration, environment inventory, protocol and schema, run manifests, raw data or protected-data references, checksums, analysis scripts, derived results, and a report. Preserve partial or interrupted runs as such; never silently discard them.

The repository provides a [preregistration template](../experiments/templates/preregistration.yaml) and [evidence manifest example](../evidence/manifest.example.json). Empty or placeholder fields must be completed or explicitly marked unavailable before a report is considered reproducible.

## Reporting rules

- State whether a result is exploratory or confirmatory.
- Identify the independent replication unit and account for serial or group dependence.
- Report uncertainty and sample counts with all estimates.
- Separate signal detection, prediction, repeatability, min-entropy estimation, secrecy, correctness, and authentication.
- State which observations were included in E and which were unavailable.
- Publish negative, inconclusive, and failed runs with reasons.
- Mark synthetic data and injected controls as synthetic.
- Do not treat NIST statistical tests, prediction failure, hashes, or successful checksums as security evidence by themselves.

## Evidence stages

A report may progress from an untested hypothesis to an exploratory observation, a preregistered result, and an independent replication. Cryptographic assurance is a separate review process with a formal model and independent analysis; it is not implied by reaching the final evidence stage.
