# Experiments

Every study has an identifier, a versioned protocol, a declared adversary model, a raw sample definition, controls, an uncertainty plan, a data-handling plan, and a claim status.

Start from [preregistration.yaml](templates/preregistration.yaml). Replace every placeholder before collection. Commit and hash the frozen protocol before confirmatory acquisition. Store pilot and synthetic-control records separately from physical confirmatory evidence.

The initial planned study is [worker-03 source characterization](../docs/WORKER-03-INITIAL-EXPERIMENT.md). No capture code or experiment has been run by this repository yet.

Each study should document:

- objective, primary hypothesis, null, and falsification conditions;
- source, sampling process, clock or sensor dependency, and calibration;
- adversary observations, active controls, and side information;
- randomized conditions, replicates, grouping, controls, and exclusions;
- estimator versions, uncertainty methods, and analysis freeze;
- resource ceilings, owner permission, abort and recovery plans;
- artifact paths, hashes, access classification, and report status.
