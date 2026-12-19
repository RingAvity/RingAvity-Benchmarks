# RingAvity Benchmark Archive & Supplementary Data (v2.0.0)

**Manuscript**: *RingAvity: A self-verifying agent harness for plant benzenoid/phenylpropanoid enzyme discovery and rational design*

**Authors**: **Yaqi Wu**<sup>1†</sup> <a href="https://orcid.org/0009-0002-4357-1324" title="ORCID: 0009-0002-4357-1324"><img src="assets/orcid.svg" alt="ORCID" width="14" height="14"></a>, **Yuan Xu**<sup>2†</sup> <a href="https://orcid.org/0009-0007-7651-4226" title="ORCID: 0009-0007-7651-4226"><img src="assets/orcid.svg" alt="ORCID" width="14" height="14"></a>, **Shengyu Jia**<sup>1†</sup>, **Yuzhen Zhou**<sup>3</sup>, **Kai Zhao**<sup>1\*</sup> <a href="https://orcid.org/0000-0003-0468-2128" title="ORCID: 0000-0003-0468-2128"><img src="assets/orcid.svg" alt="ORCID" width="14" height="14"></a>

- ¹ Fujian Key Laboratory of Developmental and Neural Biology, College of Life Sciences, Fujian Normal University, Fuzhou 350117, China
- ² College of Computer and Cyber Security, Fujian Normal University, Fuzhou 350117, China
- ³ The Cross-Strait Scientific and Technological Innovation Hub of Flower Industry, National Long Term Scientific Research Base for Fujian Orchid Conservation, The Innovation and Application Engineering Technology Research Center of Ornamental Plant Germplasm Resources in Fujian Province, College of Landscape Architecture and Art, Fujian Agriculture and Forestry University, Fuzhou 350002, China
- † Equal contribution · * Corresponding author: `zhaokai@fjnu.edu.cn`

**Links**:
- Web Workbench: https://ringavity.org
- Platform Repository: https://github.com/RingAvity/RingAvity
- Benchmark Repository: https://github.com/RingAvity/RingAvity-Benchmarks
- Zenodo Archive DOI: https://doi.org/10.5281/zenodo.24897747
- GPU Runtime Container: https://github.com/RingAvity/RingAvity/pkgs/container/runtime
- Licenses: **CC-BY-4.0** (Benchmark Data) · **MIT** (Core Platform & Runtime) · **Apache-2.0** (Desktop Workbench)

## Contents (Tables S1–S8 & Supplementary Materials)

| File | Description |
|---|---|
| `Supplementary_Materials.docx` | Supplementary Figure S1 (vector), explicit-MD & GFN2-xTB protocols, and Supplementary Table index |
| `Figure_S1.pdf` | Publication-ready vector Supplementary Figure S1 (E1 retrieval, E4 holo/apo RMSD, AtPAL1 triage, 4-GPU throughput) |
| `Supplementary_Tables_S1_to_S8.xlsx` | Complete 12-sheet workbook covering E1–E8 and measured BAHD explicit-MD/xTB controls |
| `RingAvity_Benchmarks_Preview.html` / `preview.html` | Self-contained interactive benchmark viewer (E1–E8 & BAHD MD/xTB) |
| `csv/Table_S1_E1_Retrieval_Ablation.csv` | E1 retrieval ablation across 100 stratified plant benzenoid/phenylpropanoid enzyme queries (59,772 articles; 185,679 PMN+Rhea reactions) |
| `csv/Table_S2_E2_E3_12System_Benchmark.csv` | E2/E3 12-system blind-judge QA, live 2000–2026 Crossref DOI verification, 80-target feasibility, and API cost |
| `csv/Table_S3a_E2_QA360_Questions.csv` | 360 stratified plant benzenoid/phenylpropanoid enzyme QA benchmark items (High ≥17, Medium 3–14, Long-Tail 1–2 corpus docs) |
| `csv/Table_S3b_E3_Design80_Targets.csv` | 80 five-axis plant benzenoid/phenylpropanoid enzyme redesign targets |
| `csv/Table_S4_E4_Holo_vs_Apo_25Enzymes.csv` | E4 paired Boltz-2.1 holo vs apo co-folding & GNINA v1.1 redocking across 25 cofactor-dependent plant crystals |
| `csv/Table_S5_E5_AtPAL1_Homotetramer_MD.csv` | E5 3 × 150 ps OpenMM 8.4 homotetramer MD-NAC screening on *Arabidopsis thaliana* AtPAL1 (`UniProt P35510`) |
| `csv/Table_S6a_E6_ProteinGym_500Variants.csv` | E6 zero-shot structural/dynamic scores across 500 ProteinGym v1.0 variants |
| `csv/Table_S6b_E6_ProteinGym_PerEnzyme.csv` | E6 per-enzyme and spatial-regime (≤10 Å pocket vs >10 Å distal) summary across 20 enzyme families |
| `csv/Table_S7_E7_CatPred_OOD_102Complexes.csv` | E7 OOD cross-family kinetic benchmark (103 records across 102 unique CatPred complexes spanning 79 unique EC numbers across EC classes 1–4; 59 pKm split, Spearman ρ = +0.391) |
| `csv/Table_S8a_E8_MultiRound_Ablation.csv` | E8 multi-round harness workflow ablation across 12 enzyme redesign tasks |
| `csv/Table_S8b_JsBEAT1_18Var_Short_vs_40ns.csv` | Measured 20 ps implicit-MD vs 40 ns explicit TIP3P ranking ablation across 18 matched JsBEAT1 variants |
| `csv/Table_S8c_BAHD_ExplicitMD_Selectivity_xTB.csv` | Complete explicit TIP3P MD (15 ns, matched 3 × 40 ns, 100 ns, 220 ns pooled), 2-PE counter-screen, MM-GBSA, GFN2-xTB (n=15), and cross-species PhCFAT/DBAT controls |
