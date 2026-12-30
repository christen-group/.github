# Christen Research Group

**Whiteheadian computational engineering: process-relational modelling and high-performance simulation of socio-technical systems**

We build mathematical models and simulation software for systems whose structure changes as they run: economies whose supply networks rewire after a shock, and cellular automata whose patterns emerge and dissolve. We are now turning to cybercrime ecosystems, whose actors and platforms keep shifting.

We start from Whitehead's process philosophy, in which events and their relations come first, and things are patterns that endure. We state our reading of it in mathematics and implement this directly in C++ that fits the hardware. Mathematics, models, and software are three sides of the same work:

- **Mathematics:** process-relational mathematics that states A. N. Whitehead's process philosophy as a formalism, with events and relations as the basic building blocks.
- **Models:** agent-based and cellular-automata models of economic, social, and socio-technical systems.
- **Software:** hardware-aware simulation software that makes efficient use of memory and multicore CPUs, and aims at GPUs and supercomputers.

## Repositories

| Repository | Description | Artefact |
|---|---|---|
| [abm-memory-tofighi-2026](https://github.com/christen-group/abm-memory-tofighi-2026) | Memory-aware programming patterns for agent-based economic models: selective history access, bounded rolling histories, incremental archival, and compact numeric representation (prototype based on the INET Oxford macromodel) | Paper,&nbsp;S.&nbsp;Tofighi&nbsp;&amp;&nbsp;P.&nbsp;Christen,&nbsp;[arXiv:2612.34836](https://arxiv.org/abs/2612.34836),&nbsp;2026<br>[BSc&nbsp;thesis](https://studierendenprojekte.wirtschaft.fhnw.ch/en/view/5094),&nbsp;S.&nbsp;Tofighi,&nbsp;FHNW,&nbsp;2026<br>Code,&nbsp;Zenodo,&nbsp;[DOI&nbsp;10.5281/zenodo.25582669](https://doi.org/10.5281/zenodo.25582669),&nbsp;2026 |
| [abm-macro-toolbox](https://github.com/christen-group/abm-macro-toolbox) | Short Jupyter examples of working with the INET Oxford macroeconomic agent-based model, for students of economics and finance | Educational&nbsp;collection,&nbsp;ongoing,&nbsp;2026 |
| [math-lean-toolbox](https://github.com/christen-group/math-lean-toolbox) | Basic programming elements in Lean 4 and C++23, side by side: definitions and proofs in Lean (with Mathlib and CSLib), implementations in C++ | Educational&nbsp;collection,&nbsp;ongoing,&nbsp;2026 |
| [prog-cpp-toolbox](https://github.com/christen-group/prog-cpp-toolbox) | Standalone educational C++ examples: data layout, time and memory measurement, hardware performance, parallelism, reproducibility, and the compiler | Educational&nbsp;collection,&nbsp;ongoing,&nbsp;2026 |
| [ca-motif-fingerprinting](https://github.com/christen-group/ca-motif-fingerprinting) | Space-time motif fingerprints of cellular automata and lattice models | Research&nbsp;project,&nbsp;in&nbsp;preparation,&nbsp;2026 |
| [abm-partitioning-graf-2026](https://github.com/christen-group/abm-partitioning-graf-2026) | Dependency-based framework for assessing how well dynamic agent-based economic models can be partitioned for parallel execution (controlled prototype and INET Oxford macromodel) | Paper,&nbsp;C.&nbsp;Graf&nbsp;&amp;&nbsp;P.&nbsp;Christen,&nbsp;[arXiv:2612.26621](https://arxiv.org/abs/2612.26621),&nbsp;2026<br>[BSc&nbsp;thesis](https://studierendenprojekte.wirtschaft.fhnw.ch/en/view/4906),&nbsp;C.&nbsp;Graf,&nbsp;FHNW,&nbsp;2026<br>Code,&nbsp;Zenodo,&nbsp;[DOI&nbsp;10.5281/zenodo.25292488](https://doi.org/10.5281/zenodo.25292488),&nbsp;2026 |

<!-- Add one row per repository, newest at the top. Student theses: name the student and degree. -->

## Research projects

Long-lived projects have their repositories here, named after the project rather than a person. They hold the project's code, data, and documentation as the work develops. Each release gets a Zenodo DOI, and papers from the project cite the release they used.

## Students and fellows

Bachelor's and master's students at FHNW and visiting fellows publish the code and data behind their theses and papers here once the work is finished. Each has its own repository with a README, a licence, citation metadata (`CITATION.cff`), and a Zenodo DOI for every release, so that results can be reproduced and cited. Current and [previous students](https://www.patrikchristen.com/group.html#previous) are listed on the website.

Interested in a thesis on agent-based modelling, simulation, or process-relational mathematics? Get in touch via the [website](https://www.patrikchristen.com).

## Open science

- Code under open licences (MIT unless stated otherwise)
- Every release archived on [Zenodo](https://zenodo.org) with a DOI
- Preprints on [arXiv](https://arxiv.org)
- "Cite this repository" metadata in each project

Publications: [journal articles](https://www.patrikchristen.com/publications.html#journal) / [conference papers](https://www.patrikchristen.com/publications.html#conference)

Group members: see the [guide](https://github.com/christen-group/.github/blob/main/GUIDE.md) for repository naming and the release workflow.
