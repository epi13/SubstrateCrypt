# Literature and prior work

This list establishes starting points. The cited work provides methods and theory for neighboring problems; it does not validate a SubstrateCrypt source or claim.

## Entropy sources and timing jitter

1. Meltem Sönmez Turan, Elaine Barker, John Kelsey, Kerry McKay, Mary Baish, and Michael Boyle. [NIST SP 800-90B: Recommendation for the Entropy Sources Used for Random Bit Generation](https://csrc.nist.gov/pubs/sp/800/90/b/final), January 2018. The publication specifies design principles, requirements, and validation tests for entropy sources used in random bit generation. It is one component of the NIST SP 800-90 family, not a key-agreement protocol or proof of an arbitrary physical source. NIST lists two potential errata items, last updated May 29, 2025; consult the [errata page](https://csrc.nist.gov/files/pubs/sp/800/90/b/final/docs/sp800-90b_errata_potential_updates.pdf) when choosing calculations.

2. Stephan Mueller, [Jitterentropy Library](https://github.com/smuellerDD/jitterentropy-library) and its linked design documentation. This is an existing CPU execution-timing-jitter noise source and an implementation precedent. Its own documentation discusses health tests and operational caveats, including virtualization effects. Its existence does not establish that other host measurements have equivalent entropy or security.

## Secret-key agreement by public discussion

3. Ueli M. Maurer. [“Secret Key Agreement by Public Discussion from Common Information.”](https://crypto.ethz.ch/publications/files/Maurer93a.pdf) IEEE Transactions on Information Theory, 39(3), 733–742, May 1993. The model studies two parties with correlated observations and an adversary with related information; public discussion is part of the protocol. The paper assumes messages are observable and that modification or injection is detected. It explains why authentication and the source relationship matter.

4. Ueli Maurer and Stefan Wolf. [“Secret Key Agreement Over a Non-authenticated Channel — Part I: Definitions and Bounds.”](https://crypto.ethz.ch/publications/MauWol03a.html) IEEE Transactions on Information Theory, 49(4), 822–831, April 2003. This work explicitly considers active adversaries with read and write access to the communication channel and gives impossibility results. It is a primary reference for keeping authentication and active channel manipulation in the research model.

## Physical-layer key generation

5. Junqing Zhang, Roger Woods, Trung Q. Duong, Alan Marshall, Yuan Ding, Yi Huang, and Qian Xu. [“Experimental Study on Key Generation for Physical Layer Security in Wireless Communications.”](https://doi.org/10.1109/ACCESS.2016.2604618) IEEE Access, 4, 4464–4477, 2016. This wireless testbed study examines temporal variation, channel reciprocity, and spatial decorrelation. It is an adjacent physical-layer research example; its radio channel model does not transfer automatically to CPU, memory, timing, or other computational substrates.

## Related project methods

- [dSense](https://github.com/epi13/dSense) contributes labeled capture, channel-quality, dataset-integrity, and replay concepts. Its README explicitly says its mixed representation is not secure randomness.
- [SenseTrace](https://github.com/epi13/SenseTrace) contributes frozen protocol versions, grouped holdouts, negative controls, calibration, and claim boundaries. Its measurement results concern its own study and are not entropy evidence.
- [ClockPressure](https://github.com/epi13/ClockPressure) contributes controlled workload, independent-reference, observer-effect, dependency-graph, and artifact-provenance practices. Differently named clocks may share dependencies.

No code or evidence is imported from these repositories. Future references should include the primary source, version or publication date, relevant assumptions, and the specific claim they inform.
