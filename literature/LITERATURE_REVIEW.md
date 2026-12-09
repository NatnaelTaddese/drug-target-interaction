# Literature review — multi-view deep causal learning for DTI prediction

Compiled **2026-12-09** by a Claude Code session, from the PDFs in `papers/` and the entries in
`READING_LIST.md`. Companion files: `papers/INVENTORY.md` (what is on disk),
`READING_LIST.md` (links and priorities), `BIBLIOGRAPHY.bib` (citation keys used throughout
this document).

**Scope.** 48 distinct articles: the 20 that were on disk when this review began, the 28
reading-list PDFs that arrived in `papers/04_*`, `papers/05_*` and `papers/06_*` at 06:59 on
2026-12-09 while it was being written, and 4 reading-list items still missing from disk
(see §10). Every per-paper entry states **method**, **views or causal mechanism**, **datasets and
split protocol**, **key results**, and **why it matters for this dissertation**.

**Read depth is stated for every paper, and it is not uniform.** Legend:
- *read in full* — the whole PDF (or PubMed Central full text) was read in this session.
- *read from the PDF on disk* — abstract, method, protocol and results tables read; proofs and
  appendices not worked through.
- *abstract + claims read from the PDF on disk* — abstract and headline claims from the PDF;
  method details from the published work.
- *abstract-level* / *not read this session* — the PDF is not on disk or was not opened; the
  summary comes from the published work, with venue, DOI or arXiv ID verified this session.

Per `CLAUDE.md`: no number in this document is invented. Where a value comes from another paper's
reproduction rather than the original, that is said. Values marked *to be confirmed* must not enter
a manuscript before the PDF is checked.

---

## 0. Executive summary — the ten things worth remembering

1. **In-domain DTI benchmarks are saturated.** Recent multi-view models separate by 0.2–0.9%
   AUROC on random splits. A random-split table cannot carry a paper in 2026.
2. **The same models lose 20–40 points under realistic shift.** DrugBAN: **AUROC 0.960 in-domain →
   0.575** under a clustering-based cross-domain split on BindingDB, with domain adaptation
   recovering ~3 points (`bai2023drugban`). TriDTI: AUPRC 0.76 → 0.33 for unseen drugs on DAVIS.
   PCIM-DTA: DAVIS MSE 0.188 → 0.334 from warm to cold-both.
3. **Target shift hurts more than chemical shift, and rankings reverse.** RMSE ≈0.95 under
   scaffold/fingerprint shift vs ≈1.32 under dual drug+protein shift, with Kendall τ = **−0.55**
   between scaffold and dual rankings (`chung2026beyond`, 718,800 pairs, 12 architectures).
4. **Report AUPRC, not AUROC.** AUROC can stay at 0.94 while AUPR falls from 0.92 to 0.62 across
   cold-start cells (`guo2026lnmgat`); a 2-point AUROC gain was a 23.8% AUPRC gain
   (`sun2024ingnndti`).
5. **CE-DTI is the only published causal DTI model, and its claim is narrow** — heterogeneous
   association networks (Luo, Zheng), invariance as a two-view statistical consistency term, no
   named distribution shift, ~2% from the causal term versus ~6% from its fusion, and a baseline
   beats it on AUROC in both cold-start cells. Paper 2's space is real but must be stated
   precisely (§5.1).
6. **But invariance methods currently buy ~1 AUC point on drug OOD data.** DrugOOD LBAP core-IC50:
   ERM 71.8, IRM 72.1, V-REx 72.1, IB-IRM 72.5, CIGAv2 73.2, **IID oracle 85.6**; DIR is *below*
   ERM (`chen2022ciga`). DrugOOD's own benchmark and DomainBed agree that tuned ERM is hard to
   beat. The proposal's ">10% OOD gain" needs restating (§9, Paper 2).
7. **Invariant graph learning has never been applied to drug–target pairs with a protein view.**
   CIGA and friends work on DrugOOD **LBAP** (molecules only); CE-DTI works on association
   networks. That intersection — multi-view DTI + explicit environments + invariance on an
   interpretable substructure — is the defensible claim.
8. **Adopt one split suite for all three papers:** warm, cold-drug, cold-target, cold-both,
   scaffold-drug, protein-cluster, cross-dataset — with PCIM-DTA's released split files for
   DAVIS and BindingDB-Kd so our numbers are comparable to a published table (§8.3).
9. **Paper 3's shelf is empty, which makes it the easiest win.** No DTI paper reports ECE or
   conformal coverage, and none reports either *under shift*. "Reliability under distribution
   shift" follows directly from Papers 1–2 and is unclaimed (§9, Paper 3).
10. **Evaluation hygiene is itself publishable leverage.** Leakage, redundancy and
    applicability-domain gaps "can change AUROC by double-digit percentage points and often
    reverse leaderboard orderings" (`ahmad2026ml`); several strong 2026 papers still report random
    splits only.

### Contents

| § | Section |
|---|---|
| 1 | Surveys — the shape of the field |
| 2 | Multi-view / multimodal fusion (Paper 1) |
| 3 | Graph structure, higher-order and 3D views (Paper 1) |
| 4 | Domain generalization, adaptation and cold start (Paper 2, non-causal) |
| 5 | Causal and invariant learning (Paper 2) — incl. CE-DTI, DrugOOD, CIGA, DrugBAN |
| 6 | Benchmarks, baselines and evaluation hygiene |
| 7 | Reliability, calibration and attribution (Paper 3) |
| 8 | Synthesis I — established findings, baselines, protocol vocabulary |
| 9 | Synthesis II — the genuine gaps, per paper |
| 10 | What to read next, and what is still missing |
| 11 | Corrections and bookkeeping |

## 1. Surveys — the shape of the field (Chapter 2 material)

### `ahmad2026ml` — Machine learning for DTI prediction: a comprehensive review (*Comput. Struct. Biotechnol. J.* 31, 316–345, 2026) — **read from the PDF on disk — §4.3, §7, §9 and §10 closely, model-zoo sections skimmed**

- **What it is.** The evaluation-focused review. Its own highlights promise to "clarify evaluation:
  data splits, leakage risks, and robust metrics", and that is the part worth mining. Proposal
  ref. [31].
- **Split taxonomy (§7.2).** Random; **cold-drug / cold-target / cold drug–target**; plus
  scaffold and temporal splits in the reporting template. Metrics: accuracy is called out as
  uninformative under imbalance; AUROC *and* AUPRC required; RMSE/MAE for DTA.
- **Dataset biases (§4.3)** — three named failure modes for ChEMBL/BindingDB/KIBA/DAVIS:
  (i) positive–negative imbalance where most "negatives" are unlabelled rather than confirmed
  non-binders, (ii) **leakage and redundancy** (duplicate chemotypes/assays across splits, reused
  ChEMBL subsets), (iii) applicability-domain gaps. The key sentence to quote: handling these
  factors **"can change AUROC by double-digit percentage points and often reverse leaderboard
  orderings"**.
- **Reporting template it recommends** (adopt this verbatim for all three papers): molecule/assay
  standardisation and deduplication rules; the exact split protocol **and ID lists**; class
  prevalence and how negatives were constructed; AUROC + PR-AUC + enrichment@k + calibration;
  applicability-domain definition with within-/out-of-AD performance; all preprocessing done
  inside each training fold; uncertainty or conformal outputs.
- **Future directions (§10.2)** that overlap our three papers almost line by line:
  interaction-aware fusion of drug graphs/3D geometry with protein LM embeddings and pocket maps
  via co-attention or bilinear fusion (Paper 1); **domain generalisation + adversarial alignment
  paired with calibrated uncertainty under shift, and "causal regularizers [to] help disentangle
  direct from downstream associations"** (Papers 2 and 3); standardised leakage-resistant
  protocols, chemotype clustering, external cross-dataset tests, prevalence-aware metrics,
  calibration and decision-centric readouts (all three).
- **Use for us.** This is the citation for "the field itself says evaluation is the problem", and
  the source of the evaluation checklist in §7 below. It also pre-authorises the dissertation's
  agenda, which is worth saying in the introduction.

### `wang2026unified` — A unified survey on DTI and binding-affinity prediction (*Biotechnology Advances* 88, 108843, 2026) — **read from the PDF on disk — §2 and §4 closely**

- **What it is.** The most recent broad survey, organised by **representation** and by **model
  family**: similarity-based, feature-based, matrix/tensor factorisation, network-based,
  sequence-based, structure-based, and large pre-trained models. Also covers data sources
  (PDB-derived complexes, Kd/Ki/IC50 heterogeneity) and problem formulations (binary DTI vs
  continuous DTA).
- **Cold start (§4.2).** Gives the canonical **four-cell picture**: warm, cold-drug, cold-target,
  **both-cold** — the vocabulary to use in Chapter 3, and consistent with PCIM-DTA's naming minus
  the scaffold cell. States plainly that "warm splits lead to many overlaps and yield overly
  optimistic accuracy". Groups the remedies into three families: representation enhancement
  (ESM / ChemBERTa / GROVER pretraining), reinforcement learning, and transfer / few-shot
  learning (MAML). **Causal invariance is not one of the three families** — that absence is a
  defensible statement of Paper 2's novelty space, and it is in a 2026 survey.
- **Interpretability (§4.4).** Current practice is attention over substructures/residues plus
  pocket-overlap checks; no standard protocol.
- **Use for us.** The Chapter 2 taxonomy skeleton, plus two quotable claims: warm splits are
  optimistic, and the cold-start remedies in the literature are representation/transfer-based
  rather than causal.

### `panahandeh2026review` — A comprehensive review of neural-network approaches for DTI (*Molecular Diversity* 30, 1647–1694, 2026) — **skimmed from the PDF on disk — 48 pages of tabulated studies**

- **What it is.** A CNN / GNN / Transformer comparison across benchmark datasets (DrugBank-centric),
  with long tables of reported metrics per study, advantages/challenges per family, and a
  "Future directions and open issues" section pointing at multimodal + multi-omics integration
  and **explainable AI (XAI)**.
- **Headline number.** Hybrid architectures reach **AUROC 0.979** on the datasets surveyed — which
  is exactly the kind of number this report exists to put in context: it is in-domain, mostly on
  balanced DrugBank-style data, and not comparable to the 0.6–0.8 AUROCs that the same model
  families produce under cold-start or cross-dataset splits (see §7).
- **Use for us.** A convenient map of baseline families and reported numbers when choosing what
  to compare against; weak on evaluation protocol, so do not take its leaderboard at face value.
## 2. Multi-view / multimodal fusion (Paper 1 territory)

### `yang2024mindg` — MINDG: DTI prediction based on an integrated learning algorithm (*Bioinformatics* 40(4) btae147, 2024) — **read in full (PDF)**

- **Method.** Two parallel predictors plus a combiner. (i) A *mixed deep network* (MPNN over the
  drug molecular graph + CNN over the protein amino-acid sequence) produces sequence/structure
  features; (ii) **HOAGCN**, a higher-order graph attention convolutional network over the
  drug–target interaction graph, attends over neighbours beyond first order; (iii) a **multi-view
  adaptive integrated decision module (MAIDM)** merges and corrects the two views' predictions.
- **Views.** View 1 = mixed deep network on sequences/molecular graph; View 2 = HOAGCN on the
  DTI bipartite graph; fusion = adaptive decision-level integration. No causal component.
- **Data & protocol.** BindingDB (binary) and DAVIS, **undersampled** to balance classes
  (DAVIS: 68 drugs / 379 targets / 25,772 pairs in Table 1), **10-fold CV repeated 15 times**,
  random splits only. Metrics: AUPRC, AUROC, F1, Sen., Spec., Precision, Accuracy.
- **Key results.** AUROC 0.993 / AUPRC 0.992 on DAVIS; gains of ~2.9–4.8% in AUPRC/AUROC over
  TripletMultiDTI and GAT on BindingDB and DAVIS. Ablation: each single view (View1, View2) and
  MAIDM alone are all worse than the full model. Case study: top-10 drug repurposing for
  SARS-CoV-2 3CL protease (favipiravir etc.) checked against DrugBank.
- **Why it matters here.** Co-authored by the supervisor (Yu D.-J.) and the nearest structural
  ancestor of Paper 1: it *already* has MPNN+CNN, higher-order graph attention, and multi-view
  adaptive integration. Paper 1's delta must therefore be sharper than "more views" — candidates:
  feature-level instead of decision-level adaptive fusion, OOD evaluation (MINDG has none), and
  honest splits (MINDG is random-split, class-balanced by undersampling, and 10-fold CV on a
  68-drug dataset, so its 0.99s are not comparable to cold-start numbers).

### `yang2025hmbvip` — HMBVIP: hierarchical multi-bio-view networks (*JCIM* 65, 8871–8888, 2025) — **read in full (PDF)**

- **Method.** A multiscale "bio-token" tokenizer (motif-level vocabulary from UniProt/PubChem,
  compared against character-level, BPE and ESM tokenizers) feeding three views, fused
  **hierarchically**: Evolutionary (E) + Biochemical (B) merge into a Bio-Sequence view (S) in
  layer 2, which merges with a Bio-Graph view (G) in layer 1. Mixing weight α ≈ 0.7–0.9.
