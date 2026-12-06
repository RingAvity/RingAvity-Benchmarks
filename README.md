<div align="center">

# RingAvity-Benchmarks

**Reproducible Dry-Lab Evaluation Suite, Crossref DOI Audit, Structural Datasets & Interactive Results Explorer**

[![Platform](https://img.shields.io/badge/Platform-ringavity.org-0f766e?style=for-the-badge)](https://ringavity.org)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-475569?style=for-the-badge)](LICENSE)
[![Data: CC-BY 4.0](https://img.shields.io/badge/Datasets-CC--BY%204.0-0369a1?style=for-the-badge)](https://creativecommons.org/licenses/by/4.0/)

</div>

## Benchmark Tracks

This repository archives the evaluation protocols, scoring scripts, summary statistics, and interactive HTML viewer supporting the RingAvity manuscript (full raw structure files, trajectories, and archives hosted on Zenodo):

- **E1 · Knowledge-Graph Retrieval Ablation** (`n = 100` stratified plant aromatic queries across BM25, Dense, Hybrid, and Full KG-Rhea).
- **E2 · Stratified 360-Question Enzymology QA & Live Crossref DOI Audit** (`12` systems across `4` model scales/vendors, `2,800+` live Crossref REST API verified DOIs, chemical-normalized rule + blind LLM-as-a-Judge dual rubric).
- **E3 · 80-Target 5-Axis Structural Design Feasibility** (cofactor retention, catalytic-core protection, exact UniProt coordinate validity, and physicochemical plausibility).
- **E4 · Holo vs. Apo Active-Site Reconstruction** (`n = 25` curated plant ternary crystal assemblies evaluated with both **Boltz-2.1** and **GNINA**).
- **E5 · *AtPAL1* Homotetramer Mutagenesis Funnel** (`8` constructs x `3` replicates = `3.6 ns` OpenMM 8 CUDA MD-NAC + Boltz-2.1 + GNINA, including negative decoy rejection).
- **E6 · ProteinGym v1.0 Clean 20-Enzyme Catalytic DMS Benchmark** (`500` quantile-stratified variants across `20` genuine small-molecule enzymes).
- **E7 · CatPred-DB Out-of-Distribution (<80% identity) Kinetics Benchmark** (`102` enzyme-substrate complexes for $K_m$ and $k_{cat}$).

*(Full datasets, evaluation scripts, and interactive `preview.html` will be published upon final dry-lab completion and Zenodo DOI minting.)*
