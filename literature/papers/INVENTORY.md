# Paper inventory

49 PDFs on disk (48 distinct articles + 1 duplicate).

- Sections 00–03: 20 articles + 1 duplicate present before the 2026-12-09 reorganisation
  (the earlier header said 22/21; a recount on 2026-12-09 found 21 files). "Old name" is the
  filename as it was in `documents/reference-papers/`.
- Sections 04–06: 28 PDFs downloaded on 2026-12-09 (second pass) from the open-access links in
  `../READING_LIST.md`. "Source" says which copy is on disk. arXiv copies are the latest arXiv
  version; for a conference paper this is usually the camera-ready text, but cite the venue
  (see `../BIBLIOGRAPHY.bib`). Each file was checked: valid PDF, plausible page count, title on
  page 1. PMC copies come from NLM's PMC Open Access dataset (`pmc-oa-opendata` on AWS).

## 00_reviews

| File | Article | Old name | Why it matters |
|------|---------|----------|----------------|
| `2026_Wang_Unified-survey-DTI-DTA_BiotechAdv.pdf` | Wang Y. et al., "A unified survey on drug-target interaction and binding affinity prediction: models, representations, and challenges", *Biotechnology Advances* 88 (2026) 108843 | `r1.pdf` | Most recent broad survey; use for the Chapter 2 taxonomy of representations. |
| `2026_Ahmad_ML-for-DTI-comprehensive-review_CSBJ.pdf` | Ahmad B., Ouahada K., Hamam H., "Machine learning for drug-target interaction prediction: a comprehensive review of models, challenges, and computational strategies", *Comput. Struct. Biotechnol. J.* 31 (2026) 316–345 | `Machine learning for drug-target interaction prediction- A comprehensive review...pdf` | Explicitly covers data splits, leakage risk and robust metrics — the evaluation backbone for Papers 1–2. Reference [31] in the proposal. |
| `2026_Panahandeh_NN-based-DTI-review_MolDivers.pdf` | Panahandeh F., Mansouri N., "A comprehensive review of neural network-based approaches for drug–target interaction prediction", *Molecular Diversity* 30 (2026) 1647–1694 | `r3.pdf` | CNN/GNN/Transformer comparison across benchmarks; useful for baseline selection. |

## 01_multiview-fusion