- **Views.** E (evolutionary, ProtBert/ESM embeddings), B (biochemical motifs), G (bio-graph);
  hierarchical rather than flat fusion. Redundancy between views measured with mutual information
  and CKA (Table 11) — a cheap, citable way to argue views are complementary rather than redundant.
- **Data & protocol.** DAVIS (68/379), KIBA (2068/229), BindingDB (10,665 drugs/1,413 proteins);
  regression metrics MSE and CI. Beyond random splits it runs **three cold-start settings on
  BindingDB** (Cold-Start Protein, Cold-Start Drug, Cold-Start Pairs), a **cross-target
  generalisation** test where whole target families (Kinase, GPCR, Ion Channel, Enzyme, Nuclear
  Receptor) are held out of training, and a **temporal split** for train/validation.
- **Key results.** Random split: MSE 0.210 / CI 0.907 (DAVIS), 0.131 / 0.892 (KIBA),
  0.260 / 0.917 (BindingDB), beating DTIAM, MvGraphDTA, SSGraphDTI, GraphDTA, DeepDTA, SimBoost,
  KronRLS. Cold start on BindingDB: MSE rises to 0.274 (cold protein), 0.270 (cold drug),
  0.310 (cold pairs) — i.e. **a ~30% MSE degradation under cold start even for the best model**.
  View ablation: E 0.254 → E+B 0.251 → E+B+G 0.211 MSE on DAVIS. Holm post-hoc tests over
  baselines reported. Screening metrics (EF5%, EF10%, hit rate) also used.
- **Why it matters here.** The strongest "more views, better fusion" competitor for Paper 1, and
  it has already taken the cold-start ground. Its three cold-start settings + family holdout are
  a protocol Paper 1/2 can adopt directly, and its MI/CKA redundancy analysis is a template for
  justifying each view. Same first author as MINDG.

### `chen2024mfadti` — MFA-DTI: multi-feature fusion adopted framework (*Methods* 224, 79–92, 2024) — **read in full (PDF)**

- **Method.** Three modules: an interaction-graph learning module (hierarchical graph
  representation over the DTI network, plus a "bio-graph" built from DrugBank DDIs and protein
  reference networks), a chemical-structure learning module (similarity-constrained features),
  and a self-attention fusion module.
- **Views.** Network/interaction view + chemical-structure view (+ auxiliary bio-graph). Fusion by
  self-attention. No causal mechanism.
- **Data & protocol.** Six datasets: DrugBank, Human, C.elegans, BindingDB, GPCR, DAVIS. Balanced
  and imbalanced variants; cold-start experiments under four settings **S1–S4** on DrugBank
  (combinations of unseen drugs / unseen targets); 4:1 train/validation ratio.
- **Key results.** Balanced DrugBank AUC 0.940–0.970 class; imbalanced DrugBank AUC 0.970 /
  AUPR 0.942 vs 0.948/0.879 for MHADTI. Cold start (S1) AUC ≈ 0.816 for the best baseline shown,
  with all methods dropping sharply; gains of up to 4.91% AUC on DrugBank and ~0.4% on C.elegans
  (small datasets gain little). Case study: 19/20 top predicted targets of promethazine confirmed.
- **Why it matters here.** A heterogeneous-network baseline, and a useful reminder that
  cold-start settings are usually labelled S1–S4 in this literature (map these onto PCIM-DTA's
  Warm/Cold-drug/Cold-target/Cold-both vocabulary once, in Chapter 3, and use one naming).

### `zhao2024msidti` — MSI-DTI: multi-source information + multi-head self-attention (*Brief. Bioinform.* 25(3) bbae238, 2024) — **read in full (PDF)**

- **Method.** Builds a Drug–Target Knowledge Graph (DTKG, 15 relation types) and combines
  knowledge-graph embeddings (AttentionWalk, CompGCN) with biometric sequence features (Morgan
  fingerprints, Graph2vec, protein descriptors), then a multi-head self-attention block with
  residual connections to capture higher-order feature interactions while keeping lower-order ones.
- **Views.** Drug representation view, protein representation view, network-embedding view.
  Fusion = attention over concatenated multi-source features. No causal mechanism.
- **Data & protocol.** DTKG (9,727 proteins / 4,920 drugs / 603,891 pairs), DAVIS (442/68/30,056
  binarised) and KIBA (229/2,111/118,254 binarised), plus an **independent held-out dataset**.
  Random splits with std over repeats; metrics Pre/Acc/Rec/F1/AUC/AUPR.
- **Key results.** Best AUC/AUPR on DTKG, DAVIS, KIBA and DrugBank against RF/NB/SVM/NRLMFβ/
  HyperAttentionDTI/FusionDTA/GraphDTA; improvements are small (≈0.004–0.02 AUC) on in-domain
  splits. On the **independent dataset every method collapses** (AUC ≈ 0.48–0.68) — the clearest
  evidence in the on-disk collection that in-domain AUC says little about transfer.
- **Why it matters here.** (i) The independent-set collapse is a citable motivation for Paper 2.
  (ii) Shows how DAVIS/KIBA get binarised for classification — relevant to the open questions in
  `data/README.md`. (iii) Knowledge-graph views are an option we are *not* taking; say so once.

### `meng2024fusiondti` — FusionDTI: token-level fusion (arXiv:2406.01651v4, Sep 2025) — **read in full (PDF)**

- **Method.** Drug as **SELFIES** tokens, protein as a **structure-aware (SA) vocabulary** from
  Foldseek (each residue mapped to a 3D structural token), both encoded by pre-trained LMs
  (SaProt / ESM-2 compared), then a **token-level fusion** module — either a bilinear attention
  network (BAN, as in DrugBAN) or a cross-attention network (CAN) — giving atom↔residue
  attention maps instead of a single pooled vector.
- **Views.** Two modalities (drug tokens, protein structure-aware tokens) fused at token level;
  the fusion *is* the contribution. Interpretability comes from the token-pair attention weights.
- **Data & protocol.** BindingDB, Human, BioSNAP (binary) plus DAVIS, KIBA, DUD-E. Two settings:
  **in-domain** (random split) and **cross-domain** (test drugs *and* targets unseen in training).
- **Key results.** Reported in-domain BindingDB AUROC 0.989 / AUPRC 0.990 / accuracy 0.961 and
  cross-domain best AUROC 0.675 / AUPRC 0.676; CAN beats BAN consistently; removing fusion drops
  AUC 0.989 → 0.954. Case study recovers a known Gln92–benzothiazole contact.
  ⚠️ **Caution:** in this arXiv version the captions of the in-domain and cross-domain tables
  (Tables 1/11 vs 2/12) are **inconsistent with the prose** — the table labelled "in-domain"
  carries the ~0.68 AUROC numbers and the one labelled "cross-domain" the ~0.99 numbers. If we
  cite a FusionDTI number, cite the prose values and state the setting explicitly.
- **Why it matters here.** Three things we want: SELFIES over SMILES (no invalid fragments), a
  structure-aware protein vocabulary without needing full 3D graphs, and token-level attention
  that doubles as an interpretability deliverable for Paper 3. Also the cleanest statement of the
  "both drug and target unseen" setting, which is exactly Paper 2's hardest cell.

### `yun2026tridti` — TriDTI: tri-modal representation learning with cross-modal alignment (*Brief. Bioinform.* 27 bbag034, 2026) — **read in full (PDF)**

- **Method.** Three modalities **per entity**: structural (GIN on the molecular graph / CNN),
  sequential (ChemBERTa for drugs, ESM2-t33-650M for proteins) and relational (DTI network + PPI
  network). Projection heads plus **cross-modal contrastive learning** align the modalities before
  fusion; fusion itself combines **soft attention** (weighting each modality) with cross-attention
  (drug↔protein interaction). No 3D structure needed.
- **Views.** 3 drug views × 3 protein views, aligned by contrastive loss. The alignment step is
  the novelty: the paper's own point is that *naive fusion of more modalities does not help*, and
  multi-modality only beats single-modality once the modalities are aligned.
- **Data & protocol.** DAVIS (68 drugs/379 targets/1,506 pos + 9,597 neg), BioSNAP, DrugBank
  (+ PPI edges), **five-fold CV**, and three cold-start settings: **Unseen Drug, Unseen Target,
  Unseen Binding** (the pair is new although both entities were seen).
- **Key results.** Random split: AUROC 0.9391 / AUPRC 0.7605 (DAVIS), 0.9274 / 0.9280 (BioSNAP),
  0.9182 / 0.9180 (DrugBank) — margins over the best baseline (DLM-DTI, HyperAttentionDTI,
  MMDG-DTI, MGraphDTA, MCL-DTI, TransformerCPI) of only 0.24–0.88%. Cold start on DAVIS:
  Unseen Drug AUROC 0.7302 / AUPRC 0.3345, Unseen Target 0.8923 / 0.6328, Unseen Binding
  0.7909 / 0.4202 — i.e. **AUPRC falls from 0.76 to 0.33 when the drug is new**, and unseen-drug
  is much harder than unseen-target on DAVIS. Ablations: all three modalities needed; removing
  contrastive alignment hurts.
- **Why it matters here.** The strongest direct competitor on "more views, properly aligned", and
  evidence for two claims Paper 1/2 will want: in-domain gains between modern multi-view models
  are now ~0.5% (so in-domain tables alone will not carry a paper), while cold-start gaps are
  tens of points (so that is where a contribution can be demonstrated). Cold-start AUPRC, not
  AUROC, is the metric that exposes the difference.

### `ji2026ldmdti` — LDM-DTI: pretrained LMs + geometric graph networks (*Expert Syst. Appl.* 313, 131485, 2026) — **read in full (PDF)**

- **Method.** ChemBERTa (SMILES) + ProtBERT (sequence) for semantic features; a 3-layer GCN (2D
  topology) and an **EGNN** (3D geometry, equivariant) for the drug; dynamic convolution (DCNN)
  plus multi-head self-attention for the protein; fusion through a **Dynamic Interactive Attention
  Module (DIAM)**; MLP classifier.
- **Views.** Language-model view + 2D graph view + 3D geometric view for drugs; LM + dynamic-conv
  view for proteins. Interpretability comes from the DIAM attention weights (case study on BRAF).
- **Data & protocol.** BindingDB (14,643/2,623/49,199), BioSNAP, Human, C.elegans; five-fold CV,
  random splits; statistical tests over five randomised runs. No explicit cold-start protocol.
- **Key results.** Accuracy/AUROC ≈ 94.4 on BindingDB, ≈ 90.1 on BioSNAP, ≈ 90.1/94.2 on
  Human/C.elegans, above DrugBAN (94.44/89.78), BINDTI, MolTrans, IIFDTI, TransformerCPI,
  GraphDTA. Ablations: removing the GCN or replacing DCNN with a plain CNN drops AUROC/AUPRC to
  ≈0.807; without DIAM performance falls clearly. Authors list compute cost as a limitation.
- **Why it matters here.** Shows the "LM + 2D + 3D geometric" view stack that Paper 1 will be
  compared against, and that it is expensive. Note the evaluation weakness to avoid: random
  splits + classification accuracy only, no shift test, so its generalisation claims rest on
  four in-domain datasets.

### `zhang2026contrastive` — CLSF-DTI: contrastive learning in structure *and* function spaces (*BMC Bioinformatics* 27:55, 2026) — **read in full (PDF)**

- **Method.** During feature extraction, two contrastive modules pull sequence-derived features
  toward high-dimensional **structural** similarity (drug side) and **functional** similarity
  (protein side; KEGG BRITE-derived), so the encoders carry structure/function information
  without needing 3D data at inference.
- **Views.** Sequence view supervised by a structure view and a function view through contrastive
  losses — a cheap way to inject a second "view" as a *training signal* rather than an input
  branch. Relevant to Paper 2: these similarity spaces are candidate **environment definitions**.
- **Data & protocol.** DrugBank, KIBA (binarised: 225 proteins/2,068 drugs/22,154 pos/94,196 neg),
  Enzymes, Ion Channels, GPCRs; 5-fold CV. Plus a **reorganised unseen protocol** on DrugBank —
  unseen drug / unseen protein / unseen both, with 10% held out.
- **Key results.** DrugBank AUC 0.921 / AUPR 0.930 (best baseline MCANet 0.897/0.905); small
  datasets gain most (Enzymes AUC 0.853 vs 0.804). Unseen settings: unseen drug AUC 0.824,
  unseen protein 0.717, **unseen both 0.631** (baselines 0.526–0.569) — the familiar ordering
  (unseen protein harder than unseen drug on DrugBank, both-unseen near chance). Drug-screening
  case study on PKA-Cα. Stated limitations: class imbalance and long-range dependencies.
- **Why it matters here.** (i) A concrete, implementable template for turning similarity spaces
  into auxiliary views/environments; (ii) more evidence that the both-unseen cell is where every
  model collapses to AUC ≈ 0.55–0.63 — the headroom Paper 2 is claiming.

