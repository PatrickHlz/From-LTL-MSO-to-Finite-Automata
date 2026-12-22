# From-LTL-MSO-to-Finite-Automata

**Technical Report**

**Author:** HOLTZMANN Patrick  
**Supervisor:** STAN Daniel

**Date:** July 2026

## Abstract

Regular model checking is a verification framework for parameterized systems, where the number of processes is arbitrary. In this framework, systems are described by automata operating on infinite words, and specifications are expressed in LTL(MSO)[2], a temporal logic combining LTL (Linear-time Temporal Logic) for the temporal dimension with monadic second-order logic for the description of the system's states.

Although the theoretical foundations of this approach have been established, no implementation had been proposed until now. In this article, we present the first implementation of regular model checking for LTL(MSO), relying on modern tools: MONA for the WS1S decision procedures, Spot for translating LTL into Büchi automata, and Z3 for Boolean simplification.

We describe a translation of LTL(MSO) into standard LTL for a fixed parameter. We evaluate our implementation on classic parameterized protocols.

## Keywords

Regular model checking, LTL(MSO), parameterized systems, Büchi automata, MONA, Spot, Z3.

## Document Status

The current version may contain inaccuracies, incomplete explanations, or aspects that require further investigation. Some results and technical details may be refined in subsequent revisions.

Readers are welcome to report errors, suggest corrections, or provide feedback.