| File | Article | Old name | Why it matters |
|------|---------|----------|----------------|
| `2024_Yang_MINDG_Bioinformatics.pdf` | Yang H., Chen Y., Zuo Y., Deng Z., Pan X., Shen H.-B., Choi K.-S., **Yu D.-J.**, "MINDG: a drug–target interaction prediction method based on an integrated learning algorithm", *Bioinformatics* 40(4) btae147 (2024) | `MINDG.pdf` | The closest prior work and the proposal's anchor (ref. [8]/[17]): mixed deep network for sequences + higher-order graph attention + multi-view adaptive integrated decision. Co-authored by the supervisor, so Paper 1 has to state clearly what it adds over MINDG. |
| `2025_Yang_HMBVIP_JCIM.pdf` | Yang H. et al., "HMBVIP: hierarchical multi-bio-view intelligent prediction networks for DTI", *J. Chem. Inf. Model.* 65 (2025) 8871–8888 | `HMBVIP.pdf` | Hierarchical multi-view design; direct competitor for Paper 1's architecture claim. |
| `2024_Chen_MFA-DTI_Methods.pdf` | Chen S., Li M., Semenov I., "MFA-DTI: DTI prediction based on multi-feature fusion adopted framework", *Methods* 224 (2024) 79–92 | `MFA-DTI.pdf` | Heterogeneous-network multi-feature fusion baseline. |
| `2024_Zhao_MSI-DTI_BriefBioinform.pdf` | Zhao W. et al., "MSI-DTI: multi-source information and multi-head self-attention", *Brief. Bioinform.* 25(3) bbae238 (2024) | `MSI-DTI.pdf` | Knowledge-graph + biometric feature fusion; its sparsity/cold-start framing is relevant to Paper 2. |
| `2024_Meng_FusionDTI_arXiv.pdf` | Meng Z., Meng Z., Yuan K., Ounis I., "FusionDTI: fine-grained binding discovery with token-level fusion", arXiv:2406.01651 (v4, Sep 2025) | `FusionDTI.pdf` | Token-level (atom↔residue) fusion — the fine-grained end of the fusion spectrum, and a natural interpretability baseline for Paper 3. |
| `2026_Yun_TriDTI_BriefBioinform.pdf` | Yun G.-H., Park J.-H., Cho Y.-R., "TriDTI: tri-modal representation learning with cross-modal alignment", *Brief. Bioinform.* 27 bbag034 (2026) | `TriDTI.pdf` | Three modalities per entity (structural/sequential/relational) + contrastive alignment; strongest "more views" competitor, evaluated on three cold-start scenarios. |
| `2026_Ji_LDM-DTI_ESWA.pdf` | Ji Y. et al., "LDM-DTI: pretrained language models + geometric graph networks for interpretable DTI", *Expert Syst. Appl.* 313 (2026) 131485 | `LDM-DTI.pdf` | Multimodal + interpretability; overlaps Papers 1 and 3. |
| `2026_Chen_DualPG-DTA_AdvSci.pdf` | Chen Y. et al., "DualPG-DTA: LLM-powered GNN framework for drug-target affinity, with CDK9 inhibitor discovery", *Advanced Science* 13 (2026) e13099 | `DualPG-DTA.pdf` | Shows the wet-lab validation path a Paper-3 case study could imitate. |
| `2026_Zhang_Contrastive-structure-function-DTI_BMCBioinf.pdf` | Zhang Y. et al., "Contrastive learning in both structure and function spaces improves DTI prediction", *BMC Bioinformatics* 27:55 (2026) | `Contrastive learning in both structure  and Function space.pdf` | Structure/function contrastive views — a cheap way to define "environments" for invariance training. |

## 02_graph-structure

| File | Article | Old name | Why it matters |
|------|---------|----------|----------------|
| `2025_Yu_GS-DTI_Bioinformatics.pdf` | Yu Q., Zhou C., Jiang J., Shi X., Li Y., "GS-DTI: graph-structure-aware framework leveraging LLMs", *Bioinformatics* 41(8) btaf445 (2025) | `GS-DTI.pdf` | Molecular graph transformer + protein LM + predicted 3D structure, with cross-domain and cold-start tests and binding-pocket interpretability — overlaps all three papers. Code: github.com/purvavideha/GSDTI. |
| `2024_Sun_iNGNN-DTI_Bioinformatics.pdf` | Sun Y., Li Y.Y., Leung C.K., Hu P., "iNGNN-DTI: interpretable nested GNN with pre-trained molecule and protein models", *Bioinformatics* 40(3) btae135 (2024) | `iNGNN-DTI.pdf` | Nested GNN over AlphaFold2 target graphs + cross-attention weights for interpretation; the "higher-order structure" reference point. |
| `2025_Li_HCAF-DTA_arXiv.pdf` | Li J., Yao L., "HCAF-DTA: cross-attention fused hypergraph neural networks", arXiv:2504.02014 (2025) | `HCAF-DTA.pdf` | Hypergraph substructure modelling — an alternative to multi-hop attention for higher-order relations. |

## 03_generalization-coldstart