### `chen2026dualpgdta` — DualPG-DTA: LLM-powered dual graphs, with CDK9 inhibitor discovery (*Advanced Science* 13, e13099, 2026) — **read in full (PDF)**

- **Method.** Two pretrained language models give atom-level molecular and residue-level protein
  embeddings; these initialise **two graphs** (molecular graph, protein graph) each processed by a
  three-layer **GATv2** with dynamic attention; a multimodal module fuses them for regression.
- **Views.** LM-embedding view + graph view, on both the drug and the protein side ("dual").
- **Data & protocol.** DAVIS and KIBA, **five-fold CV**, regression metrics MSE / CI / r²m;
  additional benchmark on the **PDBBind v2020 refined set** against StructureNet, PLAIG, GNNSeq;
  Y-scrambling and ablations (input features, GNN variant, no dynamic attention).
- **Key results.** MSE 0.169 (DAVIS) and 0.138 (KIBA), CI 0.908 / 0.894, r²m 0.788 / 0.791 —
  an 11.8% / 4.5% MSE improvement over the previous best, which is a large margin by DTA
  standards (DeepDTA 0.261 / 0.194; KronRLS and SimBoost clearly worse). Then the part that
  matters: the model was used to find **compound C1, a CDK9 inhibitor with IC50 = 1.2 nM**, with
  CDK-family selectivity, pharmacokinetics, and oral efficacy in a venetoclax-resistant MV4-11
  AML xenograft.
- **Why it matters here.** (i) The current best-reported MSE on DAVIS/KIBA under five-fold CV —
  if Paper 1 reports regression numbers, this is the line to beat or to explain away (note it is
  5-fold CV, not the DeepDTA fixed split, so it is not directly comparable). (ii) The wet-lab
  validation path a Paper 3 case study could imitate, at least computationally (dock + MD +
  selectivity panel). (iii) No OOD evaluation at all, which is the opening Paper 2 exploits.

## 3. Graph structure, higher-order and 3D views (Paper 1 territory)

### `yu2025gsdti` — GS-DTI: graph-structure-aware framework with LLMs (*Bioinformatics* 41(8) btaf445, 2025) — **read in full (PDF)**

- **Method.** Molecular graph transformer pre-trained with knowledge guidance (**KPGT**) for the
  drug; protein features from a protein language model **plus the predicted tertiary structure**
  (ESMFold); a **multi-task loss with contrastive learning** for generalisation and functional
  interpretability; binding-site attribution via Grad-CAM-style contribution of residues.
- **Views.** Molecular-graph view, protein-sequence (PLM) view, protein-3D-structure view, joined
  by contrastive multi-task training. Interpretability = binding-pocket localisation.
- **Data & protocol.** BindingDB and BIOSNAP (from MolTrans) and DAVIS, with **four settings on
  DAVIS: full data, drug cold-start, target cold-start, drug–target *pair* cold-start**, plus
  unseen-drug / unseen-protein splits on BIOSNAP, stratified 5-fold CV, and an independent test.
- **Key results.** Best in all four DAVIS settings; **MCC at least +0.120 (>10%) over the best
  baseline in the pair cold-start setting** — the headline claim. BIOSNAP ROC-AUC: unseen drugs
  0.901 (vs SP-DTI 0.894, DTI-LM 0.874, DrugBAN 0.872, GraphDTA 0.792); unseen proteins 0.884
  (vs 0.873, 0.866, 0.771, 0.650). Positive-class accuracy > 0.8 where DeepConv-DTI collapses to
  0.512 on positives (a class-imbalance warning worth repeating). t-SNE of pair embeddings before
  and after training; case study: virtual screening for BACE1, and 439 DrugBank drugs flagged.
- **Why it matters here.** The most complete *protocol* in the on-disk collection (four cold-start
  cells + interpretability + case study) and the closest thing to "what a strong Paper 1 looks
  like" at a good venue. Also shows pair cold-start is where the differences between methods are
  largest — consistent with TriDTI and CLSF-DTI. Code: github.com/purvavideha/GSDTI.

### `sun2024ingnndti` — iNGNN-DTI: interpretable nested GNN with pretrained models (*Bioinformatics* 40(3) btae135, 2024) — **read in full (PDF)**

- **Method.** A **nested GNN (NGNN)** — a GNN applied to the rooted subgraph of every node, so the
  model sees higher-order local structure that message passing alone cannot distinguish — over
  both the drug molecular graph and an **AlphaFold2-derived protein graph** (residue nodes with
  PPM/physicochemical features). Pretrained molecule/protein models initialise node features; an
  **attention-free transformer (AFT) cross-interaction module** links the two and its weights give
  the interpretation.
- **Views.** Drug graph view + protein 3D-structure graph view + pretrained-embedding view; the
  cross-interaction module is also the attribution mechanism.
- **Data & protocol.** DAVIS (68/442, 1,506 pos / 28,550 neg — heavily imbalanced), KIBA, BIOSNAP.
  Random splits, plus **unseen-drug and unseen-protein** test sets; also a transfer experiment
  (pretrain on BIOSNAP). Metrics AUROC, AUPRC, sensitivity, specificity.
- **Key results.** DAVIS AUROC 0.931 / **AUPRC 0.473** (DeepDTA 0.892/0.378, MolTrans 0.898/0.371,
  ML-DTI 0.910/0.381, DGraphDTA-AF2 0.885/0.316) — i.e. a 23.8% relative AUPRC gain while AUROC
  moves 2 points, the clearest on-disk demonstration that **AUROC hides what AUPRC shows on
  imbalanced DTI data**. Unseen drugs: AUROC 0.763 / AUPRC 0.224; unseen proteins 0.867 / 0.296.
  Ablation isolates NGNN, cross-AFT and the unsupervised pretraining contributions. Docking
  (AutoDock Vina) used to sanity-check the attributed residues on PDB 2YFX.
- **Why it matters here.** The reference point for "higher-order structure" done properly (nested
  GNN) as an alternative to MINDG's multi-hop attention, and the clearest argument in the
  collection for reporting AUPRC as the primary metric on DAVIS/BindingDB. Also a template for
  Paper 3: attribution weights validated against docking.

### `li2025hcafdta` — HCAF-DTA: cross-attention fused hypergraph networks (arXiv:2504.02014, 2025) — **read in full (PDF)**

- **Method.** Drug molecule turned into a **hypergraph by tree decomposition** (hyperedges =
  functional groups / substructures), processed by a hypergraph NN fused with a plain GNN through
  skip connections; protein side is a **weighted residue graph from ESM-predicted contact maps**
  with multilayer GNNs; prediction via a **bidirectional multi-head cross-attention** over atoms
  and residues.
- **Views.** Substructure (hypergraph) + atom-level graph for the drug; contact-map graph for the
  protein; cross-attention fusion. Hyperedges are the "higher-order" mechanism.
- **Data & protocol.** DAVIS and KIBA regression, five random seeds, five-fold CV. Three cold-start
  scenarios defined on the affinity matrix: **S1 = held-out columns (cold target), S2 = held-out
  rows (cold drug), S3 = the intersection (both unseen, with non-overlapping parts excluded)**;
  fold sizes given in their Table 4 (S3 test folds are only ~1,100–1,350 pairs).
- **Key results.** DAVIS MSE 0.198 / CI 0.908 / r²m 0.728; KIBA MSE 0.122 / CI 0.907 / r²m 0.802,
  ≈4% better than the best baseline (GSAML-DTA 0.201/0.132, DGraphDTA 0.202/0.126, GraphDTA
  0.229/0.139, DeepDTA 0.261/0.194). Cold start S1–S3 compared only against DeepDTA and GraphDTA
  (bar chart, no table). Ablation on KIBA: removing the cross-attention fusion or the hypergraph
  (HyperDrug) module both hurt.
- **Why it matters here.** Hypergraphs are the main *alternative* to higher-order attention for
  substructure modelling; if Paper 1 keeps HOAGCN-style attention we should cite this as the
  competing mechanism and ideally ablate against it. Its S1/S2/S3 matrix-based split definition
  is the cleanest formal statement of cold-start splits in the collection — but note the shrinking
  test-set size in S3, which inflates variance.

## 4. Domain generalization, domain adaptation and cold start (Paper 2 territory, non-causal)

### `hua2025mmdgdti` — MMDG-DTI: multimodal fusion + domain generalization (*Pattern Recognition* 157, 110887, 2025) — **read in full (PDF)**

- **Method.** Textual feature extractor (pretrained LLM over biological text, so unseen
  words/substructures are still representable) + a hybrid-GNN structural feature extractor that is
  deliberately built to **discard domain-specific prior substructures**; an Informer-based fusion
  classifier; generalisation enforced by **domain adversarial training (DAT)** and **contrastive
  learning** (CL used for the single-source protocol, DAT for multi-source).
- **Mechanism.** Not causal: invariance is obtained by adversarially removing domain information
  (the standard DG recipe) rather than by identifying a stable mechanism. The proposal cites it
  as ref. [39] and it is the main non-causal competitor for Paper 2.
- **Data & protocol.** Six datasets: Human, C.elegans, BindingDB, DrugBank, DAVIS, KIBA. Three
  evaluation regimes, and this is its real contribution: (i) single-domain random split;
  (ii) **unseen drug / unseen target / unseen pair on BindingDB**; (iii) a **new cross-domain
  protocol** — multi-source leave-one-dataset-out (B&D&H→C, B&D&C→H, D&H&C→B, B&H&C→D) and
  single-source transfer between DAVIS and KIBA (K→Da and Da→K).
- **Key results.** In-domain: AUC-ROC 0.991 (Human), 0.996 (C.elegans), 0.971 (BindingDB),
  0.901 (DrugBank) — ceiling territory. Unseen settings on BindingDB: unseen drug 0.914 / 0.910,
  unseen target 0.921 / 0.904, unseen pair 0.872 / 0.837 (AUC-ROC / AUC-PR), beating MCANet
  (0.905 / 0.892 / 0.867) and DrugBAN-era baselines. **Cross-dataset is where it hurts**:
  B&D&H→C 0.917, B&D&C→H 0.790, D&H&C→B 0.652, and the single-source DAVIS/KIBA transfers fall to
  0.575–0.708 AUC-ROC. Ablations show DAT and CL each matter, and Table 9 measures the Jaccard
  overlap of high-response regions between source and target domains (0.39→0.58 on proteins),
  an interesting *mechanistic* check that the model attends to the same places across domains.
- **Why it matters here.** This is the paper Paper 2 has to beat, and its cross-dataset protocol
  (leave-one-dataset-out, plus DAVIS↔KIBA transfer) is directly reusable. Note the asymmetry in
  its own numbers: transfers *into* BindingDB/DrugBank collapse while transfers into
  Human/C.elegans do not — a reminder to report every direction, not the favourable one.
  Code: github.com/JU-HuaY/MMDG-DTI.

### `xie2024mlandti` — MlanDTI: multilevel attention + semi-supervised domain adaptation (*AAAI-24*) — **read in full (PDF)**

- **Method.** Two pretrained BERT models (drug, protein) give bidirectional representations; a
  **multilevel attention** mechanism learns domain-invariant interaction features at several
  hierarchical levels; a **pseudo-labelling (PL)** module selects high-confidence target-domain
  samples for semi-supervised adaptation.
- **Mechanism.** Domain *adaptation* — it uses unlabelled target-domain data. Contrast this with
  invariance: Paper 2 should state explicitly that it does **not** see the target domain, which
  makes MlanDTI an upper reference rather than a fair baseline.
- **Data & protocol.** Human, C.elegans, BindingDB, BioSNAP. Three regimes: random split;
  **cold-pair split (unseen drugs *and* proteins)**; and a **clustering-based cross-domain split**
  (single-linkage clustering of drugs/proteins, as in DrugBAN). 5 random runs; 8:1:1 splits on the
  small sets, 7:1:2 on the large ones.
- **Key results.** In-domain Human/C.elegans AUROC 0.988 / 0.990. Cold-pair: AUROC 0.671 /
  AUPR 0.594 (BindingDB), 0.782 / 0.801 (BioSNAP). Cross-domain: 0.657 / 0.537 (BindingDB),
  0.728 / 0.759 (BioSNAP), rising to 0.687 / 0.579 and 0.749 / 0.770 **with pseudo-labelling** —
  +11.5% / +11.3% AUROC over DrugBAN+CDAN. The paper also diagnoses a **"hidden bias" /
  shortcut-learning problem in BindingDB**: 14,643 drugs vs 2,623 proteins means models learn
  drug identity instead of interaction, which is why classical ML ties with deep learning there.
- **Why it matters here.** (i) The shortcut-learning diagnosis is exactly Paper 2's motivating
  story, stated by someone else first — cite it rather than reinvent it. (ii) The
  clustering-based split (from DrugBAN) is the protocol a reviewer will expect alongside
  scaffold/cold splits. (iii) Numbers in the 0.65–0.78 AUROC range are what honest OOD results
  look like on BindingDB; anything near 0.95 in Paper 2 should be treated as a leakage alarm.

