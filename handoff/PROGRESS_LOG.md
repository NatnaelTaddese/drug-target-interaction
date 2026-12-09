# Progress log

Newest entry at the top. Append, never rewrite history.

---

## 2026-12-09 — Confirmed: implementation starts from scratch
**Session:** Claude Code (same thread, follow-up)
**Found:** Hussen confirmed there is no existing code for this project anywhere — the codebase
will be written from scratch in `src/`. No framework, data loader or baseline exists yet, so
the first coding task is a data loader + split generator over `data/raw/`, then one reproduced
baseline, as set out in the next-steps list in HANDOFF.md.

---

## 2026-12-09 — Folder reorganisation, literature audit, handoff system
**Session:** Claude Code (remote, via the project thread "Organize research folder and handoff memory")
**Asked for:** organise the folder and documents, rename files for clarity, add relevant papers
that were missing, and create a handoff system for future agent sessions.

**Done**
- Read the proposal in full and used it to derive the structure below.
- Reorganised the folder: `documents/proposals` → `docs/proposal`,
  `documents/reference-papers` → `literature/papers/<topic>`, `datasets` → `data/raw`, and
  added `data/processed`, `data/splits`, `src`, `experiments`, `results`, `manuscripts/paper{1,2,3}_*`,
  `docs/notes`, `handoff`. 28 files moved/renamed; mapping in `FILE_RENAMES.csv`.
- Renamed every paper to `YYYY_FirstAuthor_ShortName_Venue.pdf`, identifying each PDF from its
  own metadata and first page (the opaque `r1.pdf`, `r2.pdf`, `r3.pdf` turned out to be three
  review articles, and `r2.pdf` is a second copy of the Ahmad et al. CSBJ review — moved to
  `literature/papers/_duplicates/`).
- Wrote `README.md`, `CLAUDE.md`, `literature/README.md`, `literature/papers/INVENTORY.md`
  (one row per PDF: what it is, its old name, why it matters, which paper it feeds),
  `data/README.md` (row counts, caveats, open provenance questions),
  `literature/READING_LIST.md` (32 missing papers, grouped, prioritised, links checked today),
  `literature/BIBLIOGRAPHY.bib` (47 entries, on-disk and to-get), and this handoff system.
- Journal metadata for the published articles was taken from PubMed; arXiv/conference IDs were
  each confirmed by a web search. Three entries whose IDs could not be confirmed are marked
  "search by title" in the reading list rather than given a possibly wrong link.

**Found, worth acting on**
- No causal/invariance paper was on disk, although causal invariance is the dissertation's
  core claim. CE-DTI (Qiao, Wang & Li, Bioinformatics 2024) already publishes causal
  separation + invariance for DTI and is the closest competitor; it is P1 in the reading list.
