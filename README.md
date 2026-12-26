# RNA-seq Differential Gene Expression: Colorectal Cancer vs Normal Colon

**Status:** In progress

## Objective
Identify genes differentially expressed between primary colorectal tumors and matched normal colon tissue.

## Dataset
GEO: GSE50760 (18 patients; normal colon, primary tumor, liver metastasis).
This project uses the normal and primary tumor samples.

## Planned Workflow
1. Load raw counts and sample metadata
2. Quality control (library size, PCA)
3. Differential expression with DESeq2 (paired design)
4. FDR correction (Benjamini-Hochberg)
5. Volcano plot and heatmap
6. Interpretation and report

## Tools
R, DESeq2, ggplot2, pheatmap, Google Colab
