# Phased roadmap

The roadmap advances from measurement validity toward increasingly demanding security questions. Each phase has a review gate. A failed or inconclusive gate is a valid research outcome and may stop or redirect later work.

## Phase 0 — foundations and protocol discipline

**Status: documentation setup.**

- Define terminology, threat-model fields, evidence labels, data provenance, and experimental review.
- Curate literature on entropy sources, timing jitter, information-theoretic key agreement, authentication, and physical-layer key generation.
- Keep hypotheses explicitly untested.
- Establish templates before recording research evidence.

**Gate:** reviewers can trace every proposed claim to a source model, adversary model, measurement plan, and falsifiable outcome.

## Phase 1 — single-system source characterization

Begin with one declared measurement source on an authorized host. Refresh inventory, characterize capture overhead, and run a small instrumentation pilot. Then preregister a bounded characterization campaign with baseline and a controlled workload condition.

Estimate source behavior and conditional min-entropy under recorded side information. Include dependence, restart behavior, controls, uncertainty, and holdouts across sessions. The worker-03 plan is in [WORKER-03-INITIAL-EXPERIMENT.md](WORKER-03-INITIAL-EXPERIMENT.md).

**Gate:** reproducible raw capture, validated analysis pipeline, and defensible source estimate under the declared scope. This gate supports further research only.

## Phase 2 — adversarial prediction and side information

Test how source estimates change when the adversary receives additional host-visible channels, workload metadata, previous samples, or model training data. Evaluate simple baselines and predeclared prediction families on held-out sessions. Include chosen-excitation cases.

**Gate:** publish a complete attack surface and uncertainty analysis. A predictor's failure cannot open this gate by itself.

## Phase 3 — controlled excitation and subsystem coupling

Test selected cross-subsystem relationships with bounded interventions, recovery periods, calibration, randomized conditions, and observer-effect controls. Build dependency graphs for clocks and capture paths. Replicate across sessions before making a coupling claim.

**Gate:** independently repeated coupling with competing common-cause explanations addressed.

## Phase 4 — substrate-bound values

Study repeatability across enrollment and later capture, environmental and boot changes, false-accept and false-reject behavior, information leakage, and cloning or replay risks. Distinguish stable device fingerprints from secret entropy.

**Gate:** an explicit and independently reviewed adversary model with measurable reliability and leakage bounds. This does not create a production credential.

## Phase 5 — correlated physical key-agreement feasibility

Only after Phases 1–4 produce an evidence-backed source model, evaluate whether two endpoints obtain correlated observations with a secrecy advantage over a modeled observer. Quantify reconciliation leakage and privacy amplification. Analyze active channel manipulation and authentication as separate requirements.

**Gate:** independent cryptographic review of the source model, protocol, leakage accounting, and authentication assumptions before any non-toy prototype is considered.

## Future decision

Any decision to develop a cryptographic implementation or use it outside research requires a separate project decision, formal security model, independent cryptographic analysis, implementation review, and authorization. No roadmap phase promises production cryptography or replaces established standards.
