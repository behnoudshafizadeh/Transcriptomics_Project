# Transcriptomics: Single Cell RNASeq Analysis

## Overview

Single-cell RNA sequencing (scRNA-seq) analysis of mouse brain tissue using 10x Visium spatial transcriptomics. Demonstrates quality control, filtering, normalization, and visualization of gene expression patterns while preserving spatial information.

---

## Dataset

**Source**: [10x Genomics Visium Mouse Brain](https://cell2location.cog.sanger.ac.uk/)

**Content**: 5 samples (ST8059048-ST8059052) in `mouse_brain_visium_data/rawdata/`

**Per Sample**:
- ~2,987 cells/spots, ~31,053 genes
- Gene expression matrices (filtered & raw HDF5)
- Spatial coordinates & tissue images

---

## Code Workflow

**Main File**: `325_Transcriptomics.ipynb`

**Key Libraries**: Scanpy, AnnData, pandas, numpy, matplotlib

**Steps**:
1. Load Visium data and gene expression matrices
2. Calculate QC metrics (total counts, gene detection, mitochondrial/ribosomal content)
3. Filter cells & genes (remove low-quality spots/genes)
4. Normalize read counts (scale to 10K counts/cell)
5. Visualize gene expression on tissue coordinates

---

## Output

**Visualizations**:
- Spatial plots of gene expression overlayed on tissue images
- QC plots (histograms, violin plots of quality metrics)
- Top expressed genes

**Key Metrics**:
- Cell-level: total_counts, n_genes_by_counts, pct_counts_mt, pct_counts_ribo
- Gene-level: n_cells_by_counts, pct_dropout_by_counts

**Data Format**: AnnData (.h5ad) storing expression matrix, cell metadata, spatial coordinates

---

## Quick Start

```bash
pip install scanpy anndata pandas numpy matplotlib seaborn
```

Update data paths in notebook and run cells sequentially. Adjust filtering thresholds as needed for your analysis.

---

## References

- Scanpy: https://scanpy.readthedocs.io/
- 10x Visium: https://www.10xgenomics.com/products/visium-spatial-gene-expression
