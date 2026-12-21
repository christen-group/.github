# Christen Research Group

[Patrik Christen](https://www.patrikchristen.com)  
Professor of Applied Mathematics, [Institute for Information Systems, FHNW](https://www.fhnw.ch/en/business/about/institutes/information-systems)  
Associate Fellow, [INET Oxford](https://www.inet.ox.ac.uk), University of Oxford  
[ORCID](https://orcid.org/0000-0001-8854-0682)

**Whiteheadian computational engineering: process-relational modelling and high-performance simulation of socio-technical systems**

We build mathematical models and simulation software for systems whose structure changes as they run: economies whose supply networks rewire after a shock, cybercrime ecosystems whose actors and platforms keep shifting, and cellular automata whose patterns emerge and dissolve.

Our work brings together three things that are usually kept apart:

- **Process-relational mathematics**, inspired by A. N. Whitehead's philosophy of organism, in which relations and events, not fixed objects, are the basic building blocks.
- **Agent-based and cellular-automata models** of economic, social and socio-technical systems.
- **Hardware-aware simulation software** that runs such models efficiently on multicore CPUs, GPUs and supercomputers.

## Repositories

| Repository | What it is | Paper / thesis |
|---|---|---|
| [abm-partitioning-graf-2026](https://github.com/christen-group/abm-partitioning-graf-2026) | Dependency-based framework for assessing how well dynamic agent-based economic models can be partitioned for parallel execution (controlled prototype and INET Oxford macromodel) | Graf & Christen, [arXiv:2612.26621](https://arxiv.org/abs/2612.26621) · BSc thesis, C. Graf · [DOI 10.5281/zenodo.25292488](https://doi.org/10.5281/zenodo.25292488) |

<!-- Add one row per public repository. Student theses: name the student and degree. -->

## Student projects

Bachelor's and master's students at FHNW publish their thesis code and data here once the thesis is graded. Each project has its own repository with a README, a licence, citation metadata (`CITATION.cff`) and a Zenodo DOI for every release, so that results can be reproduced and cited. Current and [previous students](https://www.patrikchristen.com/previous_students.html) are listed on the website.

Interested in a thesis on agent-based modelling, simulation or process-relational mathematics? Get in touch (contact below).

## Open science

- Code under open licences (MIT unless stated otherwise)
- Every release archived on [Zenodo](https://zenodo.org) with a DOI
- Preprints on [arXiv](https://arxiv.org)
- "Cite this repository" metadata in each project

Publications: [journal articles](https://www.patrikchristen.com/journal_publications.html) · [conference papers](https://www.patrikchristen.com/conference_full_papers.html)

## Contact

Prof. Dr. Patrik Christen · Professor of Applied Mathematics, FHNW · Associate Fellow, Complexity Group, [INET Oxford](https://www.inet.ox.ac.uk), University of Oxford
[Website](https://www.patrikchristen.com) · [ORCID 0000-0001-8854-0682](https://orcid.org/0000-0001-8854-0682)

---

## For group members

### Repository naming convention

All repositories in `christen-group` follow a standardized lowercase, hyphen-separated naming scheme organized by **primary research area**:

1. **Paper & Thesis Artifacts (BSc, MSc, Fellows):**  
   `<area>-<topic>-<firstauthor>-<year>`
2. **Seminar & Course Projects:**  
   `<area>-<topic>-seminar-<firstauthor>-<year>`
3. **Research Projects (grant-funded, long-lived):**  
   `<area>-<project>` *(no author or year suffix)*

The year is the year the work starts.

#### Area prefixes

| Prefix | Research area | Examples |
| :--- | :--- | :--- |
| **`abm-`** | Agent-based modelling methods, partitioning, and simulation | `abm-partitioning-graf-2026`<br>`abm-memory-tofighi-2026` |
| **`ca-`** | Cellular automata, emergent patterns, and motif analysis | `ca-motif-fingerprinting` (project) |
| **`prog-`** | Programming languages, memory layouts, data structures, and hardware-aware programming | `prog-julia-cpp-ackermann-2026`<br>`prog-memory-locality-werthmueller-2027` |
| **`math-`** | Process-relational mathematics and formal verification (Lean) | `math-lean-model-classes-wyss-2027` |
| **`ai-`** | AI agents, AI safety, and AI ethics | `ai-reward-hacking-martin-2026`<br>`ai-agent-boundaries-peechatt-2027` |
| **`econ-`** | Applied economic models, market dynamics, and policy analysis | `econ-network-rewiring-shalavylo-2026` |

> **Tip on overlapping topics:** Classify repositories by their **primary methodological or domain contribution** (e.g., an ABM partitioning engine evaluated on an economic model uses `abm-`), and use **GitHub Topics** (`abm`, `programming`, `economics`, `crime`, `bsc-thesis`, `seminar`, `fellow`, `paper-artifact`) to cross-link related areas.

---

### Open-science release workflow (GitHub + Zenodo DOI)

Every thesis, seminar project, and paper artifact must be clean, reproducible, and archived with a permanent **Zenodo DOI** before paper submission or thesis completion.

#### 1. Prepare a Clean Repository
Before pushing to `christen-group`, verify that your repository contains:
- **`README.md`:** Clear overview, directory layout, dependencies, and step-by-step instructions to reproduce tables and figures.
- **`LICENSE`:** Open-source license (default: `MIT` or `Apache-2.0`).
- **`CITATION.cff`:** Structured citation metadata (used automatically by Zenodo to populate author names, ORCIDs, title, and license).
- **`.gitignore`:** Exclude bytecode (`__pycache__/`, `*.pyc`), virtual environments (`.venv/`), IDE folders (`.vscode/`, `.idea/`), and large regenerable binary caches (`*.pkl`, raw datasets exceeding GitHub limits). Keep generated summary CSV tables and figures so results can be inspected directly.

#### 2. Push to `christen-group`
Create a **Public** repository in `christen-group` following the naming convention above (Zenodo only indexes public repositories) and push your `main` branch:

```bash
git init
git branch -M main
git add .
git commit -m "Initial release v1.0.0"
git remote add origin https://github.com/christen-group/<repo-name>.git
git push -u origin main
```

#### 3. Mint a Permanent DOI via Zenodo
1. Log in to [Zenodo](https://zenodo.org) with your GitHub account.
2. Go to **Account → GitHub**, click **Sync now**, and toggle **ON** `christen-group/<repo-name>`. *(If `christen-group` is not listed, check GitHub **Settings → Applications → Authorized OAuth Apps → Zenodo** and grant organization access.)*
3. On GitHub, open your repository's **Releases → Draft a new release**.
4. Create tag **`v1.0.0`**, add a short release title (`v1.0.0: Initial public release`), and click **Publish release**.
5. Wait 1–2 minutes for Zenodo to archive the release and mint a permanent DOI (`10.5281/zenodo.<ID>`).
6. Add the Zenodo DOI badge to your `README.md` and cite both the GitHub URL and Zenodo DOI in your thesis or manuscript's **Data and code availability** section.
