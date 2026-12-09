# Reading list — papers not yet on disk

First compiled 2026-12-09 (32 papers). Second pass the same day, run from the user's Mac, which
has network access: **28 of the 32 are now in `papers/04`–`06`** and listed in
`papers/INVENTORY.md`, with each "why it matters" note moved there. Only the four below are left.

## Still to get → `papers/05_benchmarks-baselines/`

None of these has a legal free full text (checked against OpenAlex, arXiv and bioRxiv on
2026-12-09). Get them through the NJUST library, or ask the authors. Save under the filename given.

| P | Paper | Link | Save as | Why |
|---|-------|------|---------|-----|
| P1 | Davis M.I. et al., "Comprehensive analysis of kinase inhibitor selectivity", *Nat. Biotechnol.* 29, 1046–1051, 2011 | [DOI](https://doi.org/10.1038/nbt.1990) | `2011_Davis_Kinase-inhibitor-selectivity_NatBiotechnol.pdf` | The DAVIS dataset itself: what Kd means here and how the assay was run (relevant to "protocol variation"). |
| P1 | Tang J. et al., "Making sense of large-scale kinase inhibitor bioactivity data sets: a comparative and integrative analysis", *J. Chem. Inf. Model.* 54(3), 735–743, 2014 | [DOI](https://doi.org/10.1021/ci400709d) | `2014_Tang_KIBA_JCIM.pdf` | Definition of the KIBA score and the Ki/Kd/IC50 integration, i.e. exactly the protocol heterogeneity Paper 2 treats as "environments". |
| P1 | Nguyen T. et al., "GraphDTA: predicting drug–target binding affinity with graph neural networks", *Bioinformatics* 37(8), 1140–1147, 2021 | [DOI](https://doi.org/10.1093/bioinformatics/btaa921) · free preprint (v8, 2020-10-02): https://www.biorxiv.org/content/10.1101/684662v8.full.pdf | `2020_Nguyen_GraphDTA_bioRxiv.pdf` (preprint) | Proposal ref. [3]; the molecular-graph baseline for the MPNN view. The bioRxiv preprint is free, but bioRxiv's bot check blocked the scripted download: open the link in a browser and save it. |
| P1 | Bernett J. et al., "Guiding questions to avoid data leakage in biological machine learning applications", *Nat. Methods* 21, 1444–1453, 2024 | [DOI](https://doi.org/10.1038/s41592-024-02362-y) | `2024_Bernett_Data-leakage-guiding-questions_NatMethods.pdf` | Leakage checklist for the split design of all three papers. |

---

## Gaps worth closing next

1. ~~Nothing causal on disk.~~ Closed 2026-12-09: 17 causal/invariant/OOD papers in `papers/04_causal-invariant/`.
   Read CE-DTI (`2024_Qiao_CE-DTI_Bioinformatics.pdf`) first: it is the closest published
   competitor to the dissertation's central claim.
2. **Dataset papers for DAVIS and KIBA** are the remaining hole in `papers/05` (table above).
   BindingDB, DeepDTA, MolTrans, DeepPurpose and TDC are on disk.
3. ~~Nothing for Paper 3.~~ Closed 2026-12-09: 6 papers in `papers/06_reliability-calibration/`.
4. **Proposal references [16]–[29] look unverifiable.** Entries such as "Zhu et al.,
   Environment-Aware Causal Learning ... 2026" and "Peng et al., Invariant Risk Minimization
   for OOD DTI Prediction, 2026" have no venue, no DOI and no match in PubMed or on the web.
   Before the proposal defence, each should either be replaced with a real citation (the
   papers above cover the same ground) or removed. This is the kind of thing an examiner checks.
