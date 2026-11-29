# SubstrateCrypt

Computational Substrate Cryptography — investigating endogenous physical entropy, coupled computational subsystems, and information asymmetry as foundations for cryptographic primitives and secret-key agreement.

## Research position

SubstrateCrypt asks whether observable physical behavior inside ordinary computational systems can provide useful, measurable unpredictability or shared information under an explicit adversary model. The work is research-first. The repository currently contains plans and documentation; it contains no production cryptographic implementation, validated entropy source, or measured security result.

The project makes no claim that RSA or any other deployed cryptographic primitive has been broken. The research is relevant independently of that question.

## Research themes

- **Endogenous physical entropy:** timing jitter, scheduling, memory, power-state, thermal, and other substrate behavior. Variation alone does not establish entropy.
- **Controlled excitation:** bounded, recorded workloads that test how a selected subsystem responds and couples to others.
- **Adversarial conditional min-entropy:** quantify what remains unpredictable after conditioning on the observations and interventions available to a declared adversary.
- **Subsystem coupling:** map how signals and excitations propagate through the machine, including observer effects and common causes.
- **Substrate-bound secrets:** investigate whether physical measurements can support stable, device-associated values while resisting observation, cloning, and environmental change.
- **Correlated physical key agreement:** a longer-term question about whether two systems can derive matching secret material while an observer has correlated measurements and sees the public transcript.

## Scientific boundaries

Noise, complexity, variation, and entropy are different properties. A signal that current predictors fail to forecast does not establish security. Passing statistical test batteries, applying a hash, or observing disagreement between a few clocks also does not establish entropy. Every claim must identify its source, side information, estimator, uncertainty, controls, and replication status.

Physical correlation alone does not authenticate parties or their messages. Any future key-agreement study must account for reconciliation leakage, privacy amplification, active manipulation, and an authenticated communication assumption or mechanism. The limitations are described in the [research charter](docs/RESEARCH_CHARTER.md) and [threat model](docs/THREAT_MODEL.md).

No material in this repository is approved for production cryptography, key generation, or protection of user data.

## Start here

- [Research charter](docs/RESEARCH_CHARTER.md)
- [Threat model](docs/THREAT_MODEL.md)
- [Experimental methodology](docs/EXPERIMENTAL_METHODOLOGY.md)
- [Initial worker-03 experiment plan](docs/WORKER-03-INITIAL-EXPERIMENT.md)
- [Reproducibility and evidence conventions](docs/REPRODUCIBILITY_AND_EVIDENCE.md)
- [Phased roadmap](docs/ROADMAP.md)
- [Literature and prior work](docs/LITERATURE.md)
- [Project layout](docs/PROJECT_LAYOUT.md)
- [Contributor guidance](CONTRIBUTING.md)
- [Agent guidance](AGENTS.md)

## Current status

All SubstrateCrypt hypotheses are untested. No worker-03 experiment or entropy assessment has been performed by this repository. Any prior inventory in a sibling project is historical context and must be refreshed before a new campaign.

The design draws methodological lessons from [dSense](https://github.com/epi13/dSense), [SenseTrace](https://github.com/epi13/SenseTrace), and [ClockPressure](https://github.com/epi13/ClockPressure). No sibling code or evidence is imported as cryptographic evidence.

## References

The starting literature includes [NIST SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final), the [Jitterentropy library](https://github.com/smuellerDD/jitterentropy-library), Maurer's work on [secret-key agreement by public discussion](https://crypto.ethz.ch/publications/files/Maurer93a.pdf), and experimental work on [wireless physical-layer key generation](https://doi.org/10.1109/ACCESS.2016.2604618). See [Literature](docs/LITERATURE.md) for context and caveats.
