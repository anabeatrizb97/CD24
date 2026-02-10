# Zebrahub analysis

This is an analysis of publicly available zebrafish single-cell RNA-seq data, provided by ZebraHub,
to examine macrophage expression of CD24 receptor candidate siglec-related genes in early developmental stages.

---

## Input data

Processed `.h5ad` files from 3 developmental timepoints:
- 2 dpf
- 3 dpf
- 5 dpf

These files contain:
- Normalized counts
- Cell type / cluster annotations
- Developmental stage metadata

Downloadable from: https://zebrahub.sf.czbiohub.org/data/

---

## Script

### `zebrahub_analysis_figures.py`

**Main steps:**
1. Load 2, 3, and 5 dpf `.h5ad` atlases
2. Concatenate datasets and harmonize metadata
3. Identify macrophage clsuters using canonical markers:
   - `mpeg1.1`
   - `csf1ra`
   - `csf1rb`
   - `mfap4`
4. Normalize and log-transform expression
5. Create plots

---

## Outputs

Written to the output directory:
- **Violin plot** of candidate gene expression in macrophages
- **Dot plot** summarizing expression across stages

---
## Data availability

All data used in this analysis is publicly available through ZebraHub.
This repository contains only the script required to reproduce the analyses.
Software and package versions used for the analysis are documented in the project environment file.
