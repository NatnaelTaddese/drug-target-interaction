# Decision record

One entry per decision a later session could not infer from the files. Newest at the bottom.

## D-1 — Folder layout organised by role, literature organised by topic (2026-12-09)
**Decision.** Top level splits by role (`docs`, `literature`, `data`, `src`, `experiments`,
`results`, `manuscripts`, `handoff`); papers are filed by research theme
(`00_reviews`, `01_multiview-fusion`, `02_graph-structure`, `03_generalization-coldstart`,
`04_causal-invariant`, `05_benchmarks-baselines`, `06_reliability-calibration`).
**Why.** The theme folders map onto the proposal's three papers, so "what do I cite in
Chapter 4" becomes a directory listing. Alternatives considered: one flat `papers/` folder
(no signal), or folders per chapter (many papers serve two chapters).
**Reversible?** Yes — `FILE_RENAMES.csv` has the full old→new mapping.

## D-2 — File naming `YYYY_FirstAuthor_ShortName_Venue.pdf` (2026-12-09)
**Decision.** Papers are renamed to that pattern; the original names are preserved in
`FILE_RENAMES.csv` and in `literature/papers/INVENTORY.md`.
**Why.** The old names mixed acronyms (`MINDG.pdf`), opaque labels (`r1.pdf`) and truncated
titles, and sorted meaninglessly. Year-first sorting shows the state of the art at a glance,
and the venue makes the quality of a citation visible without opening the file.

## D-3 — The folder was **not** put under git (2026-12-09)
**Decision.** No `git init`.
**Why.** Two reasons. (a) `data/raw/` is ~200 MB of CSV; committing it without Git LFS would
be a mistake that is awkward to undo. (b) File deletion is disabled for remote sessions in
this folder, and git needs to delete its own lock files — so `git commit`, `pull` and `stash`
would leave `.git/*.lock` files behind and wedge later git commands.
**If you want version control:** have the user grant delete permission for the folder (or run
git locally in a terminal), add a `.gitignore` with `data/raw/`, `data/processed/`, `*.pdf`,
`.DS_Store`, and consider Git LFS for anything large that must be tracked.

## D-4 — Duplicates are moved, never deleted (2026-12-09)
**Decision.** The second copy of the Ahmad et al. review went to `literature/papers/_duplicates/`.
**Why.** Deletion is irreversible here (no Trash from a remote session) and the two files are
byte-different, so a quiet delete could lose an annotated copy.

## D-5 — Unverifiable references are flagged, not reused (2026-12-09)
**Decision.** Reading list and bibliography carry only references with a DOI, an arXiv ID or a
confirmed venue. Where an ID could not be confirmed, the entry says "search by title" instead
of guessing a link. The proposal's unverifiable references are listed as an issue to fix
rather than copied forward.
**Why.** A fabricated or wrong citation in a dissertation is expensive to discover late.

## D-6 — Put under git + private GitHub repo; data and paper PDFs stay out (2026-12-09)
**Decision.** Supersedes D-3. The folder is a git repo (branch `main`) pushed to the private
GitHub repo `NatnaelTaddese/drug-target-interaction`, so a colleague can join. `.gitignore`
excludes `data/raw/*`, `data/processed/*`, `literature/papers/**/*.pdf`, model checkpoints,
`.DS_Store` and secrets. The proposal PDF (`docs/proposal/`, ~450 KB) *is* tracked.
**Why.** Requested by the user to make collaboration easier. The 200 MB of CSVs would bloat
history permanently (no Git LFS installed); the literature PDFs are publishers' copyrighted
files and are described instead by `INVENTORY.md` + `BIBLIOGRAPHY.bib`. Empty scaffold folders
carry a `.gitkeep` so the layout survives a clone. The git-lock concern in D-3 applied to
remote sessions only; this was set up from a local session on the Mac.
**Consequence.** A fresh clone has no data and no papers: they must be shared out of band
(see "Getting started" in `README.md`).

## D-7 — `main` is protected by convention only (2026-12-09)
**Decision.** Collaborators work on branches and merge through pull requests; nobody pushes
or force-pushes to `main`. Written into `README.md` ("Getting started") and `CLAUDE.md`.
**Why.** The user wanted force pushes blocked and PRs required, but GitHub rejects both
rulesets and branch protection on private repos for free accounts ("Upgrade to GitHub Pro"),
and personal-account collaborators always get write access. The user chose to stay on the
free plan. If the account is upgraded to Pro later, add a ruleset on `main`: block force
push and deletion, require a PR with 1 approval, repository admin as bypass actor.

## D-8 — Open-access copies for the reading list; arXiv copies named `_arXiv` (2026-12-09)
**Decision.** Reading-list PDFs are fetched only from legal open-access sources: arXiv,
PubMed Central's open-access set, or bioRxiv. A paper with no such copy is left in
`READING_LIST.md` for the user to get through the library. When the file on disk is an arXiv
copy of a conference or journal paper, it is named with year = arXiv-ID year and venue =
`arXiv` (as the existing `2024_Meng_FusionDTI_arXiv.pdf` is). The real venue goes in
`BIBLIOGRAPHY.bib` and in the "Source" column of `INVENTORY.md`.
**Why.** The filename should describe the file actually on disk, so nobody quotes page numbers
from a preprint as if it were the journal version. The bibliography is what gets cited.
**How.** PMC PDFs come from `https://pmc-oa-opendata.s3.amazonaws.com/<PMCID>.1/<PMCID>.1.pdf`,
because the PMC website and Europe PMC return bot-check pages to scripts.
