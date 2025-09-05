> [!IMPORTANT]
> This Recipe is Work in Progress - COMING SOON

The **scCRISPR-seq Analysis Recipe** takes you from raw count matrices to enrichment analysis results of your differentially expressed genes to characterize knockout (KO) phenotypes while providing unsupervised analyses and genome browser tracks for visualization and quality control.

```mermaid
flowchart LR;
    scrnaseq_processing_seurat-->unsupervised_analysis;
    scrnaseq_processing_seurat-->mixscape_seurat;
    mixscape_seurat-->unsupervised_analysis;
    mixscape_seurat-->dea_seurat;
    mixscape_seurat-->crossprediction;
    dea_seurat-->enrichment_analysis;
```

# Modules
The following Modules are used in this Recipe:

1. (optional) Fetch publicly available bulk ATAC-seq data (coming soon).
2. [scRNA-seq Data Processing & Visualization](https://github.com/epigen/scrnaseq_processing_seurat) for processing and preparing a Seurat object for all downstream analyses.
3. [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis) to understand and visualize similarities and variations across cells, including dimensionality reduction and cluster analysis.
4. [Perturbation Analysis using Mixscape from Seurat](https://github.com/epigen/mixscape_seurat) to identify perturbed cells from pooled (multimodal) CRISPR screens with sc/snRNA-seq read-out (scCRISPR-seq).
5. [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/) for quality control and visual analysis of genomic regions of interest (KOs) or top hits.
6. [Differential Analysis using Seurat](https://github.com/epigen/dea_seurat) to identify and visualize statistically significantly differentially expressed genes due to perturbations (e.g., KO).
7.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis) for biomedical interpretation of differential analysis results using prior knowledge.

- [ ] add pseudobulk analysis as orthogonal analysis that adds modeling capabilities

# Strategy

--- COMING SOON ---

Templates for a Methods section of a scientific publication can be found in each Module's README.

# Data

--- COMING SOON ---

# Code & Configuration

--- COMING SOON ---

# Results

--- COMING SOON ---

### 4.8 • Custom Analysis: Computational Lineage Reconstruction

*Custom script:* [`workflow/scripts/crossprediction.py`](https://github.com/epigen/MrBiomics/tree/main/workflow/scripts/crossprediction.py)

> [!NOTE]
> **The Crossprediction Method for Inferring Biological Similarity:**
> Our **crossprediction** approach is a machine learning technique designed to quantify the similarity between biological groups based on their high-dimensional molecular profiles. It employs a **Leave-One-Group-Out (LOGO)** cross-validation strategy where a multi-class classifier (e.g., logistic regression) is trained on all groups except one, and then used to predict the class probabilities of the withheld group. The resulting prediction probabilities form a similarity matrix, where a high probability of misclassification between two groups indicates a high degree of similarity.
>
> This method was first introduced by [Farlik, Halbritter, et al.](https://doi.org/10.1016/j.stem.2016.10.019) to computationally reconstruct the human hematopoietic lineage from **DNA methylation** profiles. It was later adapted by [Traxler, Reichl, et al.](https://doi.org/10.1016/j.cels.2025.101346) to infer functional relationships between gene knockouts from **scCRISPR-seq** perturbation signatures, successfully validated by identifying members of known protein complexes.