### `dun2026laprodta` — LaPro-DTA: latent dual-view drug representations + salient protein features (arXiv:2603.14792, 2026) — **read in full (PDF)**

- **Method.** Two causes of cold-start failure are named: overfitting to training *instances*, and
  information loss from irrelevant protein sequence regions. Fixes: a **latent dual-view drug
  representation** — an instance-level view (fine-grained substructures, stochastic perturbation)
  plus a distribution-level view (generalised scaffolds via semantic remapping) — and
  **pattern-aware top-k pooling** on the protein side to keep only high-response regions;
  cross-view multi-head attention fuses them.
- **Mechanism.** Not causal, but close in spirit to Paper 2: the distribution-level view is a
  deliberate attempt to force *transferable structural rules* instead of memorised instances —
  the same goal as invariance, pursued by representation design rather than an invariance penalty.
- **Data & protocol.** DAVIS and KIBA. **Cold start is the primary setting, not an add-on:** 20%
  of drugs and 20% of targets are reserved as unseen entities, then three scenarios — unseen drug
  (test drugs × train targets), unseen target (train drugs × test targets), unseen pair (both) —
  with interactions split equally into validation and test (their Algorithm 1 gives the procedure).
  Five independent runs; MSE / CI / r²m. Extra robustness checks: recent **PDBbind** entries
  (temporal holdout) and **SMILES-permutation invariance**.
- **Key results.** Reported reductions over the strongest baselines (DeepDTA, AttentionDTA,
  Co-VAE, GraphDTA, TransVAE-DTA, PairVAE, with all baselines retrained): **MSE −8.3% (DAVIS) and
  −6.1% (KIBA) in unseen-drug, −6.3% in unseen-target, −11.3% in unseen-pair with CI +3.9%**.
  Full-model cold-start values on DAVIS (ablation Table 7): unseen drug CI 0.737 / MSE 0.519,
  unseen target 0.828 / 0.519, unseen pair 0.770 / 0.727 — compare the no-component baseline
  0.723 / 0.567, 0.808 / 0.654, 0.728 / 0.836. Removing cross-view fusion hurts CI most.
- **Why it matters here.** Same diagnosis as the proposal (instance overfitting), different cure,
  and a clean split algorithm plus two robustness checks (temporal PDBbind holdout, SMILES
  permutation invariance) that we should copy — SMILES-permutation invariance in particular is a
  cheap sanity test that a "causal" representation ought to pass.

### `guo2026lnmgat` — LNMGAT: Laplacian-regularised pseudo-negative mining GAT (*Front. Bioinform.* 6:1882476, 2026) — **read in full (PDF)**

- **Method.** Attacks the **absence of verified negatives**: unobserved pairs are unlabelled, not
  negative. A negative-mining module selects *reliable pseudo-negatives*, Laplacian
  regularisation (LapRLS-style) propagates similarity structure, and a GAT learns the nonlinear
  representation on the constructed graph.
- **Mechanism.** Label-noise / sampling-bias correction, not causal invariance — but it addresses
  one of the dataset artifacts Paper 2 claims robustness to, so it belongs in Paper 2's related
  work as "an alternative explanation for apparent OOD failure".
- **Data & protocol.** Yamanishi, DAVIS (68/379, 25,772 interactions), KIBA (2,069/229, 117,657),
  BindingDB (34,366/2,296, 82,037); **stratified 5-fold CV** across **four settings: warm start,
  drug cold start, target cold start, pair cold start** — the same 2×2 grid as PCIM-DTA minus the
  scaffold split. AUPR and AUROC reported for every cell (AUPR first, which is the right choice).
- **Key results.** BindingDB: warm AUPR 0.923 / AUROC 0.944, drug-cold 0.916 / 0.956, target-cold
  0.705 / 0.947, pair-cold 0.684 / 0.941. DAVIS: warm 0.841 / 0.922, drug-cold 0.648 / 0.935,
  target-cold 0.662 / 0.948, pair-cold 0.624 / 0.908. KIBA: warm 0.873 / 0.958, drug-cold
  0.671 / 0.952, pair-cold 0.654 / 0.937. Yamanishi drug-cold AUPR 0.565 / AUROC 0.603. Best in
  9 of the metric cells; ablations isolate the pseudo-negative mining (vs GAT only) and the GAT
  (vs LapRLS only).
- **Why it matters here.** Two lessons for our own tables. (i) **AUROC stays ~0.91–0.95 while
  AUPR falls from 0.92 to 0.62 across cold-start cells** — report AUPR as the primary metric or
  the degradation is invisible. (ii) Negative sampling is a confound: if Paper 2's "environments"
  correlate with how negatives were drawn, an invariance gain may just be a negative-sampling
  artifact. Worth one control experiment.

### `zhou2026pcimdta` — PCIM-DTA: pairwise conditional interaction modeling under cold start (*Bioinformatics* 42(9) btag646, 2026) — **read in full (PDF)**

- **Method.** Builds a **pair-level** representation and derives a **pair-specific condition
  vector** from global drug and target features; that vector modulates attention, pair-token
  features, a distribution-aware recalibration step and even the **regression head's parameters**
  (FiLM-style conditioning is the closest variant). Graph message passing adds higher-order
  dependencies. Drug encoder: GIN over molecular graph + RDKit 3D conformers (ETKDG/MMFF94);
  protein encoder: ESM-2 (max length 1022).
- **Mechanism.** Conditional adaptation per pair rather than invariance — the argument is that a
  *static* interaction mechanism cannot adapt to individual pairs. Useful contrast for Paper 2:
  PCIM-DTA conditions on the pair, Paper 2 wants to be invariant to the environment.
- **Data & protocol — the reason this paper matters most.** DAVIS (68/442/30,056) and
  **BindingDB-Kd (1,630/1,021/49,830)**; Kd converted to **pKd = 9 − log10(Kd[nM])**; fixed
  70/10/20-ish split files shared by all methods; **five settings**: Warm (interaction-level
  random), Cold-drug, Cold-target, Cold-both (drug *and* target sets pairwise disjoint across
  train/valid/test) and **Scaffold-drug** (scaffold groups pairwise disjoint). Entity leakage was
  checked after splitting; split files are released. 5 runs; MSE, CI, R², Pearson, Spearman.
- **Key results (DAVIS, MSE).** Warm 0.188 (Co-Diffusion 0.195, DTAP 0.200, CASTER-DTA 0.208,
  GraphDTA 0.239, DeepDTA 0.261); Cold-drug 0.253; Cold-target 0.286; **Cold-both 0.334;
  Scaffold-drug 0.309**. BindingDB-Kd: Warm 0.419, Cold-drug 0.438, Cold-target 0.426,
  **Cold-both 0.481, Scaffold-drug 0.456**. So on DAVIS the error roughly **doubles** from Warm
  to Cold-both. FiLM-style conditioning is a close second everywhere (and slightly better in one
  cell), i.e. the gain comes from conditioning in general rather than their specific design.
- **Why it matters here.** This is the split protocol the HANDOFF already recommends adopting, and
  the paper hands us (i) the five-setting vocabulary, (ii) the pKd convention, (iii) published
  split files and code (github.com/1322469934/PCIM-DTA), and (iv) a per-cell baseline table on
  **exactly the two datasets in `data/raw/`**. If we reuse their splits, Paper 1's and Paper 2's
  numbers become directly comparable to a 2026 *Bioinformatics* paper for free.

## 5. Causal and invariant learning (Paper 2's foundations)

> **These 17 PDFs arrived in `papers/04_causal-invariant/` at 06:59 on 2026-12-09, while this
> review was being written** — the folder was empty when the session started. The reading list's
> sections A, B and C are now complete on disk. Read depth below: CE-DTI **read in full**
> (plus PubMed Central full text); DrugBAN, CIGA, DrugOOD, Chung and GOOD **read from the PDFs on
> disk** (abstract, protocol and results tables); DIR, CAL, GSAT, EERM, IRM, V-REx, IB-IRM,
> Rosenfeld, DomainBed, Group DRO and Schölkopf **abstracts and headline claims read from the
> PDFs on disk**, method details from the published work. Every number quoted below was taken
> from the PDF in front of me.

### 5.1 The nearest competitor

#### `qiao2024cedti` — CE-DTI: causal-enhanced DTI prediction via graph generation and multi-source fusion (*Bioinformatics* 40(10) btae570, 2024) — **read in full** ([DOI](https://doi.org/10.1093/bioinformatics/btae570), PMC11639159; PDF on disk)

- **Method.** (i) Multi-source extraction: drug–drug, drug–disease, drug–side-effect,
  drug–structure-similarity, target–disease and target–target-similarity networks, each turned into
  a homology matrix and encoded with a graph convolution; plus **PubMedBERT embeddings of DrugBank
  textual drug descriptions**. (ii) **Automatic graph generation** replaces hand-built meta-paths:
  for each drug the information sources become nodes of a small graph whose adjacency comes from
  thresholding inner products of source embeddings (threshold *learnable*), then GAT + mean pooling
  fuses the sources. (iii) Drug and target embeddings are concatenated into **drug–target pair
  (DTP) nodes** and a DTP–DTP graph is built from shared features, so DTI prediction becomes
  **node classification**.
- **The causal mechanism, precisely.** Each DTP node's neighbours are split into a causal set
  (DTP_c) and a non-causal set (DTP_s). Two stochastically augmented graphs are built by masking
  embedding dimensions and edges; the stated target is
  P^do(DTP_s = s_i)(Y | DTP_c) = P^do(DTP_s = s_j)(Y | DTP_c) — the causal effect unchanged under
  intervention on the non-causal part. Operationally this is enforced **not** by an environment-wise
  penalty but by a **statistical regularizer across the two views**: minimise ‖X₁ⁱ − X₂ⁱ‖² per
  dimension subject to each dimension's standard deviation being pulled to a constant λ
  (a VICReg/Barlow-style objective, Eqs. 13–14), added to cross-entropy. Low-frequency spectral
  components are *assumed* to be the invariant causal information.
- **Data & protocol.** **Luo's dataset** (708 drugs, 1,512 targets, 4,192 side effects,
  5,603 diseases) and **Zheng's dataset** (1,094 drugs, 1,556 targets, 11,819 verified
  interactions). AUROC and AUPR. Robustness: positive:negative 1:1, 1:2, 1:3; perturbation rates
  0.2–0.6; **drug cold-start and target cold-start on Luo's dataset** (ACC and AUROC only).
- **Key results.** Luo AUROC 0.9768 / AUPR 0.9760, ≥2% over DTINet, IMCHGAN, GCN-DTI, EEG-DTI,
  SHGCL-DTI. Ablations: removing the **causal loss costs ~2%** (0.9677/0.9674); replacing graph
  generation with meta-paths costs ~6% (0.9289/0.9302); removing the target–target network costs
  ~3.7%. Imbalance: 0.9768 → 0.9612 (1:2) → 0.9572 (1:3). Cold start on Luo: drug cold-start
  ACC 0.8988 / AUROC 0.9548 vs EEG-DTI 0.8847 / **0.9594**; target cold-start ACC 0.9189 /
  AUROC 0.9404 vs EEG-DTI 0.8957 / **0.9449** — i.e. **a baseline beats CE-DTI on AUROC in both
  cold-start cells**. Case study: pergolide–MMP2 (P08253), LibDock score 100.026.
  Code: github.com/catly/CE-DTI.
- **Where Paper 2 stands relative to it — the central strategic point of this report.**
  CE-DTI is the only published DTI model claiming causal invariance, but the claim is narrow and
  five gaps are genuine:
  1. **Different data regime.** It never touches DAVIS, KIBA or BindingDB. It is a transductive
     node classifier over a DTP graph built from disease / side-effect / text annotations, cannot
     predict affinity, and needs annotations a novel drug or under-studied target does not have.
     Our setting — inductive, molecular graph + protein sequence, affinity *and* binary — is not
     one its architecture can enter.
  2. **No environments.** Its "intervention" is random masking, not a partition into environments
     (dataset, assay, affinity range, scaffold cluster, target family). No IRM/REx objective, no
     risk-variance term, no named shift.
  3. **No OOD benchmark.** Cold start is single-entity, on one dataset, in ACC/AUROC — and a
     baseline wins on AUROC. No cold-both, no scaffold, no cross-dataset, no protocol shift.
  4. **The causal term is the smallest ingredient** (~2% vs ~6% for the fusion). By its own
     evidence CE-DTI is a multi-source fusion paper with a causal-flavoured regularizer.
  5. **Saturated benchmark.** 0.977 AUROC on Luo leaves nowhere to go except under shift.
  **Phrasing for the manuscript:** "CE-DTI introduced causal invariance to DTI prediction over
  heterogeneous association networks, enforcing it as a statistical consistency constraint between
  two randomly augmented views, and evaluated it in-domain plus single-entity cold start on Luo's
  and Zheng's datasets. We address the complementary and harder setting: inductive prediction from
  molecular graphs and protein sequences on DAVIS/KIBA/BindingDB-Kd, with explicitly constructed
  environments (assay protocol, affinity range, scaffold cluster, target family) and invariance
  evaluated under scaffold, cold-both, protein-cluster and cross-dataset shift."