| File | Article | Old name | Why it matters |
|------|---------|----------|----------------|
| `2025_Hua_MMDG-DTI_PatternRecog.pdf` | Hua Y., Feng Z., Song X., Wu X.-J., Kittler J., "MMDG-DTI: multimodal feature fusion and domain generalization", *Pattern Recognition* 157 (2025) 110887 | `MMDG-DTI 2025.pdf` | The main non-causal domain-generalisation competitor for Paper 2 (proposal ref. [39]). Code and data links inside the PDF. |
| `2024_Xie_MlanDTI_AAAI.pdf` | Xie Z., Tu S., Xu L., "Multilevel attention network with semi-supervised domain adaptation for drug-target prediction", *AAAI-24* | `Multilevel Attention Network with Semi-supervised Domain Adaptation for.pdf` | Semi-supervised domain adaptation baseline; contrast "adaptation to a known target domain" with "invariance without seeing it". |
| `2026_Dun_LaPro-DTA_arXiv.pdf` | Dun Z. et al., "LaPro-DTA: latent dual-view drug representations and salient protein features for generalizable DTA", arXiv:2603.14792 (2026) | `LaPro-DTA.pdf` | Attributes cold-start failure to overfitting training instances — same diagnosis as the proposal, different cure. |
| `2026_Guo_LNMGAT_FrontBioinform.pdf` | Guo S., Liu W., Zou J., Ban T., Dong G., "LNMGAT: Laplacian-regularised pseudo-negative mining graph attention network for robust DTI under multi-scenario cold start", *Front. Bioinform.* 6:1882476 (2026) | `LNMGAT.pdf` | Negative-sampling bias is one of the dataset artifacts Paper 2 claims to be robust to; this paper tackles it head-on. |
| `2026_Zhou_PCIM-DTA_Bioinformatics.pdf` | Zhou Z., Chen M., Zhou W., Xiao Q., "PCIM-DTA: pairwise conditional interaction modeling under cold-start", *Bioinformatics* 42(9) btag646 (2026) | `PCIM-DTA.pdf` | Defines the five-setting protocol (Warm, Cold-drug, Cold-target, Cold-both, Scaffold-drug) on Davis and BindingDB-Kd — adopt this protocol so Paper 2's numbers are directly comparable. Code: github.com/1322469934/PCIM-DTA. |

## 04_causal-invariant

