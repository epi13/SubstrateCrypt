# Evidence

This directory contains reviewed reports and manifests, not a claim that a source is secure. At setup, there are no SubstrateCrypt measurements.

Use one folder per study identifier. A study may include a preregistration, environment inventory, protocol hash, run manifests, raw artifacts or controlled-access references, checksums, analysis outputs, and a report. Keep raw data outside Git when it contains sensitive host information or is too large; record its immutable hash and access conditions.

Never add real secrets, keys, credentials, private machine identifiers, or unrelated process data. Preserve failed, interrupted, negative, and inconclusive runs with their original status. Mark synthetic traces and injected signals clearly.

Every research claim must include an evidence status from docs/REPRODUCIBILITY_AND_EVIDENCE.md. A manifest is available at [manifest.example.json](manifest.example.json); it is a placeholder and contains no measurement.
