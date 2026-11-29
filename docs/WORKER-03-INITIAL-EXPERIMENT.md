# Initial worker-03 experiment plan

**Study ID:** WP03-CSC-001  
**State:** planned; no SubstrateCrypt data collected  
**Purpose:** source characterization and instrument validation, not key generation

## Research question

Does one predeclared endogenous timing-related measurement on worker-03 retain measurable unpredictability under a recorded set of host-side observations and a bounded controlled workload?

This question is intentionally narrow. Results will not establish a general-purpose random source, secure key, or physical key-agreement protocol.

## Preflight

1. Obtain current owner approval, confirm the host is available, and check for concurrent research workloads.
2. Repeat the hardware, firmware, OS, kernel, virtualization, clocksource, power, thermal, and measurement-interface inventory. Sibling-project inventories are historical snapshots, not current authority.
3. Record the complete dependency path for the selected timing source. Interfaces that share an oscillator, kernel timekeeping, driver, or capture path must be treated as related.
4. Set workload, duration, temperature, resource, and abort limits with the host owner. Use read-only inspection and avoid global clock, firmware, BIOS, voltage, or power-policy changes.
5. Select exactly one primary raw source and one sampling definition before confirmatory collection. Record all candidate choices and why the selected source is measurable.

## Proposed design

### Instrumentation pilot

Use a short no-load pilot to validate sample capture, timestamp units, sequence ordering, loss reporting, checksums, and measurement overhead. The pilot is operational evidence only. Do not use it to estimate entropy or tune a confirmatory model.

### Confirmatory characterization

After preregistration:

- Compare a baseline condition with one owner-approved bounded excitation, such as a controlled CPU workload. Freeze the exact condition and resource ceiling after preflight.
- Randomize or counterbalance paired trial order with a recorded seed. Repeat independent blocks and sessions; hold out later sessions from model development.
- Record raw source values and capture timestamps alongside scheduler, CPU migration, temperature, frequency, power-state, clocksource, ambient-load, and instrumentation context that the threat model allows.
- Include instrumentation-off and instrumentation-on observations if the measurement path can affect timing. Record all missing events and losses.
- Use a synthetic null and synthetic weak-signal positive control to validate the analysis only. Keep them out of physical-source evidence.
- Evaluate predeclared simple predictors and model families on held-out blocks against all available modeled side information. Report their limits without interpreting prediction failure as security.

## Analysis plan

Use the selected applicable NIST SP 800-90B assessment path only after defining the raw source and checking estimator assumptions. Report the estimator and version, non-IID/IID justification, sample count, restart behavior, health observations, dependence, confidence method, and a conservative estimate. Report how adding declared side information changes the estimate. Leave the estimate unavailable if assumptions fail.

The study is descriptive. It does not set a cryptographic security threshold. A later design must derive any threshold from a specific source model, key length, protocol, and attacker capability.

## Abort and reporting

Abort if ownership or permission is unclear, resource or temperature limits are reached, the host is unstable, measurements disrupt concurrent work, or the acquisition path is not understood. Preserve the partial-run manifest and reason. Report protocol deviations, failures, null results, and inconclusive estimates.

Store any private raw capture outside the public repository. A report may enter evidence/ only after the protocol, run manifests, artifact hashes, analysis revision, and claim status are complete. No experiment has been run as part of this repository setup.
