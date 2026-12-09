# Reading list — papers not yet on disk

Compiled 2026-12-09. Every link was checked on that date. Bibliographic details for the
journal articles below were retrieved from **PubMed**; DOI links are given for each.

PDFs could not be downloaded automatically from this session (the sandbox network blocks
arxiv.org, pmc.ncbi.nlm.nih.gov and publisher sites). Where a free full text exists, the
link below points at it, so each one is a single click to save into the matching
`papers/0X_*` folder using the naming convention in `README.md`.

Priority: **P1** = read before writing more of Paper 1/2, **P2** = read during, **P3** = cite-only.

---

## A. Causal and invariant learning foundations → `papers/04_causal-invariant/`

This folder is empty and it is the project's biggest literature gap: the dissertation's
core claim is causal invariance, and the proposal cites these works ([6], [7], [40]) without
having them locally.

| P | Paper | Link | Why |
|---|-------|------|-----|
| P1 | Schölkopf B., Locatello F., Bauer S., Ke N.R., Kalchbrenner N., Goyal A., Bengio Y., "Toward Causal Representation Learning", *Proc. IEEE* 109(5), 2021 | https://arxiv.org/abs/2102.11107 | Proposal ref. [6]. The vocabulary (SCM, intervention, invariance, disentanglement) that Chapter 2 and Chapter 4 must use precisely. |
| P1 | Arjovsky M., Bottou L., Gulrajani I., Lopez-Paz D., "Invariant Risk Minimization", 2019 | https://arxiv.org/abs/1907.02893 | Proposal ref. [7]. The IRM penalty the method section promises; read the assumptions, not just the objective. |
| P1 | Krueger D. et al., "Out-of-Distribution Generalization via Risk Extrapolation (REx)", *ICML* 2021 | https://arxiv.org/abs/2003.00688 | V-REx is usually a stronger and more stable baseline than IRMv1; Paper 2 needs it as a comparison, not just IRM. |
| P1 | Ahuja K. et al., "Invariance Principle Meets Information Bottleneck for Out-of-Distribution Generalization", *NeurIPS* 2021 | https://arxiv.org/abs/2106.06607 | IB-IRM; explains when IRM alone provably fails. Protects Paper 2 from an easy reviewer objection. |
| P1 | Rosenfeld E., Ravikumar P., Risteski A., "The Risks of Invariant Risk Minimization", *ICLR* 2021 | search by title (arXiv / OpenReview) | The standard critique: IRM can need many environments to beat plain ERM. Decide the environment design with this in hand. |
| P2 | Gulrajani I., Lopez-Paz D., "In Search of Lost Domain Generalization" (DomainBed), *ICLR* 2021 | search by title (arXiv / OpenReview) | Shows tuned ERM matching most DG methods. Paper 2's robustness gains must be measured against a *tuned* ERM baseline. |
| P2 | Sagawa S., Koh P.W., Hashimoto T., Liang P., "Distributionally Robust Neural Networks for Group Shifts" (Group DRO), *ICLR* 2020 | search by title (arXiv / OpenReview) | The non-causal robustness baseline reviewers ask for alongside IRM. |

## B. Causal / invariant learning on graphs → `papers/04_causal-invariant/`

The bridge between the causal theory above and the GNN architecture of Chapter 3. These give
ready mechanisms for "causal masking" and "causal attention" the proposal describes in words.

| P | Paper | Link | Why |
|---|-------|------|-----|
| P1 | Wu Y.-X., Wang X., Zhang A., He X., Chua T.-S., "Discovering Invariant Rationales for Graph Neural Networks" (DIR), *ICLR* 2022 | https://arxiv.org/abs/2201.12872 | Causal rationale discovery on graphs — the clearest template for Paper 2's causal masking on molecular graphs. |
| P1 | Chen Y. et al., "Learning Causally Invariant Representations for Out-of-Distribution Generalization on Graphs" (CIGA), *NeurIPS* 2022 | https://arxiv.org/abs/2202.05441 | Formal SCM for graph OOD + contrastive invariance objective. Closest theory to the proposed framework. |
| P1 | Sui Y., Wang X., Wu J., Lin M., He X., Chua T.-S., "Causal Attention for Interpretable and Generalizable Graph Classification" (CAL), *KDD* 2022 | https://arxiv.org/abs/2112.15089 | Literally "causal attention" on graphs; cite it or risk looking unaware. |
| P2 | Miao S., Liu M., Li P., "Interpretable and Generalizable Graph Learning via Stochastic Attention Mechanism" (GSAT), *ICML* 2022 | https://arxiv.org/abs/2201.12987 | Subgraph information bottleneck; serves Paper 2 (invariance) and Paper 3 (attribution) at once. |
| P2 | Wu Q., Zhang H., Yan J., Wipf D., "Handling Distribution Shifts on Graphs: An Invariance Perspective" (EERM), *ICLR* 2022 | https://arxiv.org/abs/2202.02466 | Environment inference when environment labels are missing — the situation for DAVIS/KIBA/BindingDB. |
| P2 | Gui S., Li X., Wang L., Ji S., "GOOD: A Graph Out-of-Distribution Benchmark", *NeurIPS Datasets & Benchmarks* 2022 | https://arxiv.org/abs/2206.08452 | Split design, metrics and the covariate/concept shift distinction; borrow the protocol vocabulary. |

