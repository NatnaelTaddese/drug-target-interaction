# HANDOFF — read this first

Last updated: **2026-12-09** by a Claude Code session (folder organisation + literature pass).

## Where the project stands

- The **proposal is written and approved in substance** (`docs/proposal/`), and it defines
  three papers / three research questions. Supervisor's审核意见 field in the proposal PDF is
  still blank ("未审"), so the formal sign-off may still be pending — worth confirming.
- **Literature**: 21 distinct papers on disk, strong on multi-view fusion, graph models and
  cold-start/domain generalisation. **Zero papers on causal or invariant learning**, zero
  benchmark/baseline papers, zero on calibration or uncertainty. That is the main gap and
  `literature/READING_LIST.md` lists 32 specific papers with links to close it.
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
2. **Read CE-DTI** (Qiao, Wang & Li, *Bioinformatics* 2024, btae570 — free full text linked in
   the reading list). It already does causal/non-causal separation with invariance for DTI, so
   Paper 2's novelty has to be stated against it. Then DrugOOD and "Beyond Random Splits".
3. **Fix the split protocol before modelling.** Adopt PCIM-DTA's five settings (Warm,
   Cold-drug, Cold-target, Cold-both, Scaffold-drug — the paper is on disk) plus cross-dataset
   transfer, save them as index files in `data/splits/`, and use the same splits for all three
   papers so the numbers are comparable across the dissertation.
4. **Reproduce one baseline end to end** (DeepDTA or GraphDTA via DeepPurpose) on your splits,
   and store the metrics in `results/`. A reproduced baseline is what makes Paper 1's claims
   checkable; without it every later number is unanchored.
5. **Then build Paper 1's architecture** view by view (molecular-graph view → protein-sequence
   view → higher-order graph view → adaptive fusion), with an ablation per view, since
   "adaptive fusion beats fixed fusion" is the paper's whole claim.
6. **Define "environment" explicitly for Paper 2** before implementing IRM/REx. Candidates:
   dataset of origin, assay/protocol type, affinity range, scaffold cluster, target family.
   The choice of environment is the single biggest determinant of whether invariance helps,
   and the IRM critiques in the reading list (Rosenfeld, Ahuja) say why.
7. **Decide and write down the Paper 1 delta over MINDG.** MINDG (on disk, co-authored by the
   supervisor) already combines sequence features, higher-order graph attention and multi-view
   adaptive integration. Paper 1 needs a sharper difference than "more views".

## Open questions for Hussen

- Which journal is Paper 1 targeted at, and is there a deadline tied to the proposal schedule?
- Are the DAVIS/KIBA/BindingDB CSVs from Therapeutics Data Commons? If so, which version?
- ~~Should the folder be put under version control?~~ Done 2026-12-09: private GitHub repo
  `NatnaelTaddese/drug-target-interaction` (D-6). Raw data and paper PDFs are not in it.

## How to pick this up as a Claude session

Read `CLAUDE.md`, then this file, then the last entries of `handoff/PROGRESS_LOG.md`.
Before ending your session, update both this file and the log.
