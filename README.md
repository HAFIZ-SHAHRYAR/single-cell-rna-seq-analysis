# Human PBMC single-cell RNA-seq analysis

**Research question:** Which broad immune cell populations can be distinguished in the 10x Genomics PBMC 3k dataset using unsupervised clustering and marker-gene expression?

[View the notebook and figures](notebooks/01_PBMC_scRNAseq_Analysis.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/HAFIZ-SHAHRYAR/single-cell-rna-seq-analysis/blob/main/notebooks/01_PBMC_scRNAseq_Analysis.ipynb)

## Results from the saved run

The notebook loaded 2,700 cells and retained 2,638 after quality control. Leiden clustering identified six groups, which were provisionally annotated using marker expression.

| Provisional cluster label | Cells |
| --- | ---: |
| T cells | 1,184 |
| Classical monocytes | 639 |
| Cytotoxic lymphocytes | 421 |
| B cells | 345 |
| Dendritic cells | 36 |
| Platelets | 13 |

See section 9 of the notebook for the annotated UMAP and marker dot plot. Sections 10–13 explore heterogeneity within the cytotoxic lymphocyte cluster.

## Run the analysis

1. Open the notebook in a fresh Google Colab runtime.
2. Run the package installation cell, then execute the notebook in order through section 14. The notebook downloads the public filtered gene-expression matrix from 10x Genomics.
3. Find the annotated AnnData file, cell counts, and exploratory comparison tables in the runtime’s `results/` directory. The optional final code cell downloads the CSVs.

The workflow uses Scanpy with AnnData. It preserves raw counts in a separate layer and uses scaled highly variable genes for PCA and clustering. Marker ranking uses unscaled, log-normalized expression. The saved runtime reports NumPy 2.4.6, while the installation cell specifies 2.2.6. Record the resolved versions when rerunning.

## Interpretation

Cluster labels are provisional and depend on the marker panels and analysis settings. The cytotoxic cluster split uses CD3D detection, so low expression or dropout can affect candidate assignments. Because CD3D defines the split, CD3D enrichment in the resulting comparison cannot validate those labels. The cell-level comparisons summarize patterns in this dataset and do not support donor-level inference.

## Author

Hafiz Shahryar