| File | Article | Source | Why it matters |
|------|---------|--------|----------------|
| `2021_Schoelkopf_Causal-representation-learning_arXiv.pdf` | Schölkopf B. et al., "Toward Causal Representation Learning", *Proc. IEEE* 109(5) (2021) 612–634 | arXiv:2102.11107 | Proposal ref. [6]. The vocabulary (SCM, intervention, invariance, disentanglement) Chapters 2 and 4 must use precisely. |
| `2019_Arjovsky_IRM_arXiv.pdf` | Arjovsky M., Bottou L., Gulrajani I., Lopez-Paz D., "Invariant Risk Minimization" (2019) | arXiv:1907.02893 | Proposal ref. [7]. The IRM penalty the method section promises; read the assumptions, not just the objective. |
| `2020_Krueger_REx_arXiv.pdf` | Krueger D. et al., "Out-of-Distribution Generalization via Risk Extrapolation (REx)", *ICML* 2021 | arXiv:2003.00688 | V-REx is usually a stronger, more stable baseline than IRMv1; Paper 2 needs it as a comparison. |
| `2021_Ahuja_IB-IRM_arXiv.pdf` | Ahuja K. et al., "Invariance Principle Meets Information Bottleneck for OOD Generalization", *NeurIPS* 2021 | arXiv:2106.06607 | IB-IRM; explains when IRM alone provably fails. |
| `2020_Rosenfeld_Risks-of-IRM_arXiv.pdf` | Rosenfeld E., Ravikumar P., Risteski A., "The Risks of Invariant Risk Minimization", *ICLR* 2021 | arXiv:2010.05761 (ICLR camera-ready) | Standard critique: IRM may need many environments to beat ERM. Decide the environment design with this in hand. |
| `2020_Gulrajani_DomainBed_arXiv.pdf` | Gulrajani I., Lopez-Paz D., "In Search of Lost Domain Generalization" (DomainBed), *ICLR* 2021 | arXiv:2007.01434 | Tuned ERM matches most DG methods: Paper 2's gains must be measured against a tuned ERM baseline. |
| `2019_Sagawa_GroupDRO_arXiv.pdf` | Sagawa S., Koh P.W., Hashimoto T.B., Liang P., "Distributionally Robust Neural Networks for Group Shifts" (Group DRO), *ICLR* 2020 | arXiv:1911.08731 | The non-causal robustness baseline reviewers ask for alongside IRM. |
| `2022_Wu_DIR_arXiv.pdf` | Wu Y.-X., Wang X., Zhang A., He X., Chua T.-S., "Discovering Invariant Rationales for Graph Neural Networks" (DIR), *ICLR* 2022 | arXiv:2201.12872 | Causal rationale discovery on graphs — the clearest template for causal masking on molecular graphs. |
| `2022_Chen_CIGA_arXiv.pdf` | Chen Y. et al., "Learning Causally Invariant Representations for OOD Generalization on Graphs" (CIGA), *NeurIPS* 2022 | arXiv:2202.05441 | Formal SCM for graph OOD + contrastive invariance objective; closest theory to the proposed framework. |
| `2021_Sui_CAL_arXiv.pdf` | Sui Y. et al., "Causal Attention for Interpretable and Generalizable Graph Classification" (CAL), *KDD* 2022 | arXiv:2112.15089 | Literally "causal attention" on graphs; must be cited. |
| `2022_Miao_GSAT_arXiv.pdf` | Miao S., Liu M., Li P., "Interpretable and Generalizable Graph Learning via Stochastic Attention Mechanism" (GSAT), *ICML* 2022 | arXiv:2201.12987 | Subgraph information bottleneck; serves Paper 2 (invariance) and Paper 3 (attribution). |
| `2022_Wu_EERM_arXiv.pdf` | Wu Q., Zhang H., Yan J., Wipf D., "Handling Distribution Shifts on Graphs: An Invariance Perspective" (EERM), *ICLR* 2022 | arXiv:2202.02466 | Environment inference without environment labels — the situation for DAVIS/KIBA/BindingDB. |
| `2022_Gui_GOOD_arXiv.pdf` | Gui S., Li X., Wang L., Ji S., "GOOD: A Graph Out-of-Distribution Benchmark", *NeurIPS D&B* 2022 | arXiv:2206.08452 | Split design, metrics and covariate/concept-shift vocabulary. |
| `2024_Qiao_CE-DTI_Bioinformatics.pdf` | Qiao G., Wang G., Li Y., "Causal enhanced drug-target interaction prediction based on graph generation and multi-source information fusion" (CE-DTI), *Bioinformatics* 40(10) btae570 (2024) | PMC11639159 (published version) | **Nearest competitor to the whole dissertation**: causal/non-causal node separation + causal-invariance contrastive learning for DTI. State Paper 2's contribution relative to this. |
| `2022_Ji_DrugOOD_arXiv.pdf` | Ji Y. et al., "DrugOOD: OOD Dataset Curator and Benchmark for AI-aided Drug Discovery" (2022) | arXiv:2201.09637 | Ready-made OOD splits (assay, scaffold, size, protein) with noise annotations; could replace hand-made shifts in Paper 2. |
| `2026_Chung_Beyond-random-splits-DTA_arXiv.pdf` | Chung M. et al., "Beyond Random Splits: Evaluating Drug-Target Affinity Models Under Chemically and Biologically Motivated Distribution Shifts" (2026), NeurIPS 2026 AI4DD workshop | arXiv:2610.03456 | Model rankings reverse under dual drug+protein shift — direct evidence for Paper 2's premise and a protocol to adopt. |
| `2022_Bai_DrugBAN_arXiv.pdf` | Bai P., Miljković F., John B., Lu H., "Interpretable bilinear attention network with domain adaptation improves drug-target prediction" (DrugBAN), *Nat. Mach. Intell.* 5 (2023) 126–136 | arXiv:2208.02194 (preprint; journal version is paywalled) | Reference point for interpretable attention + cross-domain DTI; spans Papers 1–3. |

## 05_benchmarks-baselines

