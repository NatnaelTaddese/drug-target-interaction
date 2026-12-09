# Literature folder conventions

## File naming

`YYYY_FirstAuthor_ShortName_Venue.pdf`

Examples: `2024_Yang_MINDG_Bioinformatics.pdf`, `2026_Dun_LaPro-DTA_arXiv.pdf`.

- `YYYY` = publication year of the version on disk (journal year, or arXiv year for preprints).
- `ShortName` = the method's own acronym when it has one, otherwise a 3–5 word slug.
- `Venue` = short journal/conference name (`Bioinformatics`, `BriefBioinform`, `JCIM`,
  `PatternRecog`, `AAAI`, `arXiv`, `CSBJ`, `ESWA`, `AdvSci`, `MolDivers`, `FrontBioinform`,
  `BMCBioinf`, `BiotechAdv`).

## Folders

- `papers/00_reviews` — surveys. Start here when writing Chapter 2.
- `papers/01_multiview-fusion` — multi-view / multimodal models and fusion mechanisms (Paper 1).
- `papers/02_graph-structure` — graph-, hypergraph- and 3D-structure-centric models (Paper 1).
- `papers/03_generalization-coldstart` — domain generalisation, domain adaptation, cold start,
  distribution shift (Paper 2).
- `papers/04_causal-invariant` — causal representation learning, invariance, causal attention
  (Paper 2). Currently empty: the candidates are listed in `READING_LIST.md`.
- `papers/05_benchmarks-baselines` — benchmark datasets and the baselines everyone compares to.
- `papers/06_reliability-calibration` — uncertainty, calibration, conformal prediction,
  attribution and interpretability (Paper 3).
- `papers/_duplicates` — second copies of the same article, kept so nothing is lost.

## Rules

1. Every PDF added gets a row in `papers/INVENTORY.md` and an entry in `BIBLIOGRAPHY.bib`.
2. Papers read but not stored as PDFs live in `READING_LIST.md` with a link.
3. One article, one PDF. If a duplicate appears, move it to `_duplicates/` rather than
   deleting it.
