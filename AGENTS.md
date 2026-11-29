# Agent and research-assistant guidance

## Project purpose

SubstrateCrypt is a research-first project about endogenous physical entropy, subsystem coupling, adversarial conditional min-entropy, substrate-bound secrets, and possible correlated physical key agreement. It is not a production cryptography library.

## Required conduct

- Treat research hypotheses as untested until SubstrateCrypt evidence supports them.
- Never claim RSA or another deployed primitive is broken based on speculation or this repository.
- Keep measurements, predictions, entropy estimates, key agreement, secrecy, authentication, and application security distinct.
- Never infer security from a failed predictor, passing randomness battery, cryptographic hash, or undocumented physical separation.
- State the adversary's observations, controls, source assumptions, estimator, uncertainty, and claim status.
- Cite primary sources and explain which assumptions apply and which do not.
- Preserve negative, failed, interrupted, and inconclusive results.
- Do not invent host inventories, run data, experimental outcomes, confidence bounds, or literature details.

## Hardware and data boundaries

Do not run an experiment, stress workload, privileged probe, or physical intervention on worker-03 or another host without explicit campaign authorization, current owner approval, an approved protocol, and bounded abort conditions. Historical inventories in dSense, SenseTrace, or ClockPressure are context; refresh them before use.

Do not commit credentials, cryptographic keys, secret material, exact hardware identifiers, unrelated process or network data, or private raw captures. Use pseudonyms and the evidence-manifest convention. Keep private evidence in controlled storage and record its hashes and access conditions.

## Changes to protocols or code

Use a new protocol revision when changing a frozen procedure. Keep exploratory analysis separate from confirmatory analysis. Measurement or cryptographic code must be tied to a stated study and tested only within the approved scope. Do not add a production-facing crypto API or imply deployment readiness.

When instructions or evidence conflict, prefer the explicit user authorization, repository policy, and protocol authority; surface unresolved conflicts instead of silently broadening the experiment.
