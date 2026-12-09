# HANDOFF — read this first

Last updated: **2026-12-09** by a Claude Code session (literature review report written:
`literature/LITERATURE_REVIEW.md`).

## Where the project stands

- The **proposal is written and approved in substance** (`docs/proposal/`), and it defines
  three papers / three research questions. Supervisor's审核意见 field in the proposal PDF is
  still blank ("未审"), so the formal sign-off may still be pending — worth confirming.
- **Literature**: 48 distinct papers on disk (49 PDFs). Strong on multi-view fusion, graph
  models and cold start/domain generalisation; since the second pass on 2026-12-09 it also
  covers causal/invariant learning (17 papers in `papers/04`), benchmarks and baselines (5 in
  `papers/05`) and calibration/uncertainty/attribution (6 in `papers/06`). Four papers are
  still missing: the DAVIS and KIBA dataset papers, GraphDTA and Bernett 2024. They are
  listed in `literature/READING_LIST.md`.
- **Literature review report**: `literature/LITERATURE_REVIEW.md` (2026-12-09) — per-paper
  entries for all 48 papers (method, views/causal mechanism, datasets and splits, key results,
  read depth), then synthesis: standard baselines, the one split suite to adopt, and the genuine
  gaps per paper. **Read §0 (ten-point summary) and §9 (gaps per paper) before planning any
  experiment.** Two findings there change the plan: (i) DrugBAN drops from AUROC 0.960 in-domain
  to 0.575 under a clustering-based cross-domain split, which is Paper 2's motivation; (ii) on
  DrugOOD the best published invariance method beats plain ERM by ~1 AUC point while the IID
  oracle is 14–19 points higher, so the proposal's ">10% OOD gain" target needs restating.
- **Data**: DAVIS, KIBA and BindingDB_Kd are present in `data/raw/`, each as a regression and
  a binary file. Provenance, label transforms and binarisation thresholds are **not recorded**
  — see the open questions in `data/README.md`. Resolve these before writing any loss function.
- **Code**: none, anywhere. Hussen confirmed on 2026-12-09 that the implementation starts from
  scratch in this folder — there is no earlier codebase to inherit or port. `src/`,
  `experiments/` and `results/` are empty scaffolding waiting for it.
- **Manuscripts**: none yet. `manuscripts/paper{1,2,3}_*` are empty scaffolding.
- Per the proposal's own schedule, Paper 1 and Paper 2 are "in process" and Paper 3 is "to be
  done" by December 2026, with dissertation writing in 2026–2027. The folder shows no code or
  draft yet, so the real state is earlier than that schedule assumes.

## Next steps, in the order I would take them

1. **Pin down the data.** Answer the five open questions in `data/README.md` (source + version
   of each CSV, whether `Y` is Kd or pKd, the binarisation thresholds, the KIBA off-by-one
   line count). Write the answers into that file. Everything downstream depends on it.
2. **Read CE-DTI** (Qiao, Wang & Li, *Bioinformatics* 2024, btae570 — on disk as
   `literature/papers/04_causal-invariant/2024_Qiao_CE-DTI_Bioinformatics.pdf`). It already does causal/non-causal separation with invariance for DTI, so
   Paper 2's novelty has to be stated against it. Then DrugOOD and "Beyond Random Splits".
3. **Fix the split protocol before modelling.** Adopt the canonical suite in
   `literature/LITERATURE_REVIEW.md` §8.3: PCIM-DTA's five settings (Warm, Cold-drug, Cold-target,
   Cold-both, Scaffold-drug — reusing its released split files where possible), **plus a
   protein-cluster split** (3-mer Jaccard / MMseqs2, from "Beyond Random Splits") and
   cross-dataset transfer in every direction. Save them as index files in `data/splits/` and use
   the same splits for all three papers. Report AUPRC first on binary tasks: §8.1 shows AUROC
   staying at ~0.94 while AUPR falls from 0.92 to 0.62 across cold-start cells.
4. **Reproduce one baseline end to end** (DeepDTA or GraphDTA via DeepPurpose) on your splits,
   and store the metrics in `results/`. A reproduced baseline is what makes Paper 1's claims
   checkable; without it every later number is unanchored.
5. **Then build Paper 1's architecture** view by view (molecular-graph view → protein-sequence
   view → higher-order graph view → adaptive fusion), with an ablation per view, since
   "adaptive fusion beats fixed fusion" is the paper's whole claim.
6. **Define "environment" explicitly for Paper 2** before implementing IRM/REx. Candidates:
   dataset of origin, assay/protocol type, affinity range, scaffold cluster, target family.
   The choice of environment is the single biggest determinant of whether invariance helps,
   and the IRM critiques on disk (Rosenfeld, Ahuja, DomainBed) say why. Read DrugOOD first: it
   benchmarks IRM/GroupDRO/DANN/Coral/Mixup on this kind of data and finds **no clear gain over
   ERM**, so "multi-view model + IRM penalty" is an experiment that has effectively been run and
   came out flat. `LITERATURE_REVIEW.md` §9 lists the three routes that are still open (mechanistic
   invariance on an interpretable substructure; invariance on the *protein* view, where the damage
   actually is; environment design as the contribution) and the baselines required (tuned ERM,
   V-REx, Group DRO, CIGA, MMDG-DTI).
7. **Decide and write down the Paper 1 delta over MINDG.** MINDG (on disk, co-authored by the
   supervisor) already combines sequence features, higher-order graph attention and multi-view
   adaptive integration. Paper 1 needs a sharper difference than "more views".

## Open questions for Hussen

- Which journal is Paper 1 targeted at, and is there a deadline tied to the proposal schedule?
- Should the proposal's ">10% OOD gain" target be restated before the defence (see
  `LITERATURE_REVIEW.md` §9, Paper 2)? Nothing published supports a 10% gain from invariance on
  drug data.
- `main` is **3 commits ahead of `origin/main`** (the literature review and the downloaded-papers
  bookkeeping, merged locally on 2026-12-09 at Hussen's request). The remote is SSH and the key is
  on the Mac, so push from there when convenient: `git push origin main`.
- Are the DAVIS/KIBA/BindingDB CSVs from Therapeutics Data Commons? If so, which version?
- ~~Should the folder be put under version control?~~ Done 2026-12-09: private GitHub repo
  `NatnaelTaddese/drug-target-interaction` (D-6). Raw data and paper PDFs are not in it.

## How to pick this up as a Claude session

Read `CLAUDE.md`, then this file, then the last entries of `handoff/PROGRESS_LOG.md`.
Before ending your session, update both this file and the log.
