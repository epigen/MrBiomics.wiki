The **RNA-seq Analysis Recipe** takes you from unaligned (raw) BAM files derived from a bulk RNA-seq experiment to enrichment analysis results of differentially expressed genes while providing genome browser tracks for quality control, comprehensive reporting on processing and unsupervised analyses.

## 1 • Objective

We want to identify the unique **gene signatures** and **biological pathways** that define 13 distinct cell types within the human hematopoietic system. We will re-analyze a published RNA-seq dataset from [Corces et al. (2016)](https://www.nature.com/articles/ng.3646), which we call `CorcesRNA`, to demonstrate a reproducible and modular analysis workflow. Below we provide a complete guide for analyzing this dataset, starting from retrieving raw sequence files and culminating in the identification of cell-type-specific gene signatures, enrichments and the computational reconstruction of hematopoietic lineage.

> [!IMPORTANT]
> **Why:** Understanding hematopoiesis—the formation of blood cellular components—is crucial for immunology, cancer research, and regenerative medicine. By identifying the key marker genes for each cell type, we can develop better diagnostic markers and therapeutic targets.

At the end of this tutorial, you will have a clear understanding of the scientific goals and the biological context of the analysis.

> [!NOTE]
> **Checkpoint:** You have looked at the original [Corces et al. paper](https://doi.org/10.1038/ng.3646) and understand the basic principles of human hematopoiesis.

## 2 • Strategy & Modules


To achieve our goal, we employ a series of interconnected **MrBiomics** [Modules](https://github.com/epigen/MrBiomics#-modules) into a [Recipe](https://github.com/epigen/MrBiomics#-recipe). Each module performs a specific task, creating a powerful and flexible analysis pipeline. The overall strategy is to first process the raw data, perform quality control, identify differentially expressed genes for each cell type, interpret these gene lists biologically, and finally, reconstruct the hematopoietic lineage computationally using a custom rule.

The recipe is structured as follows:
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

We use the following modules and script:
1.  [Fetch NGS](https://github.com/epigen/fetch_ngs): Downloads public bulk RNA-seq data.
2.  [RNA-seq pipeline](https://github.com/epigen/rnaseq_pipeline): Quantifies gene expression to produce count matrices and annotations.
3.  [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/):** Creates genome tracks for visual quality control and analysis of genomic regions of interest.
4.  [<ins>Sp</ins>lit, F<ins>ilter</ins>, Norma<ins>lize</ins> & <ins>Integrate</ins>](https://github.com/epigen/spilterlize_integrate/): Filters, normalizes, and integrates data for downstream analysis.
5.  [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis): Explores data structure and sample similarity using PCA and UMAP.
6.  [Differential Analysis with limma](https://github.com/epigen/dea_limma): Identifies statistically significant genes between cell types using linear modelling.
7.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis): Provides biomedical interpretation of differential analysis results using prior knowledge.
8.  [Crossprediction analysis](https://github.com/epigen/MrBiomics/blob/main/workflow/scripts/crossprediction.py): A custom script to computationally reconstruct human hematopoietic lineage.

> [!NOTE]
> **Checkpoint:** You have reviewed the function of each module by visiting their respective GitHub pages. You should have a conceptual map of how raw data is transformed into biological insight.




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