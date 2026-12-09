# Multi-View Deep Causal Learning for Drug–Target Interaction Prediction

PhD research project of Hussen Yesuf (Nanjing University of Science and Technology,
School of Computer Science and Engineering; supervisor: Dong-Jun Yu).
Dissertation proposal: `docs/proposal/2026-04_PhD-proposal_Hussen-Yesuf.pdf`.

The dissertation is built around three papers:

| # | Working title | Dissertation chapter | Status (per proposal) |
|---|---------------|----------------------|------------------------|
| 1 | Multi-View Deep Representation Learning for Accurate DTI Prediction Across Heterogeneous Benchmarks | Ch. 3 | In process (Jan 2024 – Oct 2025 window) |
| 2 | Causal-Invariant Learning for Robust DTI Prediction Under Distribution Shift and Protocol Variation | Ch. 4 | In process (Nov 2025 – Jun 2026 window) |
| 3 | Interpretable and Calibrated Causal-Multi-View Models for Reliable DTI Prediction | Ch. 5 | To be done (Jul – Dec 2026) |

## Getting started (new collaborators)

```bash
git clone git@github.com:NatnaelTaddese/drug-target-interaction.git
```

1. Read `handoff/HANDOFF.md` (current state + next steps), then the last entries of
   `handoff/PROGRESS_LOG.md`, then the proposal in `docs/proposal/`.
2. **Data is not in the repo.** Ask for the six benchmark CSVs (DAVIS, KIBA, BindingDB_Kd, each
   regression + binary, ~200 MB) and put them in `data/raw/` with the names in `data/README.md`.
3. **Paper PDFs are not in the repo** (copyright + size). `literature/papers/INVENTORY.md` lists
   every PDF with its file name and theme folder; `literature/READING_LIST.md` has links.
4. Conventions (reproducible experiments, no fabricated citations, numbers only from
   `results/`) are in `CLAUDE.md` and apply to humans too.
5. **Never push to `main`, and never force-push it.** Work on a branch
   (`git switch -c <your-name>/<topic>`), push the branch, and open a pull request for review.
   GitHub does not enforce this on this repo (branch protection needs a paid plan for private
   repos), so it relies on everyone following it.

## Folder layout

```
docs/
  proposal/     the approved proposal PDF
  notes/        your own notes, derivations, meeting notes
literature/
  README.md         naming + filing conventions
  READING_LIST.md   papers to add (not yet on disk), grouped and prioritised
  BIBLIOGRAPHY.bib  BibTeX for everything cited here
  papers/
    INVENTORY.md               one row per PDF on disk: what it is, why it matters
    00_reviews/                surveys and reviews
    01_multiview-fusion/       multi-view / multimodal DTI models
    02_graph-structure/        graph- and structure-centric DTI models
    03_generalization-coldstart/ domain generalisation, cold start, distribution shift
    04_causal-invariant/       causal / invariant learning (empty: see READING_LIST.md)
    05_benchmarks-baselines/   benchmark + baseline papers (DeepDTA, GraphDTA, ...)
    06_reliability-calibration/ uncertainty, calibration, interpretability
    _duplicates/               duplicate copies kept out of the way
data/
  README.md     provenance and caveats for every dataset file
  raw/          DAVIS, KIBA, BindingDB_Kd as downloaded (regression + binary variants)
  processed/    derived features/encodings (write code that regenerates these)
  splits/       saved split index files, so experiments are reproducible
src/            model and training code
experiments/    one subfolder per experiment: config + log + command used
results/        tables, figures, metrics produced by experiments
manuscripts/
  paper1_multiview/ paper2_causal-invariant/ paper3_interpretability-calibration/
handoff/
  HANDOFF.md      read this first when picking the project up
  PROGRESS_LOG.md dated log of what happened
  DECISIONS.md    decisions and their reasons
  FILE_RENAMES.csv old path -> new path for the 2026-12-09 reorganisation
```

Nothing in `data/raw/` or `docs/proposal/` was edited; the 2026-12-09 reorganisation only
moved and renamed files. The full old→new mapping is in `handoff/FILE_RENAMES.csv`.
