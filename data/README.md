# Datasets

All three benchmarks are the standard DTI/DTA benchmarks named in the proposal.
Each comes in two variants: a regression file (`Y` = affinity label) and a binary
file (`Label` = 0/1 interaction). Columns in every file:
`Drug_ID, Drug (SMILES), Target_ID, Target (amino-acid sequence), Y|Label`.

| File | Rows (incl. header) | Size | Label column |
|------|--------------------|------|--------------|
| `raw/DAVIS.csv` | 25,773 | 21 MB | `Y` (Kd, nM) |
| `raw/DAVIS_binary.csv` | 25,773 | 21 MB | `Label` (0/1) |
| `raw/KIBA.csv` | 47,857 | 38 MB | `Y` (KIBA score) |
| `raw/KIBA_binary.csv` | 47,858 | 38 MB | `Label` (0/1) |
| `raw/BindingDB_Kd.csv` | 52,275 | 41 MB | `Y` (Kd) |
| `raw/BindingDB_Kd_binary.csv` | 52,275 | 41 MB | `Label` (0/1) |

Row counts were measured with `wc -l` on 2026-12-09.

## Open questions about provenance (please fill in)

- The column layout matches exports from Therapeutics Data Commons / DeepPurpose
  (`Drug_ID, Drug, Target_ID, Target, Y`), but the exact source, version and date of
  download are not recorded anywhere in the folder. **Record them here.**
- `DAVIS.csv` has 25,772 data rows, which equals 68 drugs × 379 targets — consistent with
  the usual full DAVIS matrix. Worth confirming the drug/target counts directly.
- `KIBA_binary.csv` has one more line than `KIBA.csv`. Most likely a trailing-newline
  difference rather than an extra pair, but check before trusting paired row indices
  across the two files.
- Whether `Y` in `DAVIS.csv` is raw Kd or already pKd/-log10(Kd/1e9) needs checking before
  any loss function is written; the first row shows `0.46` for BindingDB_Kd, which looks
  like a transformed value rather than nanomolar Kd.
- The binarisation threshold used for the `_binary` files is unknown. The literature
  convention is pKd ≥ 7 for DAVIS and KIBA score ≥ 12.1 for KIBA; verify rather than assume.

## Conventions

- Treat `raw/` as read-only. Anything derived goes to `processed/`, and the script that
  produces it goes in `src/`.
- Splits (random, cold-drug, cold-target, cold-both, scaffold, cross-dataset) get saved as
  index files in `splits/` with a fixed seed, so results can be reproduced and compared
  across papers 1–3.
- These files total ~200 MB and are **git-ignored** (`.gitignore`, D-6 in
  `handoff/DECISIONS.md`). Collaborators get them out of band and drop them into `raw/`.
