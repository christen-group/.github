# Christen Research Group

Welcome to the official GitHub organization of the **Christen Research Group** (Prof. Dr. Patrik Christen), based at the **Institute for Information Systems, FHNW University of Applied Sciences and Arts Northwestern Switzerland** and affiliated with the **Institute for New Economic Thinking (INET) at the Oxford Martin School, University of Oxford**.

- **Website:** [patrikchristen.com](https://patrikchristen.com)
- **ORCID:** [0000-0001-8854-0682](https://orcid.org)

---

## Repository Naming Convention

All repositories in `christen-group` follow a standardized lowercase, hyphen-separated naming scheme organized by **primary research area**:

1. **Paper & Thesis Artifacts (BSc, MSc, Fellows):**  
   `<area>-<topic>-<firstauthor>-<year>`
2. **Seminar & Course Projects:**  
   `<area>-<topic>-seminar-<firstauthor>-<year>`
3. **Core Group & Long-Lived Software (Grants & Fellows):**  
   `<area>-<project>` *(no author or year suffix)*

### Area Prefixes

| Prefix | Research Area | Paper / Student Artifact Example | Core Software Example |
| :--- | :--- | :--- | :--- |
| **`abm-`** | Agent-based modelling methods, partitioning, and simulation engines | `abm-partitioning-graf-2026`<br>`abm-memory-tofighi-2026` | `abm-unbifurcate`<br>`abm-ecs-engine` |
| **`prog-`** | Programming languages, memory layouts, data structures, and compilers | `prog-soa-containers-meier-2027` | `prog-immutable-regions` |
| **`econ-`** | Applied economic models, market dynamics, and policy analysis | `econ-supply-shocks-smith-2027` | `econ-macro-calibration` |
| **`crime-`** | Crime modelling, illicit networks, fraud, and computational criminology | `crime-network-disruption-keller-2026`<br>`crime-fraud-seminar-brunner-2027` | `crime-graph-analysis` |

> **Tip on overlapping topics:** Classify repositories by their **primary methodological or domain contribution** (e.g., an ABM partitioning engine evaluated on an economic model uses `abm-`), and use **GitHub Topics** (`abm`, `programming`, `economics`, `crime`, `bsc-thesis`, `seminar`, `fellow`, `paper-artifact`) to cross-link related areas.

---

## Student & Fellow Open-Science Release Workflow (GitHub + Zenodo DOI)

Every thesis, seminar project, and paper artifact must be clean, reproducible, and archived with a permanent **Zenodo DOI** before paper submission or thesis completion.

### 1. Prepare a Clean Repository
Before pushing to `christen-group`, verify that your repository contains:
- **`README.md`:** Clear overview, directory layout, dependencies, and step-by-step instructions to reproduce tables and figures.
- **`LICENSE`:** Open-source license (default: `MIT` or `Apache-2.0`).
- **`CITATION.cff`:** Structured citation metadata (used automatically by Zenodo to populate author names, ORCIDs, title, and license).
- **`.gitignore`:** Exclude bytecode (`__pycache__/`, `*.pyc`), virtual environments (`.venv/`), IDE folders (`.vscode/`, `.idea/`), and large regenerable binary caches (`*.pkl`, raw datasets exceeding GitHub limits). Keep generated summary CSV tables and figures so results can be inspected directly.

### 2. Push to `christen-group`
Create a **Public** repository in `christen-group` following the naming convention above (Zenodo only indexes public repositories) and push your `main` branch:

```bash
git init
git branch -M main
git add .
git commit -m "Initial release v1.0.0"
git remote add origin https://github.com<repo-name>.git
git push -u origin main
```

### 3. Mint a Permanent DOI via Zenodo
1. Log in to [Zenodo](https://zenodo.org) with your GitHub account.
2. Go to **Account → GitHub**, click **Sync now**, and toggle **ON** `christen-group/<repo-name>`. *(If `christen-group` is not listed, check GitHub **Settings → Applications → Authorized OAuth Apps → Zenodo** and grant organization access.)*
3. On GitHub, open your repository's **Releases → Draft a new release**.
4. Create tag **`v1.0.0`**, add a short release title (`v1.0.0: Initial public release`), and click **Publish release**.
5. Wait 1–2 minutes for Zenodo to archive the release and mint a permanent DOI (`10.5281/zenodo.<ID>`).
6. Add the Zenodo DOI badge to your `README.md` and cite both the GitHub URL and Zenodo DOI in your thesis or manuscript's **Data and code availability** section.
