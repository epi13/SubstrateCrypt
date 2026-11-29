# Threat model

## Purpose

The threat model defines what information and control an adversary has for each experiment. It must be completed before a measurement is interpreted as entropy, a secret, or a shared key. A single experiment may report results under several increasingly capable models.

## Assets and objectives

Potential assets include a raw physical measurement X, a device-bound value, a candidate shared value, and a future protocol transcript. Research objectives may include:

- estimating unpredictability of X given adversary information E;
- measuring agreement and disagreement between two systems;
- estimating information revealed by public reconciliation Π;
- evaluating whether an active observer can bias or replace the measurement;
- measuring repeatability and stability across sessions, boots, devices, and environmental conditions.

These are research objectives. They do not imply a deployed security guarantee.

## Adversary capabilities to consider

### Passive observer

The adversary may observe public transcripts, host-visible telemetry, timing, workloads, system state, network activity, or other signals available at the declared access level. State whether observations are local, remote, instrumented, or inferred.

### Active observer and chosen excitation

The adversary may introduce or request workloads, alter timing or message schedules, change environmental conditions, inject traffic, induce contention, or otherwise affect the measured substrate. A workload deliberately controlled by the experimenter is also an intervention that must be modeled and recorded.

### Privileged software or co-tenant

Depending on the study, the adversary may have local-user, administrator, hypervisor, cloud-operator, or co-tenant access. A compromised operating system, virtual-machine monitor, firmware, driver, measurement process, or data pipeline may expose or manipulate the source. State which of these are excluded and why.

### Adaptive and AI-assisted inference

The adversary may use repeated observations, known algorithms, source code, training data, and modern statistical or machine-learning methods. AI assistance is a way of improving inference over available inputs; it does not change the need to specify those inputs, resources, and capabilities.

### Physical and environmental access

Consider access to the device, power and thermal environment, electromagnetic or acoustic emissions, nearby sensors, reboots, replacement parts, and repeated enrollment captures. A study may exclude invasive access, but it must say so.

### Two-party channel adversary

For key-agreement work, assume the adversary can read the public transcript. A stronger model also lets the adversary modify, inject, replay, delay, or selectively suppress messages and influence the physical channel or observations.

## Required model record

Every protocol records:

- target asset and security objective;
- attacker identity and access level;
- observable channels, side information, and public transcript;
- attacker control over workload, timing, environment, and endpoints;
- access to training data, source code, and repeated captures;
- software, firmware, and hardware compromise assumptions;
- scope exclusions and the reason for each exclusion;
- the claimed protection window and the metric used to evaluate it.

Do not silently remove a measured channel from E because it weakens an entropy estimate.

## Authentication and agreement limitations

Correlated physical observations do not establish the identity of remote participants. A public discussion protocol also exposes messages that can leak information about a candidate secret. With an active unauthenticated channel, a man-in-the-middle may establish separate relationships with each endpoint or alter the transcript.

Any future agreement protocol must state its authentication basis, such as a pre-shared authentication key, a trusted out-of-band binding, or a separately analyzed public-key mechanism. If no such basis is assumed, the result must be described as unauthenticated agreement under the tested channel model. This project does not claim that substrate measurements remove the authentication problem.

## Failure and compromise cases

A result is invalidated or downgraded if the source is deterministic or attacker-controlled under the declared model; if side information or transcript leakage is omitted; if timestamps share an unmodeled clock; if data or labels leak across splits; if measurements are replayable; if a privileged component can replace the source; or if confidence bounds and estimator assumptions are not justified.

A failure of tested predictors only reports limits of those predictors on those data. It does not establish security against the threat model.
