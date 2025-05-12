The **RNA-seq Analysis Recipe** takes you from unaligned (raw) BAM files derived from a bulk RNA-seq experiment to enrichment analysis results of your differentially expressed genes while providing genome browser tracks for quality control and unsupervised analyses.

> [!NOTE]  
> In this tutorial we want to identify gene signatures and biological pathways that characterize human hematopoiesis across 13 cell types.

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
8. [Crossprediction analysis](https://github.com/epigen/MrBiomics/main/workflow/scripts/crossprediction.py) to computationally reconstruct human hematopoietic lineage.

# Code & Configuration
All required "code" 

* Configuration and annotation
* Dedicated Snakefile for the workflow
* Custom scripts


# Data & Results


--- COMING SOON ---