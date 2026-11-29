# Experimental methodology

## Before collection

Create and review a preregistration from experiments/templates/preregistration.yaml. Freeze:

- the research question and primary hypothesis;
- the source process, raw sample definition, units, capture path, and any conditioning;
- the adversary's observations and intervention capabilities;
- primary outcomes, estimators, uncertainty method, sample plan, exclusions, and decision criteria;
- controls, randomization, workload limits, abort conditions, and data handling;
- software and protocol versions, environment, and artifact hashes.

A pilot may establish that an instrument works and estimate operational variance. Keep pilot data separate from confirmatory data. If the design changes after seeing outcomes, version the protocol and treat the changed analysis as exploratory or as a newly preregistered study.

## Measurement design

Use controlled, bounded conditions. Record both the intended excitation and the measured system state. Randomize or counterbalance condition order where feasible. Include baseline, excitation, and recovery observations when scientifically appropriate. Avoid system-wide clock, firmware, voltage, or power-policy changes in routine studies. Obtain host-owner permission and set resource and thermal ceilings before any workload.

Define the unit of replication. Samples from one uninterrupted run are often dependent; report run, session, boot, device, or other grouping and use uncertainty estimates consistent with that unit. Hold out entire runs or sessions for final evaluation. Hold out boots or devices when the claim depends on transfer across them.

## Controls that can falsify the analysis

Use controls suited to each hypothesis:

- label permutation or shuffled alignment to expose pipeline bias;
- synthetic null data with no target relationship;
- injected weak signal in synthetic data to verify analysis sensitivity;
- metadata-only and simple-baseline predictors to expose leakage;
- instrumentation-off versus instrumentation-on comparisons to estimate observer effects;
- negative control channels and recovery periods where meaningful;
- independent acquisition blocks to detect repeated-run artifacts.

Synthetic controls validate the analysis pipeline only. They are not physical entropy evidence. A positive control must not be presented as a natural system effect.

## Entropy-source assessment

First define the raw source and its sampling process. Record startup state, environment, timing, dependence, health failures, and source conditioning. Select applicable methods from NIST SP 800-90B and justify IID or non-IID assumptions. Report the estimator, version, input data, conservative min-entropy estimate, confidence method, sample size, restart behavior, and health tests. Consult the current publication and its published potential-errata notice.

NIST SP 800-90B concerns entropy sources used in random bit generation. Using its methods does not by itself validate a new source, establish an adversary model, prove secrecy after public discussion, or establish key agreement. Deterministic conditioning and hashing cannot create entropy absent from the modeled source. Statistical test suites and failed predictors are not substitutes for source assessment.

For conditional entropy, explicitly describe how side information E was measured, bounded, or modeled. Report what is unknown. Never report an unconditional estimate as adversarial conditional min-entropy.

## Coupling and controlled excitation

Represent each hypothesized coupling as a directed relationship between an excitation and a measured response. Enumerate common causes such as shared clocks, schedulers, power rails, thermal state, interrupts, drivers, or instrumentation. Use controls and interventions that distinguish the proposed coupling from these alternatives. Document measurement resolution, calibration, missing observations, alignment, event loss, and the full readout dependency graph.

Two differently named interfaces do not constitute independent references when they share a physical source, driver, clock discipline, kernel path, or capture process.

## Two-system agreement studies

Before collecting candidate key material, define both endpoints, their local measurements, the observer's observations, public messages, synchronization, reconciliation leakage, privacy amplification, failure handling, and authentication assumptions. Report key agreement rate and disagreement separately from secrecy. Count all public helper data and abort behavior in the transcript. Analyze active manipulation separately from passive observation.

This phase is a research feasibility study. It does not authorize encryption, key export, or protection of real data.

## Analysis and reporting

Run the frozen analysis once on the confirmatory data. Report preregistered and exploratory results separately. Preserve all exclusions with reasons, unexpected failures, missingness, data loss, confidence intervals, and negative or inconclusive outcomes. Where multiple channels, models, or conditions are explored, identify multiplicity and avoid selecting only favorable outcomes.

An independent replication changes the operator, acquisition session, or device as required by the claim. It uses a frozen protocol and reports deviations. Do not rerun a failed study until favorable variation appears; use a documented design revision or report the failure.
