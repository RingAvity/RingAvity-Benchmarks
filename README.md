# RingAvity Benchmarks & Supplementary Data (E1–E7)

**Interactive Online Preview (GitHub Pages):** https://ringavity.github.io/RingAvity-Benchmarks/  
**Permanent Zenodo Archive (v1.0.0):** https://doi.org/10.5281/zenodo.24897747 (Concept DOI: `10.5281/zenodo.24897746`)  
**Platform Repository:** https://github.com/RingAvity/RingAvity

## Authors
- **Yuan Xu** — College of Computer and Cyber Security, Fujian Normal University ([ORCID: 0009-0007-7651-4226](https://orcid.org/0009-0007-7651-4226))
- **Kai Zhao*** — College of Life Sciences, Fujian Normal University ([ORCID: 0000-0003-0468-2128](https://orcid.org/0000-0003-0468-2128))

## Benchmark Suite Summary

| Track | Scope | Scale | Headline Measured Result | File |
| :--- | :--- | ---: | :--- | :--- |
| **E1** | Retrieval ablation | 100 queries | Recall@5: BM25 26.0% -> Hybrid 47.0% -> **Full KG 86.0%** (Long-Tail **100.0%**, MRR@5 0.793) | `csv/Table_S1_E1_Retrieval_Ablation.csv` |
| **E2** | 12-system stratified QA & DOI audit | 4,320 calls | RingAvity reaches **88.1–89.7%** Grounded QA on flagship models and lifts 27B open-weight Qwen3.8 from 0.0% to **75.3%** (+75.3 pp); **99.1–100.0%** Crossref-valid DOIs; 79–117 valid 2025–2026 citations | `csv/Table_S2_E2_E3_12System_Benchmark.csv` |
| **E3** | 80-target 5-axis enzyme redesign | 960 designs | **97.5–100.0%** feasible with 0 catalytic-core violations across all 4 backbones (vs 0.0–2.5% standalone LLMs) | `csv/Table_S2_E2_E3_12System_Benchmark.csv` |
| **E4** | Paired Holo vs Apo plant crystal benchmark | 25 enzymes | Boltz-2.1 Holo median RMSD **0.707 A vs 1.250 A** (p = 0.00135), cofactor clash **0.0% vs 32.0%** (GNINA 0.0% vs 48.0%) | `csv/Table_S4_E4_Holo_vs_Apo_25Enzymes.csv` |
| **E5** | AtPAL1 homotetramer MD-NAC | 8 variants, 3.6 ns | **A6** ranks #1 (NAC **31.6%**, WT 0.0%); static-docking decoy **A7** rejected by MD-NAC (0.89%) | `csv/Table_S5_E5_AtPAL1_Homotetramer_MD.csv` |
| **E6** | ProteinGym v1.0 zero-shot DMS | 500 variants / 20 enzymes | Holo geometry + GNINA mean rho **+0.264** (vs pLDDT -0.029); inside catalytic pocket <=10 A GNINA surges 7.5x to **rho = +0.350** (p = 0.00048) | `csv/Table_S6a_E6_ProteinGym_500Variants.csv` |
| **E7** | CatPred OOD cross-family kinetics | 102 complexes | Boltz-2.1 Holo zero-shot OOD *pKm* **rho = +0.390** (p = 0.0022) | `csv/Table_S7_E7_CatPred_OOD_102Complexes.csv` |

## Files in This Repository
- `index.html` / `preview.html` — Self-contained academic benchmark browser (also served via GitHub Pages).
- `RingAvity_Supplementary_Tables.xlsx` — Publication-formatted multi-sheet Supplementary Tables S1–S7.
- `csv/` — Machine-readable UTF-8 CSV exports for every table.
- `CITATION.cff` — Standard citation metadata.

## License
Benchmark datasets and supplementary tables are released under **CC-BY-4.0**. Evaluation scripts and HTML preview code are released under the **MIT License**.