### 5.2 OOD benchmarks and protocols for binding data

#### `ji2022drugood` — DrugOOD: OOD dataset curator and benchmark for AI-aided drug discovery (arXiv:2201.09637) — **read from the PDF on disk (abstract, curation, benchmark tables)**

- **What it is.** An open-source, YAML-configured curator over **ChEMBL 29** that emits OOD
  benchmarks with annotated noise, plus a benchmark of OOD algorithms. Two tasks: **LBAP**
  (ligand-based, molecule only) and **SBAP** (structure-based, molecule + protein sequence).
- **Shift axes — ready-made environments for Paper 2.** LBAP: **assay, scaffold, molecular size**.
  SBAP adds **protein and protein family**. Three **noise levels** (core, refined, general)
  differing in confidence score, value relation (=, ≥, ≤, >, <) and target type. 96 configurations
  (2 tasks × 3 noise levels × 4 measurement types IC50/EC50/Ki/Potency × 5 domains).
- **Baselines and the headline finding.** ERM, IRM, GroupDRO, DeepCoral, DANN, Mixup on a GIN
  backbone (LBAP) and a BERT-style protein encoder (SBAP). **OOD is far below ID — e.g.
  LBAP-core-IC50-assay: ID AUC ≈ 89.6 vs OOD ≈ 72.0 — and the OOD algorithms show no clear
  improvement over plain ERM**, attributed to graph data differing from images/text and to few
  samples per domain.