- The proposal's reference list contains entries that could not be verified anywhere
  (e.g. refs [16]–[29]: "Zhu et al., Environment-Aware Causal Learning …, 2026"; "Peng et al.,
  Invariant Risk Minimization for OOD DTI Prediction, 2026"). They should be replaced with
  real citations before the defence. Details at the end of `READING_LIST.md`.
- Dataset provenance and label semantics are undocumented; `data/README.md` lists what to check.
- `empty datasets/` and `documents/` directories remain because remote sessions cannot delete
  in this folder. They are empty and safe to remove by hand.

**Not done**
- No PDFs were downloaded: arxiv.org, PMC and publisher sites are blocked from this session's
  network, in the cloud container and on the device alike. The reading list links to a free
  full text wherever one exists, so each is one click to save.
- No code written, no experiments run.

---

## 2026-12-09 — Put the project on GitHub (private)
**Session:** Claude Code, local on the Mac
**Asked for:** set the project up on GitHub as a private repo so a colleague can join.

**Done**
- `git init -b main`; added `.gitignore` (raw/processed data, literature PDFs, checkpoints,
  `.DS_Store`, secrets) and `.gitkeep` in empty scaffold folders.
- Created private repo `NatnaelTaddese/drug-target-interaction` and pushed `main`.
- Added a "Getting started" section to `README.md`; updated `CLAUDE.md`, `data/README.md`,
  `handoff/HANDOFF.md`; recorded D-6 (supersedes D-3) in `handoff/DECISIONS.md`.

**Found**
- Git LFS is not installed, so large files were excluded rather than LFS-tracked.

**Not done / blocked**
- Colleague not yet invited (user will do it). Data CSVs and paper PDFs must reach the
  colleague out of band.

**Next**
- Invite the colleague; share `data/raw/` and the PDFs with them separately.

---

## 2026-12-09 — Branch protection attempted; PR workflow by convention
**Session:** Claude Code, local on the Mac
**Asked for:** block force pushes to `main` and require collaborators to use PRs.

**Done**
- Documented the branch + PR workflow in `README.md` and `CLAUDE.md`; recorded D-7.

**Found**
- GitHub returns 403 "Upgrade to GitHub Pro" for both rulesets and branch protection on this
  private repo (free account). User chose to keep it unprotected.

**Not done / blocked**
- No enforced protection on `main`.

**Next**
- If the account gets Pro, apply the ruleset described in D-7.

---

## 2026-12-09 — Downloaded 28 of the 32 reading-list papers
**Session:** Claude Code, local on the Mac
**Asked for:** fetch the papers on the literature reading lists so an agent can write a deep report from them.

**Done**
- Downloaded 28 PDFs into `literature/papers/04_causal-invariant/` (17),
  `05_benchmarks-baselines/` (5) and `06_reliability-calibration/` (6), named per
  `literature/README.md`. 23 are arXiv copies; 5 (CE-DTI, BindingDB 2015, DeepDTA, MolTrans,
  DeepPurpose) are the published versions from PMC's open-access set.
- Checked every file: valid PDF, plausible page count, expected title on page 1. All 23 arXiv
  IDs were checked against the arXiv API before download, including the 5 that the reading
  list gave as "search by title" (Rosenfeld, Gulrajani, Sagawa, Sundararajan, Ying).
- `literature/papers/INVENTORY.md`: rows for all 28 with source and "why it matters".
  `literature/BIBLIOGRAPHY.bib`: 5 missing entries added (now 52), section markers updated.
  `literature/READING_LIST.md`: cut to the 4 papers still missing. `literature/README.md`:
  dropped "04 is empty".

**Found**
- This Mac has network access to arXiv/OpenAlex, but `pmc.ncbi.nlm.nih.gov`, Europe PMC's
  PDF render and bioRxiv serve bot-check pages to curl. PMC open-access PDFs are reachable at
  `https://pmc-oa-opendata.s3.amazonaws.com/PMCxxxxxxx.1/PMCxxxxxxx.1.pdf` (NLM's official
  AWS open-data copy).
- Poppler (`pdftotext`/`pdfinfo`) is **not** installed on the Mac; the CLAUDE.md environment
  note describes the cloud box. Verification used `pypdf` in a throwaway venv.
- The inventory header said 22 PDFs before this session; the actual count was 21 (20 articles
  + 1 duplicate). Corrected: now 49 files, 48 distinct articles.
- The arXiv title of 2610.03456 (Chung et al.) carries a stray trailing "Copy"; the bib entry
  uses the clean title. Its arXiv comment says NeurIPS 2026 AI4DD workshop.

**Not done / blocked**
- 4 papers not fetched: Davis 2011 (*Nat. Biotechnol.*), Tang 2014 (KIBA, *JCIM*) and Bernett
  2024 (*Nat. Methods*) have no legal free copy; GraphDTA's bioRxiv preprint is free but
  bioRxiv blocked the scripted download. Links and target filenames are in `READING_LIST.md`.
- DrugBAN and Hirschfeld are preprint copies; the journal versions differ in layout and maybe
  wording, so check quotes against the published version before citing pages.

**Next**
- Save the 4 missing PDFs by hand (library or browser).
- Run the deep literature report over `papers/04`–`06`, starting with CE-DTI.


## 2026-12-09 — Literature review report over all 48 papers
**Session:** Claude Code (cloud session, project thread "Write literature review report"), working
in `/Users/nat/Dev/drug-target-interaction` over the device connection.
**Asked for:** go through the reading list and the PDFs on disk and produce a reference report we
can both come back to.

**Done**
- Wrote `literature/LITERATURE_REVIEW.md` (~14,000 words, 11 sections). Per-paper entries for all
  48 articles — method, views / causal mechanism, datasets and split protocol, key results, read
  depth, and what it means for this dissertation — then §8 synthesis (established findings,
  standard baseline sets, the protocol vocabulary and one canonical split suite), §9 gaps per
  paper, §10 reading order, §11 corrections.
- Extracted text from every PDF with `pdftotext -layout` and quoted numbers from the papers' own
  tables. Read depth is stated per paper and is not uniform: CE-DTI in full; DrugBAN, CIGA,
  DrugOOD, Chung, GOOD and the on-disk DTI papers from their PDFs including results tables; the
  invariance-theory and Paper-3 papers at abstract + headline-claim level.
- Updated `handoff/HANDOFF.md`: the review is listed under "where the project stands", step 3 now
  includes the protein-cluster split and AUPRC-first reporting, step 6 now warns about DrugOOD's
  negative result, and two new open questions for Hussen.

**Found**
- The 28 reading-list PDFs landed in `papers/04`–`06` at 06:59 today, mid-review, so the report
  covers them from the actual PDFs rather than from abstracts. Thank you.
- **DrugBAN goes from AUROC 0.960 in-domain on BindingDB to 0.575 under its own clustering-based
  cross-domain split**; CDAN recovers ~3 points. That is the clearest motivation number in the
  literature for Paper 2, and it is in a *Nature Machine Intelligence* paper.
- **On DrugOOD, invariance buys about one AUC point.** CIGA's Table 2 (LBAP core-IC50):
  ERM 71.79 / 68.85 / 66.70 (assay / scaffold / size), IRM 72.12 / 68.69 / 66.54, V-REx 72.05 /
  68.92 / 66.33, CIGAv2 73.17 / 69.70 / 67.78, **IID oracle 85.56 / 84.71 / 85.83**; DIR is *below*
  ERM. DrugOOD's own benchmark and DomainBed agree. The proposal's ">10% OOD gain" is not supported
  by anything published on drug data and should be restated (review §9).
- **Paper 2's claim can be stated narrowly and defended:** invariant graph learning has been applied
  to ligand-based affinity (DrugOOD LBAP, molecules only) and to DTI over association networks
  (CE-DTI) — never to drug–target pairs with an explicit protein view and named environments.
  CE-DTI's causal term is worth ~2% in its own ablation versus ~6% for its fusion, and EEG-DTI
  beats it on AUROC in both of its cold-start cells.
- **Target shift, not chemical shift, is what breaks DTA models** (Chung et al.: RMSE 0.95 under
  scaffold/fingerprint shift vs 1.30–1.32 under protein and dual shift, with architecture rankings
  reversing, Kendall τ = −0.55). A protein-cluster split was missing from our plan.
- **Paper 3's shelf is empty in a useful way:** no DTI paper in this collection reports ECE or
  conformal coverage, and none reports either under distribution shift.
- Smaller things: FusionDTI's in-domain / cross-domain table captions contradict its own prose
  (quote the prose); every one of the 52 citation keys used in the review resolves in
  `BIBLIOGRAPHY.bib`, and no bibliography entry is orphaned.

**Committed**
- Hussen asked for it to be committed and merged, so file deletion was enabled for this session
  (git needs to create and remove `.git/*.lock`) and the work went onto branch
  `literature-review` as two commits — `e07c6a0` (the 28 downloaded papers: INVENTORY,
  READING_LIST, BIBLIOGRAPHY, DECISIONS) and `ae04e21` (LITERATURE_REVIEW.md, HANDOFF,
  PROGRESS_LOG) — then merged into `main` with `--no-ff` (merge `a9fa126`).
- **Nothing was pushed.** `main` is 3 commits ahead of `origin/main`. The remote is SSH and the
  key lives on the Mac, so push from there: `git push origin main`.

**Not done / blocked**
- Data loader and split code were deliberately left out of scope for this session.

**Next**
- Answer the five open questions in `data/README.md` — in particular whether `data/raw/` is a TDC
  export (TDC is now on disk and ships named split functions).
- Then build the split suite in `literature/LITERATURE_REVIEW.md` §8.3 as index files in
  `data/splits/`, reusing PCIM-DTA's released split files where possible.

---

## Template for the next entry

```
## YYYY-MM-DD — <short title>
**Session:** <who/where>
**Asked for:** <the request in one line>

**Done**
- <what changed, with file paths>

**Found**
- <anything surprising that a later session would want to know>

**Not done / blocked**
- <what was left, and why>

**Next**
- <the one or two things that should happen next>
```