## C. Causal and OOD work specific to DTI/DTA → `papers/04_causal-invariant/`

| P | Paper | Link | Why |
|---|-------|------|-----|
| **P1** | Qiao G., Wang G., Li Y., "Causal enhanced drug-target interaction prediction based on graph generation and multi-source information fusion" (CE-DTI), *Bioinformatics* 40(10) btae570, 2024 | [DOI](https://doi.org/10.1093/bioinformatics/btae570) · free full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC11639159/ | **The nearest competitor to the whole dissertation**: causal/non-causal node separation plus causal-invariance contrastive learning for DTI, with multi-source fusion. Paper 2's contribution must be stated relative to this. |
| P1 | Ji Y. et al., "DrugOOD: OOD dataset curator and benchmark for AI-aided drug discovery", 2022 | https://arxiv.org/abs/2201.09637 | Ready-made, citable OOD splits (assay, scaffold, size, protein) with noise annotations for ligand–target binding. Could replace hand-made shifts in Paper 2. |
| P1 | Chung M. et al., "Beyond Random Splits: Evaluating Drug-Target Affinity Models Under Chemically and Biologically Motivated Distribution Shifts", 2026 | https://arxiv.org/abs/2610.03456 | 718,800 ChEMBL/BindingDB pairs, 12 architectures: model rankings *reverse* under dual drug+protein shift. Direct evidence for Paper 2's premise and a protocol to adopt. |
| P2 | Bai P., Miljković F., John B., Lu H., "Interpretable bilinear attention network with domain adaptation improves drug-target prediction" (DrugBAN), *Nature Machine Intelligence* 5, 126–136, 2023 | [DOI](https://doi.org/10.1038/s42256-022-00605-1) · preprint: https://arxiv.org/abs/2208.02194 | The reference point for interpretable attention + cross-domain DTI. Spans Papers 1–3. |

## D. Benchmarks and baselines → `papers/05_benchmarks-baselines/`

The three datasets in `data/raw/` have no dataset papers on disk, and the universal
baselines are missing too. Chapter 3's results table cannot be written without these.

| P | Paper | Link | Why |
|---|-------|------|-----|
| P1 | Davis M.I. et al., "Comprehensive analysis of kinase inhibitor selectivity", *Nat. Biotechnol.* 29, 1046–1051, 2011 | [DOI](https://doi.org/10.1038/nbt.1990) | The DAVIS dataset itself; needed to describe what Kd means here and how the assay was run (relevant to "protocol variation"). |
| P1 | Tang J. et al., "Making sense of large-scale kinase inhibitor bioactivity data sets: a comparative and integrative analysis", *J. Chem. Inf. Model.* 54(3), 735–743, 2014 | [DOI](https://doi.org/10.1021/ci400709d) | The KIBA score's definition and the integration of Ki/Kd/IC50 — i.e. exactly the protocol heterogeneity Paper 2 exploits as "environments". |
| P1 | Gilson M.K. et al., "BindingDB in 2015: a public database for medicinal chemistry, computational chemistry and systems pharmacology", *Nucleic Acids Res.* 44(D1), D1045–D1053, 2016 | [DOI](https://doi.org/10.1093/nar/gkv1072) · free full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC4702793/ | Provenance of `BindingDB_Kd.csv`, including assay-type caveats. |
| P1 | Öztürk H., Özgür A., Ozkirimli E., "DeepDTA: deep drug–target binding affinity prediction", *Bioinformatics* 34(17), i821–i829, 2018 | [DOI](https://doi.org/10.1093/bioinformatics/bty593) · free full text (CC BY-NC): https://pmc.ncbi.nlm.nih.gov/articles/PMC6129291/ | The baseline every DAVIS/KIBA table starts from, and the source of the standard splits. |
| P1 | Nguyen T. et al., "GraphDTA: predicting drug–target binding affinity with graph neural networks", *Bioinformatics* 37(8), 1140–1147, 2021 | [DOI](https://doi.org/10.1093/bioinformatics/btaa921) | Proposal ref. [3]; the molecular-graph baseline for the MPNN view in Chapter 3. |
| P2 | Huang K., Xiao C., Glass L.M., Sun J., "MolTrans: Molecular Interaction Transformer for drug–target interaction prediction", *Bioinformatics* 37(6), 830–836, 2021 | [DOI](https://doi.org/10.1093/bioinformatics/btaa880) · free full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC8098026/ | Substructure-level transformer baseline; standard comparison in the binary-DTI setting. |
| P1 | Huang K. et al., "DeepPurpose: a deep learning library for drug–target interaction prediction", *Bioinformatics* 36(22-23), 5545–5547, 2020 | [DOI](https://doi.org/10.1093/bioinformatics/btaa1005) · free full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC8016467/ | Proposal ref. [33]; the toolkit whose CSV format `data/raw/` appears to follow — use it for cheap, credible baselines. |
| P1 | Huang K. et al., "Therapeutics Data Commons: machine learning datasets and tasks for drug discovery and development", *NeurIPS Datasets & Benchmarks* 2021 | https://arxiv.org/abs/2102.09548 | The likely source of the dataset files and a standard way to cite splits and metrics. |
| P1 | Bernett J., Blumenthal D.B., Grimm D.G., Haselbeck F., Joeres R., Kalinina O.V., List M., "Guiding questions to avoid data leakage in biological machine learning applications", *Nat. Methods* 21, 1444–1453, 2024 | [DOI](https://doi.org/10.1038/s41592-024-02362-y) | A checklist for the split design in all three papers; cheap insurance against the leakage criticism the Ahmad review raises. |

## E. Reliability, calibration and attribution → `papers/06_reliability-calibration/`

For Paper 3 (Chapter 5), where there is currently nothing on disk at all.

| P | Paper | Link | Why |
|---|-------|------|-----|
| P1 | Guo C., Pleiss G., Sun Y., Weinberger K.Q., "On Calibration of Modern Neural Networks", *ICML* 2017 | https://arxiv.org/abs/1706.04599 | Temperature scaling, ECE/reliability diagrams — the proposal names this method; cite its source. |
| P1 | Angelopoulos A.N., Bates S., "A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification", 2021 | https://arxiv.org/abs/2107.07511 | The conformal prediction the proposal promises, including the exchangeability assumption that distribution shift breaks — a genuine tension in Chapter 5 worth addressing openly. |
| P1 | Hirschfeld L., Swanson K., Yang K., Barzilay R., Coley C.W., "Uncertainty Quantification Using Neural Networks for Molecular Property Prediction", *J. Chem. Inf. Model.* 60(8), 3770–3780, 2020 | [DOI](https://doi.org/10.1021/acs.jcim.0c00502) | Empirical comparison of UQ methods in exactly this data regime; tells you which to implement first. |
| P2 | Amini A., Schwarting W., Soleimany A., Rus D., "Deep Evidential Regression", *NeurIPS* 2020 | https://arxiv.org/abs/1910.02600 | Single-pass aleatoric/epistemic split — the cheapest way to deliver the proposal's "two kinds of uncertainty". |
| P2 | Sundararajan M., Taly A., Yan Q., "Axiomatic Attribution for Deep Networks" (Integrated Gradients), *ICML* 2017 | search by title (arXiv) | The attribution baseline that causal attribution must be compared against. |
| P2 | Ying R., Bourgeois D., You J., Zitnik M., Leskovec J., "GNNExplainer: Generating Explanations for Graph Neural Networks", *NeurIPS* 2019 | search by title (arXiv) | Graph attribution baseline for the Chapter 5 comparison. |

---

## Gaps worth closing next

1. **Nothing causal on disk.** Sections A–C are the priority; CE-DTI (C) first, because it is
   the closest published competitor to the dissertation's central claim.
2. **No dataset or baseline papers** for DAVIS, KIBA or BindingDB (section D) even though the
   CSVs are in `data/raw/`.
3. **Nothing for Paper 3.** Section E is the whole of Chapter 5's foundation.
4. **Proposal references [16]–[29] look unverifiable.** Entries such as "Zhu et al.,
   Environment-Aware Causal Learning ... 2026" and "Peng et al., Invariant Risk Minimization
   for OOD DTI Prediction, 2026" have no venue, no DOI and no match in PubMed or on the web.
   Before the proposal defence, each should either be replaced with a real citation (the
   papers above cover the same ground) or removed. This is the kind of thing an examiner checks.
