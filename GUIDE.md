# Guide for group members

## Repository naming convention

All repositories in `christen-group` follow a standardized lowercase, hyphen-separated naming scheme organized by **primary research area**:

1. **Paper & Thesis Artifacts (BSc, MSc, Fellows):**  
   `<area>-<topic>-<firstauthor>-<year>`
2. **Seminar & Course Projects:**  
   `<area>-<topic>-seminar-<firstauthor>-<year>`
3. **Research Projects (long-lived):**  
   `<area>-<project>` *(no author or year suffix)*

The year is the year the work starts.

### Area prefixes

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

## Open-science release workflow (GitHub + Zenodo DOI)

Every thesis, seminar project, and paper artifact must be clean, reproducible, and archived with a permanent **Zenodo DOI** before paper submission or thesis completion.

### 1. Prepare a Clean Repository
Before pushing to `christen-group`, verify that your repository contains:
- **`README.md`:** Clear overview, directory layout, dependencies, and step-by-step instructions to reproduce tables and figures.
- **`LICENSE`:** Open-source license (default: `MIT` or `Apache-2.0`).
- **`CITATION.cff`:** Structured citation metadata (used automatically by Zenodo to populate author names, ORCIDs, title, and license).
- **`.gitignore`:** Exclude bytecode (`__pycache__/`, `*.pyc`), virtual environments (`.venv/`), IDE folders (`.vscode/`, `.idea/`), and large regenerable binary caches (`*.pkl`, raw datasets exceeding GitHub limits). Keep generated summary CSV tables and figures so results can be inspected directly.

### 2. Bring the repository into `christen-group`
Group members cannot create repositories in `christen-group` themselves. There are two ways in; both keep the naming convention above:

- **Patrik creates the repository** in `christen-group` and gives you write access. You then push your `main` branch:

  ```bash
  git init
  git branch -M main
  git add .
  git commit -m "Initial version"
  git remote add origin https://github.com/christen-group/<repo-name>.git
  git push -u origin main
  ```

- **You transfer your own repository:** on GitHub, open your repository's **Settings → General → Danger Zone → Transfer ownership** and transfer it to Patrik (`patrik-christen`), who moves it into `christen-group` and renames it according to the naming convention. Tell him first, so that he expects the transfer.

The repository must be **public** before it can be archived on Zenodo (Zenodo only indexes public repositories).

### 3. Mint a Permanent DOI via Zenodo
Releases and DOIs are made by **Patrik Christen** only. Group members do not switch repositories on in Zenodo and do not publish GitHub releases.

1. **You:** go through the **release checklist** below and tell Patrik when the repository is ready.
2. **Patrik:** checks the repository, switches it **ON** in Zenodo (**Account → GitHub → Sync now**), and publishes the GitHub release: tag **`v1.0.0`**, release title `v1.0.0 (accompanies arXiv:XXXX.XXXXX)`, and the version's `CHANGELOG.md` section as the description.
3. Zenodo archives the release and mints a permanent DOI (`10.5281/zenodo.<ID>`) within a few minutes. Patrik sends you the DOIs.
4. **You:** add the concept DOI to `CITATION.cff`, `README.md` and `CHANGELOG.md`, and cite both the GitHub URL and the Zenodo DOI in your thesis or manuscript's **Data and code availability** section.

### Release checklist

Every release is archived on Zenodo with a permanent DOI, and a Zenodo record cannot be deleted. Switch a repository on in Zenodo only when it is ready, because every release, including an accidental one, is minted. Check before each release:

- [ ] **Title** in `CITATION.cff` is the title of the arXiv article (not the thesis title).
- [ ] **Affiliations** in `CITATION.cff`, worded exactly as follows:
  - students: `Institute for Information Systems, FHNW University of Applied Sciences and Arts Northwestern Switzerland`
  - Patrik Christen: `Institute for Information Systems, FHNW University of Applied Sciences and Arts Northwestern Switzerland; Institute for New Economic Thinking at the Oxford Martin School, University of Oxford`
  - In Zenodo's edit form, enter multiple affiliations as separate entries.
- [ ] **No abstract** in `CITATION.cff` and no description on Zenodo.
- [ ] **No personal details** in any file: local paths and user names (for example `C:\Users\<name>\...` in recorded interpreter paths or environment metadata) are replaced, e.g. by `python.exe`. Note the change in `CHANGELOG.md` and state that no measured value changed.
- [ ] **Journal** named only once the manuscript is actually submitted. Until then, cite the arXiv preprint only (`journal: "arXiv preprint"` under `preferred-citation`; no journal in `README.md`, `CHANGELOG.md` or the release text). Never put a journal in the release title.
- [ ] **Release title** in the form `v1.0.0 (accompanies arXiv:XXXX.XXXXX)`; **release description** is the `CHANGELOG.md` section of that version.
- [ ] **Names**: every author named in `CITATION.cff` has agreed to appear in the permanent Zenodo record.
- [ ] **After minting**: add the concept DOI (all versions) to `CITATION.cff` (`doi:`), `README.md` and `CHANGELOG.md`.