- **Why this is the most important paper in the reading list for Paper 2.** It is at once the
  ready-made environment definition (its **assay** split is exactly the proposal's "protocol
  variation", with noise annotations), the strongest evidence that the problem is real, and the
  strongest evidence that **the proposal's chosen tool may not work**. Paper 2 must either beat a
  *tuned* ERM on DrugOOD-style splits or explain precisely why its construction escapes this
  negative result. Decide this **before** implementation.
  Note also the opening it leaves: DrugOOD's **SBAP** task (with proteins) is far less used than
  LBAP — the invariant-graph-learning literature has gone to LBAP (see CIGA below).

#### `chung2026beyond` — Beyond Random Splits: evaluating DTA models under chemically and biologically motivated distribution shifts (arXiv:2610.03456; Chung, Li et al., Georgia Tech) — **read from the PDF on disk**

- **Data.** pKi pooled from **ChEMBL + BindingDB**: **718,800 unique drug–protein pairs**,
  273,528 compounds, 3,704 proteins; median pKi 6.48; ~86% of pairs pKi > 5.
- **Four split regimes.** Scaffold OOD (Bemis–Murcko), fingerprint-cluster OOD (ECFP4 Tanimoto),
  **protein-cluster OOD (3-mer Jaccard)** and **dual OOD** (both held out, conflicting assignments
  removed).
- **Models.** 12 controlled architectures = 4 drug representations (ECFP4, ChemBERTa, GCN,
  GCN+ChemBERTa) × 3 ESM-2 interaction modes (mean pooling, attention pooling, cross-attention),
  plus a Morgan-fingerprint + protein-CNN baseline.
- **Findings to quote.** Mean validation RMSE ≈ **0.95 under scaffold and fingerprint OOD but
  ≈ 1.30 under protein OOD and ≈ 1.32 under dual OOD** — *target* shift, not chemical shift, is
  what breaks these models. Ranking stability: Kendall τ = 0.79 between the two chemical splits,
  0.39 under protein OOD, and **τ = −0.55 / −0.64 under dual OOD: the ranking reverses**.
  ECFP+AttnPool is first under scaffold OOD and last under dual OOD; GCN+CrossAttn goes from near
  bottom to first. Repeated seeds, Spearman correlations, group-aware bootstrap intervals and a
  training-size control support it (the size-matched control did *not* reproduce the GCN advantage
  under protein OOD, so the dual-OOD effect is attributed to architecture).
- **Recommended protocol.** Match the benchmark's shift to the deployment shift rather than using
  one aggregate split; **report ranking stability across regimes alongside absolute error**;
  consider similarity-aware model selection (nearest-neighbour Tanimoto / Jaccard to route a
  compound to the architecture suited to that extrapolation).
- **Why it matters.** The empirical premise of the dissertation, with numbers — and a warning
  about our own claims: Paper 2's advantage has to be **stable across regimes**, not present in
  one favourable cell. Its protein-cluster split is the cell our current plan is missing.

#### `gui2022good` — GOOD: a graph out-of-distribution benchmark (NeurIPS D&B 2022, arXiv:2206.08452) — **read from the PDF on disk**

- **11 datasets, 17 domain selections, and — crucially — splits built separately for
  covariate shift, concept shift and no shift, giving 51 splits**; 10 baseline methods × 10 random
  runs = 510 dataset–model combinations.
- **Findings.** Large ID→OOD gaps throughout, and **different method trends under covariate versus
  concept shift** (a method that helps under one can fail under the other) — which is why the
  distinction matters rather than being terminology.
- **Use.** Adopt the covariate/concept vocabulary in Chapter 4: a scaffold or protein-cluster split
  is covariate shift; moving between Kd and the integrated KIBA score changes what the label
  *means* and is closer to concept shift. Saying which one Paper 2 claims invariance to is what
  makes the claim precise.

### 5.3 Causal/invariant learning on graphs — and how far it actually gets on drug data

#### `chen2022ciga` — CIGA: Causality-Inspired Invariant Graph Learning (NeurIPS 2022, arXiv:2202.05441) — **read from the PDF on disk (incl. results tables)**

- **Method.** Characterises graph distribution shifts with **causal models (FIIF and PIIF latent
  shift)**, concludes that OOD generalisation is achievable if the model uses only the subgraph
  carrying the most information about the *causes* of the label, and extracts that subgraph with an
  **information-theoretic / contrastive objective** maximising invariant intra-class information
  (two variants, CIGAv1 and CIGAv2). Notably, it is designed **not to require environment labels**.
- **Evaluation.** 16 synthetic and real datasets **including DrugOOD** — specifically
  `lbap-core-ic50-assay`, `lbap-core-ic50-scaffold`, `lbap-core-ic50-size`, i.e. the
  **ligand-based** task: molecules only, no protein information.
- **The numbers every Paper-2 claim must be calibrated against** (DrugOOD LBAP core-IC50, AUC×100,
  CIGA Table 2):

  | Method | Drug-Assay | Drug-Scaffold | Drug-Size |
  |---|---|---|---|
  | ERM | 71.79 | 68.85 | 66.70 |
  | DIR | 68.25 | 63.91 | 60.40 |
  | IRM | 72.12 | 68.69 | 66.54 |
  | V-REx | 72.05 | 68.92 | 66.33 |
  | IB-IRM | 72.50 | 68.50 | 66.64 |
  | EIIL | 72.60 | 68.45 | 66.38 |
  | **CIGAv2** | **73.17** | **69.70** | **67.78** |
  | Oracle (IID) | 85.56 | 84.71 | 85.83 |

- **Read that table carefully.** On realistic drug OOD data the best invariant method beats a
  plain ERM by **+1.4 / +0.9 / +1.1 AUC points**, while the IID oracle sits **14–19 points
  higher**; DIR *underperforms* ERM by 3–6 points; IRM, V-REx, IB-IRM and EIIL are all within
  ~1 point of ERM. Two consequences:
  1. **The proposal's ">10% gain in OOD settings" target is not supported by any published
     invariance result on drug data.** Either the target is restated (e.g. as a gain in the
     hardest cold-both / cross-dataset cells, where the baselines are much weaker than 72 AUC and
     there is real headroom), or Paper 2's gain has to come from somewhere other than the
     invariance penalty — most plausibly from the **multi-view / protein side**, which the
     invariant-graph literature does not model at all.
  2. **CIGA is the precedent to position against, alongside CE-DTI**: invariant graph learning has
     been applied to *ligand-based* affinity prediction (molecule-only DrugOOD LBAP), and to
     DTI only over *association networks* (CE-DTI). **Applying it to drug–target pairs with an
     explicit protein view and named environments is, as far as this review found, unclaimed** —
     that is Paper 2's space, and it is narrower and more defensible than "causal DTI".

#### `wu2022dir` — DIR: Discovering Invariant Rationales for GNNs (ICLR 2022, arXiv:2201.12872) — **abstract + claims read from the PDF on disk**
- Splits each graph into a **rationale subgraph** and its complement, then **intervenes**: the
  rationale is recombined with complements sampled from other graphs to create multiple
  interventional distributions, and the prediction must be stable across them. Reports better
  interpretability and OOD generalisation than attention/pooling-based interpretable GNNs, and
  notes that **spurious classifiers are over-confident** (a direct hook for Paper 3).
- The clearest template for **causal masking on molecular graphs**, and the rationale doubles as a
  Paper-3 attribution. But see CIGA's table: on DrugOOD, DIR as published is *worse* than ERM —
  so if we adopt the DIR mechanism we need its failure mode understood (it filters too
  aggressively when the causal substructure is large or diffuse, as binding pharmacophores are).

#### `sui2022cal` — CAL: Causal Attention for Interpretable and Generalizable Graph Classification (KDD 2022, arXiv:2112.15089) — **abstract + claims read from the PDF on disk**
- Takes the shortcut feature to be a **confounder** between the causal feature and the prediction,
  and uses soft attention to split the graph into **causal** and **trivial** parts, then a
  **backdoor-adjustment** objective that pairs causal features with randomly sampled trivial
  features to cut the confounding path. Consistent gains for GCN/GIN backbones on graph
  classification benchmarks.
- This is literally "causal attention on graphs" — the proposal's phrase — so it must be cited,
  and its random-trivial-pairing trick is the cheapest concrete implementation of the proposal's
  "causal masking" idea.

#### `miao2022gsat` — GSAT: Interpretable and Generalizable Graph Learning via Stochastic Attention (ICML 2022, arXiv:2201.12987) — **abstract read from the PDF on disk**
- Derives attention from the **information-bottleneck principle**: stochasticity injected into
  attention weights blocks task-irrelevant information, and the stochasticity-reduced attention
  selects the task-relevant subgraph, which **provably excludes spuriously correlated patterns
  under stated assumptions**. Reports up to **+20% interpretation AUC and +5% prediction** over
  prior art on eight datasets.
- Serves Paper 2 (generalisation) and Paper 3 (attribution with a guarantee) with one mechanism,
  and it is a far stronger attribution baseline than raw attention. **If Paper 3 needs one
  interpretability mechanism, this is the one to build on.**

#### `wu2022eerm` — EERM: Handling Distribution Shifts on Graphs, an Invariance Perspective (ICLR 2022, arXiv:2202.02466) — **abstract read from the PDF on disk**
- **Explore-to-Extrapolate Risk Minimization**: multiple "context explorers" (graph structure
  editers) are **adversarially trained to maximise the variance of risks** across virtual
  environments, letting a model extrapolate from a *single* observed environment. Theoretical
  guarantee of a valid OOD solution; consistent gains over ERM across GNN backbones.
- Relevant because environment labels are absent in DAVIS/KIBA/BindingDB — although we *can*
  construct them (dataset, assay, affinity bin, scaffold cluster, target family), and an explicit,
  mechanistically meaningful label is easier to defend than an adversarially inferred one. Keep
  EERM as the fallback and as a baseline.

### 5.4 Invariance theory and the critiques (Chapter 4's assumptions section)

*Abstracts and headline claims read from the PDFs on disk; proofs not worked through.*

- **`scholkopf2021causal` — Toward Causal Representation Learning** (*Proc. IEEE* 109(5), 2021,
  arXiv:2102.11107). The vocabulary: SCMs, interventions, independent mechanisms, disentanglement,
  and why i.i.d. learning fails under intervention. Definitions for Chapter 2 and the framing
  sentence of Chapter 4 — a position paper, not a method.
- **`arjovsky2019irm` — Invariant Risk Minimization** (arXiv:1907.02893). The cows-and-camels
  framing: ERM "recklessly absorbs all the correlations found in training data". IRMv1 seeks a
  representation whose optimal predictor is the same in every environment. Read for the
  **assumptions** — that is where DTI applications break.
- **`krueger2021rex` — Risk Extrapolation (V-REx)** (ICML 2021, arXiv:2003.00688). Assumes
  variation across training domains is representative of test-time variation but that test shifts
  may be **more extreme**, and shows that **reducing the variance of risks across domains** reduces
  sensitivity to a wide range of extreme shifts, including when the input mixes causal and
  anti-causal elements. Usually more stable than IRMv1; report both.
- **`ahuja2021ibirm` — Invariance Principle Meets Information Bottleneck** (NeurIPS 2021,
  arXiv:2106.06607). Shows that for **linear classification** much stronger restrictions on the
  shift are needed or OOD generalisation is impossible, and that **even then the invariance
  principle alone is insufficient** — an information-bottleneck constraint on top provably helps.
  The citation that pre-empts "why not plain IRM?".
- **`rosenfeld2021risks` — The Risks of Invariant Risk Minimization** (ICLR 2021,
  arXiv:2010.05761). First analysis of **classification** under IRM and its alternatives: in the
  linear case simple conditions decide success, and **more often than not the optimal invariant
  predictor is not recovered**; the non-linear case needs many environments. Read before fixing
  the environment design — it argues for a few well-separated, meaningful environments.
- **`gulrajani2021domainbed` — In Search of Lost Domain Generalization** (ICLR 2021,
  arXiv:2007.01434). Argues that **a DG algorithm without a model-selection strategy is
  incomplete**, then shows across 7 datasets / 9 algorithms / 3 model-selection criteria that
  **carefully implemented ERM is state of the art**. Two consequences for Paper 2: tune the ERM
  baseline as hard as the proposed model, and state the model-selection rule (ID or OOD
  validation) explicitly.
- **`sagawa2020groupdro` — Distributionally Robust Neural Networks for Group Shifts** (ICLR 2020,
  arXiv:1911.08731). Worst-group risk minimisation; the paper's own finding is that **naive group
  DRO on overparameterised networks fails and strong regularisation is essential**. The non-causal
  robustness baseline reviewers expect next to IRM, and one of the methods DrugOOD found no better
  than ERM.

### 5.5 Interpretable attention + domain adaptation in DTI

#### `bai2023drugban` — DrugBAN: interpretable bilinear attention network with domain adaptation (*Nature Machine Intelligence* 5, 126–136, 2023; preprint arXiv:2208.02194) — **read from the PDF on disk (incl. all result tables)**

- **Method.** Molecular graph (GCN) + protein sequence (CNN) encoders joined by a **bilinear
  attention network** that models **pairwise local interactions** between drug substructures and
  protein subsequences; **conditional domain adversarial learning (CDAN)** aligns interaction
  representations for the cross-domain setting; the bilinear attention map is the interpretation.
- **Protocol — the recipe to copy.** In-domain: random **7:1:2** split. **Cross-domain:
  clustering-based pair split** — cluster drugs by ECFP4 and proteins by **pseudo amino-acid
  composition (PSC)** with **single linkage**, take 60% of drug clusters × 60% of protein clusters
  as the source domain and all pairs among the remaining clusters as the target domain; train on
  source, test on held-out target pairs. Also a **cold-pair split** on Human (5% / 10% of pairs to
  valid/test with their drugs and proteins removed from training). Model selection: best validation
  AUROC.
- **Results (its own tables).** In-domain BindingDB **AUROC 0.960 / AUPRC 0.948** (MolTrans 0.952 /
  0.936, GraphDTA 0.951 / 0.934, DeepConv-DTI 0.945, RF 0.942, SVM 0.939); BioSNAP **0.903 /
  0.902**. Ablation: linear concatenation 0.949, one-side drug attention 0.953, full BAN 0.960
  (BindingDB random). **Cross-domain clustering split: DrugBAN 0.575 (BindingDB) and 0.654
  (BioSNAP) AUROC; with DANN 0.592 / 0.667; with CDAN 0.604 / 0.684; MolTrans+CDAN 0.575 / 0.656.**
- **The single most quotable number in this whole report:** the most-cited interpretable DTI model
  goes from **AUROC 0.960 in-domain to 0.575 under a clustering-based cross-domain split on the
  same dataset** — essentially chance — and domain adaptation recovers only ~3 points. This is the
  motivation paragraph for Paper 2, and the reason Paper 1 must never be judged on a random split.

## 6. Benchmarks, baselines and evaluation hygiene (reading list D)

> Read depth: **DeepDTA, MolTrans, DeepPurpose, TDC and BindingDB-2015 also arrived on disk at
> 06:59 on 2026-12-09** and were read from those PDFs (abstract, protocol, headline results).
> **Still missing from disk: Davis 2011, Tang 2014 (KIBA), GraphDTA and Bernett 2024** — those
> four are abstract-level here, with bibliographic details verified this session via PubMed.
> Numeric baseline values are quoted from result tables in PDFs we hold, with the source named.

### `davis2011comprehensive` — Comprehensive analysis of kinase inhibitor selectivity (*Nat. Biotechnol.* 29, 1046–1051, 2011) — *not on disk; abstract-level*
- The source of **DAVIS**: 72 kinase inhibitors profiled against 442 kinases as **dissociation
  constants Kd** on one uniform assay platform. DeepDTA's filtered version — **68 ligands × 442
  proteins = 30,056 pairs** — is what everyone uses (confirmed in `ozturk2018deepdta` §2 and in the
  dataset tables of `sun2024ingnndti`, `zhou2026pcimdta`).
- **Why we need it.** It defines what the label *means*: Kd, kinases only, **one protocol**. Two
  consequences: the pKd transform is legitimate (`zhou2026pcimdta` uses pKd = 9 − log10 Kd[nM]),
  and **assay/protocol heterogeneity cannot be an "environment" inside DAVIS** — it has to come
  from pooling with KIBA/BindingDB or from DrugOOD. Also, 68 distinct drugs means a drug-level
  cold-start split on DAVIS has very few groups, hence the large standard deviations visible in
  every cold-start table in §4.

### `tang2014kiba` — Making sense of large-scale kinase inhibitor bioactivity data sets (*J. Chem. Inf. Model.* 54(3), 735–743, 2014) — *not on disk; abstract-level*
- The source of the **KIBA score**, which *integrates* Ki, Kd and IC50 into one quantity. The ML
  version is ≈2,068–2,116 drugs × 229 targets ≈ **118,254 pairs** (from 467 targets / 52,498
  compounds originally, per `ozturk2018deepdta`).
- **Why we need it.** This is *the* protocol-heterogeneity paper: the KIBA score exists because
  Ki/Kd/IC50 are not interchangeable. It justifies "assay protocol" as an environment variable —
  and warns that KIBA labels are **already a harmonised mixture**, so a DAVIS↔KIBA transfer mixes
  label semantics with distribution shift. Say which one the experiment tests (`gui2022good`'s
  covariate-vs-concept language is the right vocabulary).

### `gilson2016bindingdb` — BindingDB in 2015 (*Nucleic Acids Res.* 44(D1), D1045–D1053, 2016) — **read from the PDF on disk**
- The provenance document for `data/raw/BindingDB_Kd.csv`: a curated public database with, at the
  time of writing, **over a million binding measurements for nearly 500,000 small molecules**,
  aggregated from many labs, assay types (Kd, Ki, IC50) and protocols, with the curation and
  confidence conventions described. BindingDB is the most heterogeneous of our three datasets —
  which is exactly why it is the best source of environments and the worst source of naive
  comparisons (`xie2024mlandti`'s "hidden bias": 14,643 drugs vs 2,623 proteins invites
  drug-identity shortcuts).

### `ozturk2018deepdta` — DeepDTA (*Bioinformatics* 34(17), i821–i829, 2018) — **read from the PDF on disk**
- Two 1D CNNs over SMILES and protein sequence, concatenated into an MLP regressor; label-space
  details matter for us (Kd → pKd on DAVIS; the KIBA score negated and shifted; weak binders with
  Kd > 10,000 nM handled explicitly). Outperformed KronRLS and SimBoost on both datasets
  (p = 0.0001 on KIBA). The origin of the **standard DAVIS/KIBA regression protocol** with five
  training folds, and the first row of every DTA table since.
- **Anchor values** (from on-disk tables in `li2025hcafdta`, `chen2026dualpgdta`): DAVIS MSE 0.261,
  CI 0.878, r²m 0.630; KIBA MSE 0.194, CI 0.863, r²m 0.673.

### `nguyen2021graphdta` — GraphDTA (*Bioinformatics* 37(8), 1140–1147, 2021) — *not on disk; abstract-level*
- Drug as a **molecular graph** (GCN/GAT/GIN variants) + protein CNN; proposal ref. [3] and the
  baseline for Paper 1's molecular-graph view. Anchors: DAVIS MSE 0.229 / CI 0.893, KIBA 0.139 /
  0.889 (`li2025hcafdta`); in-domain binary BindingDB AUROC 0.951 / AUPRC 0.934 (`bai2023drugban`);
  and under cold start it is often the weakest deep baseline (BIOSNAP unseen-protein ROC-AUC 0.650,
  `yu2025gsdti`). **Worth downloading** — it is the one missing baseline paper we will definitely
  cite and probably reimplement.

### `huang2021moltrans` — MolTrans (*Bioinformatics* 37(6), 830–836, 2021) — **read from the PDF on disk**
- **Frequent Consecutive Sub-sequence (FCS) mining** — a BPE-style data-driven algorithm — breaks
  drugs and proteins into sub-structures from a large unlabelled corpus; a transformer encodes
  them and an **interaction map** over substructure pairs feeds a CNN decoder. The standard
  **binary**-DTI baseline, and the source of the widely reused **BIOSNAP / BindingDB / Human**
  packaging that DrugBAN, FusionDTI, GS-DTI and MlanDTI all adopt. In-domain BindingDB AUROC 0.952
  / AUPRC 0.936 (`bai2023drugban`); cross-domain with CDAN 0.575 (BindingDB) / 0.656 (BioSNAP).

### `huang2020deeppurpose` — DeepPurpose (*Bioinformatics* 36(22-23), 5545–5547, 2020) — **read from the PDF on disk**
- A library with **15 compound and protein encoders and over 50 neural architectures**, plus
  pretrained models and a few-line API; proposal ref. [33]. **Practical value: the cheapest
  credible route to the reproduced-baseline numbers that step 4 of the HANDOFF plan asks for**, and
  its CSV conventions appear to match `data/raw/`.

### `huang2021tdc` — Therapeutics Data Commons (NeurIPS D&B 2021, arXiv:2102.09548) — **read from the PDF on disk**
- **66 AI-ready datasets across 22 learning tasks, with data splits, 23 strategies for systematic
  model evaluation, 17 molecule-generation oracles and 29 public leaderboards**, all through one
  Python library (tdcommons.ai). DTI/DTA sits in the "single-instance prediction" group and
  includes DAVIS, KIBA and BindingDB with named split functions (random, cold-start, scaffold,
  temporal).
- **Why it matters immediately.** If `data/raw/` is a TDC export, we inherit a citable split API,
  a version string and the exact label conventions — resolving two of the five open questions in
  `data/README.md` in one step. Checking this is a 20-minute job and it unblocks everything.

### `bernett2024leakage` — Guiding questions to avoid data leakage in biological ML (*Nat. Methods* 21(8), 1444–1453, 2024) — *not on disk; abstract read this session via PubMed* ([DOI](https://doi.org/10.1038/s41592-024-02362-y))
- Presents **seven questions** to ask when building biological ML models, motivated by the gap
  between reported and real-world performance, which the authors attribute mainly to **data
  leakage — illicit information sharing between train and test** — which is hard to detect in
  biological data because of its complex dependencies.
- **Use for us.** Answer the seven questions against our split code in `data/README.md`. The
  specific risks here: near-duplicate compounds across splits; the same protein under different
  identifiers; one assay contributing to both sides; and preprocessing (normalisation,
  binarisation thresholds, similarity features) computed outside the training fold.

## 7. Reliability, calibration and attribution (reading list E — Paper 3's foundations)

> All six of these PDFs also arrived on disk at 06:59 on 2026-12-09, so
> `papers/06_reliability-calibration/` is complete. Read depth: **not read in detail this
> session** — the entries below are from the published work, and each PDF is now available to read
> properly when Chapter 5 starts. Nothing here needs to be read before Papers 1–2 except GSAT
> (§5.3), which is also a Paper-2 mechanism.

- **`guo2017calibration` — On Calibration of Modern Neural Networks** (ICML 2017,
  arXiv:1706.04599). Modern deep networks are **systematically over-confident**; introduces
  **ECE and reliability diagrams** and shows that single-parameter **temperature scaling** on a
  held-out set removes most of the miscalibration. The proposal names temperature scaling, so this
  is its citation. **Caveat Paper 3 must handle:** the temperature is fitted on validation data, so
  under Paper 2's shifts the fitted temperature is itself shifted — report ECE **per shift cell**,
  not once.
- **`angelopoulos2021conformal` — A Gentle Introduction to Conformal Prediction** (arXiv:2107.07511).
  Distribution-free finite-sample coverage **under exchangeability** — the assumption that a
  scaffold / cold-target / cross-dataset split deliberately breaks. The honest Chapter 5 result is
  therefore either (i) coverage measured and shown to degrade under shift, quantified, or (ii) a
  shift-aware variant (weighted or Mondrian conformal, per-group calibration). Stating that
  tension openly is the natural bridge from Paper 2 to Paper 3.
- **`hirschfeld2020uncertainty` — Uncertainty Quantification Using Neural Networks for Molecular
  Property Prediction** (*JCIM* 60(8), 3770–3780, 2020) — abstract read this session via PubMed
  ([DOI](https://doi.org/10.1021/acs.jcim.0c00502)). Systematic comparison of UQ methods on **five
  regression datasets** with multiple metrics; conclusion: **no method is unequivocally superior
  and none produces a reliable ranking of errors across datasets**, though the paper closes with a
  practical recommendation. For us: promise a comparison and a decision-relevant metric in
  Chapter 5, not a winner.
- **`amini2020evidential` — Deep Evidential Regression** (NeurIPS 2020, arXiv:1910.02600). One
  forward pass yields an aleatoric/epistemic split by predicting the parameters of an evidential
  prior. The cheapest route to the proposal's "two kinds of uncertainty"; sensitive to its
  regularisation coefficient, and it should be checked against a deep-ensemble baseline, which
  usually wins in the molecular-property literature.
- **`sundararajan2017ig` — Axiomatic Attribution for Deep Networks / Integrated Gradients**
  (ICML 2017, arXiv:1703.01365). Path-integral attribution satisfying sensitivity and
  implementation-invariance; the baseline any "causal attribution" must beat, and the source of
  the axiomatic argument for *why* attention weights are not an explanation.
- **`ying2019gnnexplainer` — GNNExplainer** (NeurIPS 2019, arXiv:1903.03894). Learns a compact
  subgraph + feature mask maximising mutual information with the prediction; the graph-attribution
  baseline. Note that DIR and GSAT (§5.3) *build* the rationale into the model, which is the more
  defensible design for Paper 3 — explanations the model actually used, rather than a post-hoc
  story. `miao2022gsat` reports up to +20% interpretation AUC over post-hoc methods.

## 8. Synthesis I — what the field has actually established

### 8.1 Six findings that are now well supported

1. **In-domain performance is saturated and uninformative.** Between modern multi-view models the
   margins are tenths of a percent: TriDTI beats the best baseline by **0.24–0.88%** AUROC
   (`yun2026tridti`), MSI-DTI by ≈0.004 AUC (`zhao2024msidti`), HMBVIP by 0.002 MSE over DTIAM
   (`yang2025hmbvip`). Surveys report hybrid architectures at AUROC 0.979
   (`panahandeh2026review`); MINDG reports 0.993 on class-balanced DAVIS (`yang2024mindg`).
   A random-split table can no longer separate a good model from a lucky one.
2. **Every model degrades sharply under entity shift, and the ordering of difficulty is
   consistent:** warm < cold-drug ≈ cold-target < scaffold < cold-both.

   | Source | Dataset | Metric | Warm | Cold-drug | Cold-target | Scaffold | Cold-both |
   |---|---|---|---|---|---|---|---|
   | `zhou2026pcimdta` | DAVIS | MSE ↓ | 0.188 | 0.253 | 0.286 | 0.309 | 0.334 |
   | `zhou2026pcimdta` | BindingDB-Kd | MSE ↓ | 0.419 | 0.438 | 0.426 | 0.456 | 0.481 |
   | `guo2026lnmgat` | DAVIS | AUPR ↑ | 0.841 | 0.648 | 0.662 | — | 0.624 |
   | `guo2026lnmgat` | BindingDB | AUPR ↑ | 0.923 | 0.916 | 0.705 | — | 0.684 |
   | `yun2026tridti` | DAVIS | AUPRC ↑ | 0.761 | 0.335 | 0.633 | — | 0.420 |
   | `zhang2026contrastive` | DrugBank | AUC ↑ | 0.921 | 0.824 | 0.717 | — | 0.631 |
   | `yang2025hmbvip` | BindingDB | MSE ↓ | 0.260 | 0.270 | 0.274 | — | 0.310 |

   (Each cell is that paper's own best model; naming differs — see §8.3.)
3. **Cross-domain / dual shift is a different and far harder regime than cold start.** The sharpest
   single data point: **DrugBAN goes from AUROC 0.960 in-domain on BindingDB to 0.575 under its own
   clustering-based cross-domain split — about chance — and CDAN recovers only ~3 points, to 0.604**
   (`bai2023drugban`). Alongside it: MMDG-DTI, purpose-built for domain generalisation, falls to
   0.652 AUROC transferring into BindingDB and 0.575–0.708 between DAVIS and KIBA
   (`hua2025mmdgdti`); MSI-DTI's independent test set drops every method to AUC 0.48–0.68
   (`zhao2024msidti`); MlanDTI's clustering split puts the best model at 0.657 on BindingDB
   (`xie2024mlandti`); DrugOOD: ID AUC 89.6 → OOD 72.0 (`ji2022drugood`); and under **dual**
   (drug + protein) shift the *ranking of architectures reverses*, Kendall τ = −0.55, with RMSE
   rising from ≈0.95 to ≈1.32 (`chung2026beyond`).
4. **AUROC hides what AUPRC shows.** iNGNN-DTI gains 2 AUROC points and **23.8% relative AUPRC**
   (0.382 → 0.473) on DAVIS (`sun2024ingnndti`); LNMGAT's AUROC stays 0.91–0.96 across every
   cold-start cell while its AUPR falls 0.92 → 0.62 (`guo2026lnmgat`). With ~5% positives on
   DAVIS/BindingDB, **AUPRC is the primary metric** and AUROC is a sanity check — as
   `ahmad2026ml` also recommends.
5. **Dataset artifacts, not only distribution shift, explain much of the failure.** Shortcut
   learning from drug-identity imbalance in BindingDB (`xie2024mlandti`); unverified negatives and
   negative-sampling bias (`guo2026lnmgat`); leakage, redundancy and applicability-domain gaps that
   "can change AUROC by double-digit percentage points and often reverse leaderboard orderings"
   (`ahmad2026ml` §4.3); seven leakage questions (`bernett2024leakage`). Any invariance claim must
   be defended against the simpler explanation "the split or the negatives changed".
6. **On realistic drug OOD data, invariance methods currently buy about one AUC point over a
   tuned ERM — not ten percent.** On DrugOOD LBAP core-IC50 (`chen2022ciga` Table 2, AUC×100):
   ERM 71.79 / 68.85 / 66.70 on assay / scaffold / size; IRM 72.12 / 68.69 / 66.54; V-REx
   72.05 / 68.92 / 66.33; IB-IRM 72.50 / 68.50 / 66.64; **CIGAv2 73.17 / 69.70 / 67.78**; and the
   **IID oracle 85.56 / 84.71 / 85.83**. DIR is *below* ERM (68.25 / 63.91 / 60.40). DrugOOD's own
   benchmark reached the same conclusion independently (`ji2022drugood`), DomainBed reached it in
   general (`gulrajani2021domainbed`), and Rosenfeld explains why (`rosenfeld2021risks`). This is
   the most consequential finding in the report for the dissertation's plan — see §9.

### 8.2 The standard baseline sets

**DTA regression (DAVIS / KIBA; MSE ↓, CI ↑).** Classical: KronRLS, SimBoost. Sequence: DeepDTA,
WideDTA, AttentionDTA. Graph: GraphDTA, DGraphDTA, WGNN-DTA, GSAML-DTA, MGraphDTA. Recent strong:
CASTER-DTA, DTAP, Co-Diffusion, MvGraphDTA, DTIAM, HCAF-DTA, HMBVIP, DualPG-DTA, PCIM-DTA.
Anchor MSE on DAVIS / KIBA: DeepDTA 0.261 / 0.194 → GraphDTA 0.229 / 0.139 → DGraphDTA 0.202 /
0.126 → HCAF-DTA 0.198 / 0.122 → HMBVIP 0.210 / 0.131 → PCIM-DTA 0.188 (DAVIS, own split files) →
DualPG-DTA 0.169 / 0.138 (5-fold CV). **These are not mutually comparable** — DeepDTA fixed split
vs 5-fold CV vs PCIM-DTA's released splits — which is itself the argument for adopting one
published split suite.

**Binary DTI (BindingDB / BioSNAP / Human / DrugBank; AUROC + AUPRC).** DeepConv-DTI, MolTrans,
TransformerCPI, HyperAttentionDTI, IIFDTI, MCANet, **DrugBAN (+CDAN)**, BINDTI, SiamDTI, DLM-DTI,
DTI-LM, SP-DTI, BioT5, plus the on-disk models (iNGNN-DTI, GS-DTI, FusionDTI, MMDG-DTI, MlanDTI,
TriDTI, CLSF-DTI, MFA-DTI, MSI-DTI, LDM-DTI). In-domain BindingDB anchors from `bai2023drugban`:
SVM 0.939, RF 0.942, DeepConv-DTI 0.945, GraphDTA 0.951, MolTrans 0.952, DrugBAN 0.960 AUROC.
**Minimum credible comparison set for us:** DeepDTA and GraphDTA (sequence + graph floors),
MolTrans or TransformerCPI (transformer floor), **DrugBAN and DrugBAN+CDAN** (interpretability and
domain adaptation), **MMDG-DTI** (domain generalisation), **PCIM-DTA or HMBVIP** (cold-start state
of the art), **IRM / V-REx / Group DRO** on our own backbone (OOD objectives), and a **tuned ERM
version of our own architecture** — the last is non-negotiable after DomainBed and CIGA's table.

### 8.3 Protocol vocabulary — five settings under nine names

| Our name (adopt) | Also called | Sources |
|---|---|---|
| Warm / random | in-domain, single-domain, interaction-level random split | all |
| Cold-drug | unseen drug, cold-start drug, new drug, S2 | `zhou2026pcimdta`, `yun2026tridti`, `li2025hcafdta`, `yang2025hmbvip`, `zhang2026contrastive` |
| Cold-target | unseen protein/target, cold-start protein, S1 | same |
| Cold-both | unseen pair, pair cold-start, cold pair, unseen binding, S3/S4, dual OOD | `zhou2026pcimdta`, `yu2025gsdti`, `xie2024mlandti`, `bai2023drugban`, `chung2026beyond` |
| Scaffold-drug | Bemis–Murcko scaffold split, scaffold OOD | `zhou2026pcimdta`, `chung2026beyond`, `ji2022drugood` |
| *(further axes)* | fingerprint-cluster; protein-cluster (3-mer Jaccard); clustering-based pair split (single linkage on ECFP4 + PSC, 60%/60% of clusters as source); target-family holdout; assay split; temporal split; cross-dataset / leave-one-dataset-out | `chung2026beyond`, `bai2023drugban`, `yang2025hmbvip`, `ji2022drugood`, `hua2025mmdgdti`, `dun2026laprodta` |

**Recommended canonical suite for the whole dissertation** (one suite, three papers, so the numbers
compose):
1. **Warm** — interaction-level random, fixed seed.
2. **Cold-drug**, **Cold-target**, **Cold-both** — entity-disjoint across train/valid/test.
3. **Scaffold-drug** — Bemis–Murcko groups disjoint.
4. **Protein-cluster** — targets clustered by sequence similarity (3-mer Jaccard or MMseqs2), per
   `chung2026beyond`; this is the cell that breaks models hardest and our plan currently omits it.
5. **Cross-dataset** — DAVIS ↔ KIBA ↔ BindingDB-Kd, every direction reported.
6. Cheap and persuasive extras: **clustering-based pair split** (`bai2023drugban`, because it is
   the protocol this subfield recognises), **target-family holdout** (`yang2025hmbvip`), and a
   **temporal holdout** (`dun2026laprodta`).

Reuse `zhou2026pcimdta`'s released split files for cells 1–3 and 5 on DAVIS and BindingDB-Kd where
possible, so Paper 1's table is directly comparable to a 2026 *Bioinformatics* paper. Report
**AUPRC + AUROC** (binary) and **MSE + CI + R²/Spearman** (regression) in *every* cell, plus
**ranking stability across cells** (`chung2026beyond`) and calibration (`guo2017calibration`) once
Paper 3 starts.

## 9. Synthesis II — the genuine gaps, per paper

### Paper 1 (multi-view architecture) — crowded; the opening is mechanism and evaluation, not "more views"

- **Occupied ground.** Multi-view + adaptive decision fusion: **MINDG** (the supervisor's own
  paper: MPNN + CNN + higher-order graph attention + adaptive integration). Hierarchical
  multi-view with redundancy analysis: **HMBVIP**. Tri-modal with contrastive alignment:
  **TriDTI**. Graph + protein LM + predicted 3D + contrastive multi-task, with four cold-start
  cells and pocket interpretability: **GS-DTI**. Token-level fusion: **FusionDTI**. LM + 2D + 3D
  geometry: **LDM-DTI**. "More views, better fused" is not a contribution in 2026.
- **Real openings.**
  1. **No published DTI paper ablates the higher-order mechanisms against each other.** Multi-hop
     graph attention (MINDG), nested GNN (iNGNN-DTI), hypergraph/tree decomposition (HCAF-DTA) and
     contact-map graphs (DGraphDTA, HCAF-DTA) are each used in isolation. A head-to-head ablation
     under the §8.3 suite would make Paper 1 a reference point whichever one wins.
  2. **Fusion weights as an object of study.** HMBVIP measures view redundancy (MI, CKA); nobody
     asks whether the **fusion weights are stable under shift**. "Our adaptive fusion assigns
     stable weights across environments while fixed fusion does not" is a Paper-1 claim that also
     builds the bridge to Paper 2 — and `chung2026beyond` gives the method (ranking/stability
     analysis across regimes).
  3. **Honest protocol as a selling point.** Publish the full 5–6 cell grid with AUPRC, released
     split files and a tuned-ERM baseline. Strong 2026 papers (LDM-DTI, DualPG-DTA, MSI-DTI) still
     report random splits only, so this is cheap differentiation.
- **Settle before coding.** The MINDG delta in one written paragraph (HANDOFF step 7); and whether
  Paper 1 leads with regression (MSE/CI on DAVIS/KIBA/BindingDB-Kd) or binary classification
  (AUPRC on BindingDB/BioSNAP) — the baseline sets and metrics differ and the proposal implies both.

### Paper 2 (causal-invariant learning) — the real opening, and a real risk that must be priced in

- **The opening, stated narrowly enough to defend.** The only published "causal" DTI model is
  **CE-DTI**, which works over heterogeneous *association networks*, enforces invariance as a
  two-view statistical consistency term, is never tested on a named shift, and gains ~2% from its
  causal term versus ~6% from its fusion. Invariant graph learning (**CIGA**, and the mechanisms
  DIR/CAL/GSAT/EERM) has been applied to **ligand-based** affinity prediction on DrugOOD LBAP —
  molecules only, no protein. **Drug–target pair prediction with an explicit protein view and
  explicitly constructed environments appears unclaimed.** That is the sentence to defend, not
  "causal DTI is new".
- **The risk, with numbers (§8.1 item 6).** On DrugOOD, the best invariant method beats ERM by
  ~1 AUC point while the IID oracle is 14–19 points higher; IRM, V-REx, IB-IRM and EIIL are all
  within a point of ERM; DIR is worse. DrugOOD's own benchmark found no OOD algorithm clearly
  better than ERM; DomainBed found tuned ERM state of the art in general. So **"multi-view model +
  IRM penalty" is an experiment that has effectively been run and came out flat.** Viable routes:
  - **Mechanistic invariance instead of loss-level invariance.** Impose invariance on an
    interpretable *substructure* — causal masking / causal attention over molecular graph and
    protein regions (DIR-, CAL- or GSAT-style rationales) — rather than on a pooled embedding, and
    show the rationale is chemically sensible. This is also Paper 3's deliverable, so one mechanism
    pays twice.
  - **The protein side as the source of the gain.** `chung2026beyond` shows **target** shift, not
    chemical shift, is what breaks DTA models (RMSE 0.95 → 1.30). The invariant-graph literature
    has nothing to say about protein views. An invariance mechanism acting on the *protein* view
    (residue-level masking, family-level environments) is both novel and aimed at the cell where
    the damage actually is.
  - **Environment design as a first-class contribution.** Candidates, most to least defensible:
    **assay / measurement type** (Kd vs Ki vs IC50 vs KIBA score — justified by `tang2014kiba`,
    available ready-made in DrugOOD), **dataset of origin**, **affinity range**, **target family**,
    **scaffold cluster**. Few, well-separated, mechanistically meaningful environments
    (`rosenfeld2021risks`) beat many arbitrary ones. Write down the assumed SCM (`chen2022ciga` is
    the template) and say which shift type each environment induces — covariate or concept
    (`gui2022good`).
  - **Baselines and reporting.** Tuned ERM, IRM, **V-REx**, Group DRO, CIGA (and MMDG-DTI as the
    DTI-specific DG competitor); state the model-selection rule (ID or OOD validation); report
    **ranking stability across cells**, not one favourable cell; and control for the simpler
    explanations — negative-sampling bias (`guo2026lnmgat`), drug-identity shortcuts
    (`xie2024mlandti`), leakage (`bernett2024leakage`).
- **The proposal's ">10% OOD gain" target needs restating.** Nothing published supports a 10% gain
  from invariance on drug data. It is plausible only where baselines are weak and headroom is
  large: cold-both (AUPRC 0.33–0.68), cross-dataset (AUROC 0.57–0.70), protein-cluster (RMSE 1.30).
  Chapter 4 should name the cells the target refers to — or, better, state the target as
  **"closing a stated fraction of the gap between OOD and the IID oracle"**, which is how CIGA's
  table frames it and is much harder to dismiss.

### Paper 3 (interpretability, uncertainty, calibration) — empty shelf, clearest contribution

- **What exists in DTI today.** Attention maps over atoms/residues (FusionDTI, iNGNN-DTI, LDM-DTI,
  DrugBAN), binding-pocket localisation checked against docking (GS-DTI, iNGNN-DTI), one wet-lab
  validated case study (DualPG-DTA), and screening metrics (EF5%/EF10%, hit rate) in HMBVIP alone.
  **Nothing on disk or in the reading list reports calibration (ECE) or conformal coverage for a
  DTI model — and nothing reports either under distribution shift.**
- **The contribution that is sitting there.** "Reliability of DTI predictions under distribution
  shift": take the Paper 2 model and report, per shift cell, (i) ECE and reliability diagrams
  before and after temperature scaling, (ii) conformal coverage versus nominal, where
  exchangeability is *known* to be violated (`angelopoulos2021conformal`), and (iii) a
  decision-relevant readout — enrichment at k, or hit rate after deferring low-confidence
  predictions. That combination appears unclaimed in DTI and follows directly from Papers 1–2.
  `dir`'s observation that **spurious classifiers are over-confident** (`wu2022dir`) gives Paper 3
  a causal hypothesis to test, not just a measurement: *does* causal-invariant training improve
  calibration under shift?
- **Attribution must be compared, not asserted.** Baselines: Integrated Gradients
  (`sundararajan2017ig`), GNNExplainer (`ying2019gnnexplainer`), GSAT (`miao2022gsat`) and raw
  attention; validation targets: docking poses and known binding sites (as in iNGNN-DTI, GS-DTI)
  and pocket-overlap metrics, which `ahmad2026ml` explicitly recommends over saliency pictures.
- **Expectation management.** `hirschfeld2020uncertainty` found no UQ method uniformly best and no
  reliable error ranking across datasets. Promise a comparison with a decision-centric metric, not
  a winner.

## 10. What to read next, and what is still missing

**The literature folder is now nearly complete.** 28 of the 32 reading-list papers arrived in
`papers/04_causal-invariant/`, `papers/05_benchmarks-baselines/` and
`papers/06_reliability-calibration/` on 2026-12-09 at 06:59, so sections A, B, C and E of
`READING_LIST.md` are fully on disk and section D is missing four.

**Still to obtain (4):** `davis2011comprehensive` (Nat. Biotechnol. 2011),
`tang2014kiba` (JCIM 2014), `nguyen2021graphdta` (Bioinformatics 2021), `bernett2024leakage`
(Nat. Methods 2024). The first three are needed to write the data section; the fourth is a
two-page checklist.

**Reading order, highest value first:**
1. **`ji2022drugood` DrugOOD** — decides Paper 2's environments *and* tells us whether the planned
   objective has already failed on this data. Read before writing Chapter 4. Pair it with
   **`chen2022ciga` CIGA** §5 (the DrugOOD table in §8.1 item 6) so the expected effect size is
   calibrated before any code is written.
2. **`chung2026beyond` Beyond Random Splits** — the premise, the protein-cluster and dual-OOD
   splits, and the ranking-stability requirement. Short paper, 4k words.
3. **`bai2023drugban` DrugBAN** — the baseline, the clustering-based split recipe, and the
   0.960 → 0.575 motivation number. Needed by all three papers.
4. **`rosenfeld2021risks`** + **`gulrajani2021domainbed`** together — before fixing the environment
   design and the model-selection rule.
5. **`sui2022cal` CAL** and **`wu2022dir` DIR**, then **`miao2022gsat` GSAT** — the three
   candidate mechanisms for "causal masking"/"causal attention"; GSAT doubles as Paper 3's
   attribution method, and DIR's under-performance on DrugOOD is a warning to understand first.
6. **`zhou2026pcimdta` split files** (github.com/1322469934/PCIM-DTA) — not reading, but the single
   highest-value download: it makes our numbers comparable to a published table.
7. **`ozturk2018deepdta`, `huang2021tdc`, `gilson2016bindingdb`** (all on disk) — needed to answer
   the five open questions in `data/README.md`, which is step 1 of the HANDOFF plan. Checking
   whether `data/raw/` is a TDC export is a 20-minute job that unblocks the loader work.
8. Paper 3's set (`guo2017calibration`, `angelopoulos2021conformal`, `amini2020evidential`,
   `sundararajan2017ig`, `ying2019gnnexplainer`) — can wait until Chapter 5, with the exception of
   GSAT above.

## 11. Corrections, verification and bookkeeping

**Citation keys.** All **52** keys used in this document were checked against
`BIBLIOGRAPHY.bib` programmatically: every key cited here exists in the file, and every entry in
the file is cited here. No key resolves to nothing, and nothing in the bibliography is orphaned.

**Already fixed by the second-pass session (verified, no action needed).** While this review was
being written, a session running locally on the Mac downloaded 28 reading-list PDFs and updated
the bookkeeping. Checked and confirmed:
- `papers/INVENTORY.md` now reads "49 PDFs on disk (48 distinct articles + 1 duplicate)" with rows
  and a "Source" column for the new 04/05/06 files, and it records that the earlier header's
  "22/21" count was itself a recount error. The folder counts match: 3 / 9 / 3 / 5 / 17 / 5 / 6
  plus one duplicate.
- `BIBLIOGRAPHY.bib` now contains the five entries that `READING_LIST.md` previously referred to
  by title only — `rosenfeld2021risks` (arXiv:2010.05761), `gulrajani2021domainbed`
  (arXiv:2007.01434), `sagawa2020groupdro` (arXiv:1911.08731), `sundararajan2017ig`
  (arXiv:1703.01365), `ying2019gnnexplainer` (arXiv:1903.03894). All five IDs were independently
  verified in this session too.
- `READING_LIST.md` is now down to the four papers still missing, with target filenames.
- `handoff/HANDOFF.md`, `PROGRESS_LOG.md`, `DECISIONS.md` (D-6, D-7, D-8) and `literature/README.md`
  are updated, and the folder is now a git repository pushed to a private GitHub repo, with the
  convention that work happens on branches and merges through pull requests (D-7).

**Found while writing this review (new).**
1. **FusionDTI's table captions contradict its prose.** In arXiv:2406.01651v4 the tables labelled
   "in-domain" carry the ≈0.68 AUROC numbers and those labelled "cross-domain" the ≈0.99 numbers,
   while the prose states in-domain BindingDB AUROC 0.989 and cross-domain 0.675. Cite the prose
   value and name the setting explicitly (§2).
2. **CE-DTI's own cold-start tables show a baseline ahead of it on AUROC.** EEG-DTI beats CE-DTI on
   AUROC in both the drug (0.9594 vs 0.9548) and target (0.9449 vs 0.9404) cold-start cells, while
   CE-DTI leads on accuracy. Quote both metrics when positioning against it (§5.1).
3. **The published effect size of invariance on drug data is ~1 AUC point, not 10%** (`chen2022ciga`
   Table 2, reproduced in §8.1 item 6). This is the finding most likely to change the plan: the
   proposal's ">10% gain in OOD settings" should be restated, either as the hardest cells only or
   as a fraction of the OOD→IID-oracle gap (§9, Paper 2).
4. **A split axis is missing from the plan**: protein-cluster (sequence-similarity) shift, which
   `chung2026beyond` shows is where DTA models actually break (RMSE 0.95 → 1.30) and where
   architecture rankings reverse (§8.3).
5. **The proposal's unverifiable references [16]–[29] are still unverifiable**, but the real
   literature on exactly those topics is now on disk (`arjovsky2019irm`, `krueger2021rex`,
   `wu2022eerm`, `chen2022ciga`, `qiao2024cedti`), so each can be *replaced* rather than removed
   before the defence.
6. **Open question for Hussen, still blocking the loader:** are the three CSVs in `data/raw/`
   Therapeutics Data Commons exports, and if so which version? `huang2021tdc` is now on disk and
   TDC ships named split functions, so confirming this resolves two of the five open questions in
   `data/README.md` and fixes the label conventions before any code is written.

**Two housekeeping notes from this session.**
- **This file is not committed.** File deletion is still blocked for remote sessions in this folder,
  and `git commit`/`git add` need to create and remove `.git/*.lock`, so git was deliberately not
  run from here — a half-completed git write would leave a lock file and wedge later git commands
  (the original reason for D-3). Commit `literature/LITERATURE_REVIEW.md` from the Mac, on a
  branch, per D-7.
- A zero-byte probe file used to test whether deletion is permitted could not be removed and was
  moved to `_to_delete/.deltest_claude`. Delete that folder locally when convenient; nothing else
  in the folder was touched except the files listed in today's `PROGRESS_LOG.md` entry.
