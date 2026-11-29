# Research charter

## Purpose

Computational Substrate Cryptography (CSC) is a proposed research area studying whether physical processes within and among computational systems can supply measurable unpredictability or shared secret information. SubstrateCrypt will establish the models and evidence needed to evaluate that question before proposing any cryptographic construction.

The term **endogenous** describes the origin of a measured process within or through a computational platform. It does not imply independence from the environment, resistance to observation, or cryptographic entropy.

## Research model

For one device, let X be a declared raw measurement sequence and E the adversary's modeled side information. The quantity of interest is conditional unpredictability, commonly expressed for classical side information as H∞(X|E) = -log₂ Pguess(X|E). Any estimate depends on the sample definition, source model, estimator assumptions, conditioning information, and uncertainty.

For two systems, let XA and XB be their observations, Z the adversary's observations, and Π the public protocol transcript. A key-agreement claim would need to establish correctness, secrecy after accounting for Π, and the effects of an active adversary. A physical relationship between XA and XB is a hypothesis to measure; it is not a key by itself.

## Research questions

1. Which ordinary hardware and operating-system processes produce variation that remains unpredictable under realistic, declared observations?
2. How does controlled excitation change the distribution, dependence, and predictability of those measurements?
3. Which subsystem couplings are reproducible, and which apparent couplings arise from shared clocks, schedulers, sensors, software, or other common causes?
4. Can an adversary's observations or chosen workload remove the estimated conditional entropy?
5. Can a device-associated measurement be reproduced by its owner while remaining difficult for a modeled observer to reproduce?
6. Can distinct systems derive correlated values with a useful secrecy advantage over an observer after public reconciliation and privacy amplification?
7. What prior trust, authentication, synchronization, and environmental assumptions would such a protocol require?

## Initial hypotheses

These are untested hypotheses, not findings.

- **H1 — local unpredictability:** At least one predeclared endogenous measurement retains a nontrivial conditional min-entropy lower bound under a specified observer model.
- **H2 — controlled coupling:** A bounded, predeclared excitation of subsystem A changes measurements of subsystem B reproducibly after controls for common causes and observer effects.
- **H3 — substrate binding:** A declared physical measurement can be reproduced across authorized captures of one system and distinguished from captures by other systems under stated environmental and adversarial conditions.
- **H4 — two-system correlation:** Two systems can derive sufficiently correlated observations while a modeled observer receives less useful information, allowing a later key-agreement study with explicit authentication assumptions.

Each hypothesis may be supported, refuted, or left inconclusive. A negative result narrows the research space.

## Principles

- Define the attacker before selecting measurements or estimators.
- Treat every measured feature as potentially observable by an attacker until its exposure is justified.
- Separate physical variability, unpredictability, entropy estimation, key agreement, authentication, and application security.
- Use controlled excitation to probe causal structure while recording resource limits and observer effects.
- Freeze confirmatory protocols before collecting confirmatory data.
- Preserve raw measurements, analysis provenance, failed runs, and negative findings.
- Prefer independent replication over larger claims from one host.
- Do not infer security from a failed predictor, a randomness test suite, a cryptographic hash, secrecy of implementation, or an unreviewed model.

## Scope boundary

SubstrateCrypt is not a replacement for established cryptographic libraries or protocols. Research code may be added to ingest, characterize, and analyze measurements. Any future demonstration of a key derivation step must be clearly labeled as non-production research. Production cryptography is outside this project's scope.

## Claim vocabulary

Use the labels defined in [Reproducibility and evidence](REPRODUCIBILITY_AND_EVIDENCE.md): hypothesis, exploratory, preregistered, independently replicated, refuted, inconclusive, and unknown. A status describes evidence maturity; it does not certify cryptographic security.
