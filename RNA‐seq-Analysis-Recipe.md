The **RNA-seq Analysis Recipe** takes you from unaligned (raw) BAM files derived from a bulk RNA-seq experiment to enrichment analysis results of differentially expressed genes while providing genome browser tracks for quality control, comprehensive reporting on processing and unsupervised analyses.

## 1 • Objective

We want to identify the unique **gene signatures** and **biological pathways** that define 13 distinct cell types within the human hematopoietic system. We will re-analyze a published RNA-seq dataset from [Corces et al. (2016)](https://www.nature.com/articles/ng.3646), which we call `CorcesRNA`, to demonstrate a reproducible and modular analysis workflow. Below we provide a complete guide for analyzing this dataset, starting from retrieving raw sequence files and culminating in the identification of cell-type-specific gene signatures, enrichments and the computational reconstruction of hematopoietic lineage.

> [!IMPORTANT]
> **Why:** Understanding hematopoiesis—the formation of blood cellular components—is crucial for immunology, cancer research, and regenerative medicine. By identifying the key marker genes for each cell type, we can develop better diagnostic markers and therapeutic targets.

At the end of this tutorial, you will have a clear understanding of the scientific goals and the biological context of the analysis.

> [!NOTE]
> **Checkpoint:** You have looked at the original [Corces et al. paper](https://doi.org/10.1038/ng.3646) and understand the basic principles of human hematopoiesis.

```mermaid
flowchart LR;
    fetch_ngs-->rnaseq_pipeline;
    rnaseq_pipeline-->genome_tracks;
    rnaseq_pipeline-->spilterlize_integrate;
    spilterlize_integrate-->unsupervised_analysis;
    spilterlize_integrate-->dea_limma;
    dea_limma-->enrichment_analysis;
    spilterlize_integrate-->reconstruct_lineage;
```

# Strategy & Modules
To build this [Recipe](https://github.com/epigen/MrBiomics#-recipe) and achieve our goal we have created a workflow consisting of MrBiomics [Modules](https://github.com/epigen/MrBiomics#-modules) and custom rules. Concretely, we use ...

1. [Fetch NGS](https://github.com/epigen/fetch_ngs) to download publicly available bulk RNA-seq data;
2. [RNA-seq pipeline](https://github.com/epigen/rnaseq_pipeline) to quantify gene expression, resulting in count matrices and annotations;
3. [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/) for quality control, visual analysis of genomic regions of interest and top hits form downstream analyses;
4. [<ins>Sp</ins>lit, F<ins>ilter</ins>, Norma<ins>lize</ins> and <ins>Integrate</ins> Sequencing Data](https://github.com/epigen/spilterlize_integrate/) for downstream analysis steps;
5. [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis) for quality control and to understand and visualize similarities and variations between samples;
6. [Differential Analysis with limma](https://github.com/epigen/dea_limma) to identify and visualize statistically significant genes that differ between sample groups using linear models;
7.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis) for biomedical interpretation of differential analysis results using prior knowledge;
8. [Crossprediction analysis](https://github.com/epigen/MrBiomics/blob/main/workflow/scripts/crossprediction.py) to computationally reconstruct human hematopoietic lineage.

# Code & Configuration
To achieve our goal we do not need to provide or write any additional code. All required analyses are supported by the modules and custom script listed above.

* Configuration and annotation
  * The workflow's main configuration file pointing to the analysis config files in the section `CorcesRNA` [config/config.yaml](https://github.com/epigen/MrBiomics/tree/main/config/config.yaml)
  * Dataset and analysis specific configuration and annotation files: [config/CorcesRNA/](https://github.com/epigen/MrBiomics/tree/main/config/CorcesRNA)
* The dedicated Snakefile for the workflow [workflow/rules/CorcesRNA.smk](https://github.com/epigen/MrBiomics/tree/main/workflow/rules/CorcesRNA.smk)
* Custom scripts for ...
  * lineage reconstruction using crossprediction [workflow/scripts/crossprediction.py](https://github.com/epigen/MrBiomics/tree/main/workflow/scripts/crossprediction.py)
  * beautiful plots [workflow/scripts/CorcesRNA_figures.R](https://github.com/epigen/MrBiomics/tree/main/workflow/scripts/CorcesRNA_figures.R)

> [!NOTE]
> Running time on HPC: ~2-3 hours
>
> Required disk storage: ~600GB (this includes temporary files that can be deleted after successful execution)
>
> Prerequisites: Snakemake workflow usage

# Results

We are re-analyzing bulk RNA-seq data from [Corces et al. _Lineage-specific and single-cell chromatin accessibility charts human hematopoiesis and leukemia evolution._ (2016) Nature Genetics](https://doi.org/10.1038/ng.3646) containing 49 healthy donor samples across 13 cell types of human hematopoiesis.

[GSE74246 SuperSeries for **unstranded** RNA](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE74246)

[[https://github.com/epigen/MrBiomics/blob/main/docs/CorcesRNA/cell_types_Azimuth_2023_summary.png|alt=enrichment analysis results]]



--- COMING SOON ---