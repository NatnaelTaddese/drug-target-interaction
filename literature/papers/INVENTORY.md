# Paper inventory

22 PDFs on disk (21 distinct articles + 1 duplicate), all present before the 2026-12-09
reorganisation. "Old name" is the filename as it was in `documents/reference-papers/`.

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

## _duplicates

| File | Note |
|------|------|
| `2026_Ahmad_ML-for-DTI-comprehensive-review_CSBJ_copy2.pdf` | Second copy of the Ahmad et al. CSBJ review (was `r2.pdf`). Byte-different scan of the same article; kept rather than deleted. |

## Empty on purpose

`04_causal-invariant`, `05_benchmarks-baselines`, `06_reliability-calibration` have no PDFs
yet. That is the single biggest gap in the collection: the dissertation's novelty is causal
invariance, and not one causal/invariance paper is on disk. Candidates with links are in
`../READING_LIST.md`.