| File | Article | Source | Why it matters |
|------|---------|--------|----------------|
| `2016_Gilson_BindingDB-2015_NAR.pdf` | Gilson M.K. et al., "BindingDB in 2015", *Nucleic Acids Res.* 44(D1) (2016) D1045–D1053 | PMC4702793 (published version) | Provenance of `BindingDB_Kd.csv`, including assay-type caveats. |
| `2018_Oeztuerk_DeepDTA_Bioinformatics.pdf` | Öztürk H., Özgür A., Ozkirimli E., "DeepDTA: deep drug–target binding affinity prediction", *Bioinformatics* 34(17) (2018) i821–i829 | PMC6129291 (published version) | The baseline every DAVIS/KIBA table starts from, and the source of the standard splits. |
| `2021_Huang_MolTrans_Bioinformatics.pdf` | Huang K., Xiao C., Glass L.M., Sun J., "MolTrans: Molecular Interaction Transformer for DTI prediction", *Bioinformatics* 37(6) (2021) 830–836 | PMC8098026 (published version) | Substructure-level transformer; standard binary-DTI comparison. |
| `2020_Huang_DeepPurpose_Bioinformatics.pdf` | Huang K. et al., "DeepPurpose: a deep learning library for drug–target interaction prediction", *Bioinformatics* 36(22-23) (2020) 5545–5547 | PMC8016467 (published version) | Proposal ref. [33]; the toolkit whose CSV format `data/raw/` appears to follow — cheap, credible baselines. |
| `2021_Huang_TDC_arXiv.pdf` | Huang K. et al., "Therapeutics Data Commons", *NeurIPS D&B* 2021 | arXiv:2102.09548 | Likely source of the dataset files; standard way to cite splits and metrics. |

Still missing here (paywalled or blocked, see `../READING_LIST.md`): Davis 2011 (DAVIS), Tang 2014 (KIBA), GraphDTA 2021, Bernett 2024.

## 06_reliability-calibration

| File | Article | Source | Why it matters |
|------|---------|--------|----------------|
| `2017_Guo_Calibration-modern-NNs_arXiv.pdf` | Guo C., Pleiss G., Sun Y., Weinberger K.Q., "On Calibration of Modern Neural Networks", *ICML* 2017 | arXiv:1706.04599 | Temperature scaling, ECE, reliability diagrams — named in the proposal. |
| `2021_Angelopoulos_Conformal-prediction-intro_arXiv.pdf` | Angelopoulos A.N., Bates S., "A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification" (2021) | arXiv:2107.07511 | Conformal prediction and the exchangeability assumption that distribution shift breaks — a tension Chapter 5 should address openly. |
| `2020_Hirschfeld_UQ-molecular-property_arXiv.pdf` | Hirschfeld L., Swanson K., Yang K., Barzilay R., Coley C.W., "Uncertainty Quantification Using Neural Networks for Molecular Property Prediction", *J. Chem. Inf. Model.* 60(8) (2020) 3770–3780 | arXiv:2005.10036 (preprint) | Empirical comparison of UQ methods in this data regime; tells you which to implement first. |
| `2019_Amini_Deep-evidential-regression_arXiv.pdf` | Amini A., Schwarting W., Soleimany A., Rus D., "Deep Evidential Regression", *NeurIPS* 2020 | arXiv:1910.02600 | Single-pass aleatoric/epistemic split — cheapest route to the proposal's two kinds of uncertainty. |
| `2017_Sundararajan_Integrated-gradients_arXiv.pdf` | Sundararajan M., Taly A., Yan Q., "Axiomatic Attribution for Deep Networks" (Integrated Gradients), *ICML* 2017 | arXiv:1703.01365 | The attribution baseline causal attribution must be compared against. |
| `2019_Ying_GNNExplainer_arXiv.pdf` | Ying R., Bourgeois D., You J., Zitnik M., Leskovec J., "GNNExplainer", *NeurIPS* 2019 | arXiv:1903.03894 | Graph attribution baseline for the Chapter 5 comparison. |

## _duplicates

| File | Note |
|------|------|
| `2026_Ahmad_ML-for-DTI-comprehensive-review_CSBJ_copy2.pdf` | Second copy of the Ahmad et al. CSBJ review (was `r2.pdf`). Byte-different scan of the same article; kept rather than deleted. |
