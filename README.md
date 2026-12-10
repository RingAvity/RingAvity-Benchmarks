<div align="center">

<h1>RingAvity-Benchmarks</h1>

<p><strong>Reproducible Computational Benchmarks, Live Crossref Citation Audits, and Structural Validation Datasets (E1–E7)</strong></p>

<p>
  <a href="https://doi.org/10.5281/zenodo.24897747"><img src="https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.24897747-1D4E89?style=for-the-badge&logo=zenodo&logoColor=white" alt="Zenodo DOI"></a>
  <a href="https://ringavity.github.io/RingAvity-Benchmarks/"><img src="https://img.shields.io/badge/Interactive%20Viewer-GitHub%20Pages-2D6A4F?style=for-the-badge&logo=githubpages&logoColor=white" alt="GitHub Pages Viewer"></a>
  <a href="https://github.com/RingAvity/RingAvity"><img src="https://img.shields.io/badge/Main%20Platform-RingAvity-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="RingAvity Main"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Data%20License-CC%20BY%204.0-334155?style=for-the-badge" alt="License"></a>
</p>

</div>

---

## Quick Access

- **Interactive Academic Data Preview:** [https://ringavity.github.io/RingAvity-Benchmarks/](https://ringavity.github.io/RingAvity-Benchmarks/)
- **Formatted Supplementary Workbook:** [`RingAvity_Supplementary_Tables.xlsx`](RingAvity_Supplementary_Tables.xlsx) (10 formatted three-line academic sheets covering Tables S1–S7)
- **Full Raw Archive (24 Sanitized LLM Logs + 110 Boltz-2.1 3D Complexes):** [https://doi.org/10.5281/zenodo.24897747](https://doi.org/10.5281/zenodo.24897747)

---

## Visual Summary

<div align="center">
  <img src="assets/Fig3_12System_QA_and_Citation_Audit.png" alt="12-System Stratified QA and Crossref DOI Audit" width="94%">
  <br><br>
  <img src="assets/Fig4_Paired_Gain_Design80_and_Cost.png" alt="Paired Gain, Design80 Feasibility and API Cost" width="94%">
  <br><br>
  <img src="assets/Fig7_E4_HoloApo_and_E5_Real_MD_Trajectories.png" alt="E4 Holo vs Apo and E5 AtPAL1 MD Trajectories" width="94%">
</div>

---

## Supplementary Tables Index (`csv/`)

| Table | File | Scope | Key Headline Metrics |
|---|---|---|---|
| **Table S1** | [`Table_S1_E1_Retrieval_Ablation.csv`](csv/Table_S1_E1_Retrieval_Ablation.csv) | E1 Retrieval Ablation (`n = 100`) | Recall@5: `26.0%` (BM25) &rarr; `47.0%` (Hybrid) &rarr; **`86.0%`** overall / **`100.0%`** long-tail (MRR@5 `0.793`) |
| **Table S2** | [`Table_S2_E2_E3_12System_Benchmark.csv`](csv/Table_S2_E2_E3_12System_Benchmark.csv) | E2 & E3 12-System Master Table (`5,280` calls) | RingAvity Qwen4-Max **`89.7%`** grounded QA, **`99.1%`** valid DOI, **`100.0%`** Design80 (`$0.72`); 27B **`75.3%`** (`$0.15`) |
| **Table S3** | [`Table_S3_E2_Citation_Year_Distribution.csv`](csv/Table_S3_E2_Citation_Year_Distribution.csv) | 2000–2026 Crossref Freshness Audit | **`79–117`** valid 2025–2026 DOIs across RingAvity tiers vs. **`0`** across all 7 standalone LLMs |
| **Table S4** | [`Table_S4_E4_Holo_vs_Apo_25Enzymes.csv`](csv/Table_S4_E4_Holo_vs_Apo_25Enzymes.csv) | E4 Paired Holo vs. Apo (`n = 25` plant crystals) | Boltz-2.1 median RMSD **`0.707 vs. 1.250 Å`** (*P* = `0.00135`); cofactor clash **`0.0% vs. 32.0%`** (GNINA `0.0% vs. 48.0%`) |
| **Table S5** | [`Table_S5_E5_AtPAL1_Homotetramer_MD.csv`](csv/Table_S5_E5_AtPAL1_Homotetramer_MD.csv) | E5 AtPAL1 Homotetramer MD (`8` constructs &times; `450 ps`) | Lead **A6**: pLDDT **`0.951`**, GNINA **`−7.73`**, **`31.6%` NAC** vs. **C0 WT** (`0.0%`) & **A7 Decoy** (`−8.05` &rarr; `0.9%`) |
| **Table S6a/b** | [`Table_S6a_E6_ProteinGym_PerEnzyme.csv`](csv/Table_S6a_E6_ProteinGym_PerEnzyme.csv) · [`Table_S6b_E6_ProteinGym_500Variants.csv`](csv/Table_S6b_E6_ProteinGym_500Variants.csv) | E6 ProteinGym v1.0 (`500` variants / `20` enzymes) | Pocket (&le;10 Å) GNINA **7.5&times;** surge (**&rho; = `+0.350`**, *P* = `0.00048`); Distal (&gt;10 Å) core burial (**&rho; = `−0.303`**) |
| **Table S7** | [`Table_S7_E7_CatPred_OOD_102Complexes.csv`](csv/Table_S7_E7_CatPred_OOD_102Complexes.csv) | E7 CatPred OOD (`102` complexes; `59 Km`) | Cross-family zero-shot p*K*<sub>m</sub> Spearman **&rho; = `+0.390`** (*P* = `0.0022`), Pearson ***r* = `+0.388`** (*P* = `0.0024`) |

---

## Citation

```bibtex
@dataset{wu_xu_zhao_2026_ringavity,
  author       = {Wu, Yaqi and Xu, Yuan and Zhao, Kai},
  title        = {RingAvity Benchmarks (E1--E7): Knowledge-Grounded Plant Aromatic Enzyme Discovery and Redesign},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24897747},
  url          = {https://doi.org/10.5281/zenodo.24897747}
}
```
