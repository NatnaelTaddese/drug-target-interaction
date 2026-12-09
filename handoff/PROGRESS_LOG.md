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
