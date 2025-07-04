The **ATAC-seq Analysis Recipe** takes you from publicly available raw [uBAM](https://gatk.broadinstitute.org/hc/en-us/articles/360035532132-uBAM-Unmapped-BAM-Format) files derived from a bulk [ATAC-seq](https://en.wikipedia.org/wiki/ATAC-seq) (Assay for Transposase-Accessible Chromatin using sequencing) experiment to enrichment analysis results of differentially accessible genomic regions while providing genome browser tracks for quality control, comprehensive reporting on processing and unsupervised analyses. Specifically, it walks you through the workflow described in [`workflow/rules/CorcesATAC.smk`](https://github.com/epigen/MrBiomics/tree/main/workflow/rules/CorcesATAC.smk).

> [!NOTE]
> Before you begin, please review our general guide on [[How to use Recipes|How-to-use-Recipes]] and switch your browser to light mode otherwise you might experience reading difficulties with some of the figures.

> [!TIP]
> **Explore the full interactive report:**
> This wiki page highlights key analyses, decisions and results. For more results explore the [complete interactive Snakemake report](https://medical-epigenomics.org/papers/MrBiomics/), where all results specific to this recipe are prefixed with `CorcesATAC_*`.

## 1 • Objective

In this tutorial, we want to identify the **genomic regions** and **biological pathways** that characterize 13 distinct cell types within the human hematopoietic system. We will re-analyze a published ATAC-seq dataset from [Corces et al. (2016)](https://www.nature.com/articles/ng.3646), which we call `CorcesATAC`, to demonstrate a reproducible and modular analysis workflow. Below we provide a complete guide for analyzing this dataset, starting from retrieving raw sequence files and culminating in the identification of cell-type-specific genomic regions, enrichments and the computational reconstruction of the hematopoietic lineage.

> [!IMPORTANT]
> **Why:** Identifying genomic regions that characterize distinct cell types or biological states is a cornerstone of modern molecular biology, specifically epigenetics the study of gene regulation. This process is fundamental for understanding complex systems like development, immunity, and disease. Furthermore, the resulting regions can serve in basic research or in translational research for diagnostics, therapeutic targeting, or engineering new cellular functions.

At the end of this tutorial, you will have a clear understanding of the scientific goals and the biological context of ATAC-seq analysis.

## 2 • Strategy & Modules

To achieve our goal, we combine a series of interconnected **MrBiomics** [Modules](https://github.com/epigen/MrBiomics#-modules) into a [Recipe](https://github.com/epigen/MrBiomics#-recipe). Each module performs a specific task, creating a powerful and flexible analysis pipeline. The overall strategy is to first process the raw data, perform quality control, identify differentially accessible genomic regions (DARs) for each cell type, interpret these region lists biologically, and finally, reconstruct the hematopoietic lineage computationally using a custom rule. The recipe is structured as follows(*):
```mermaid
flowchart LR;
    fetch_ngs-->atacseq_pipeline;
    atacseq_pipeline-->genome_tracks;
    atacseq_pipeline-->spilterlize_integrate;
    spilterlize_integrate-->unsupervised_analysis;
    spilterlize_integrate-->dea_limma;
    dea_limma-->enrichment_analysis;
    spilterlize_integrate-->crossprediction_analysis;
```

We use the following MrBiomics modules and one custom script:
1.  [Fetch NGS](https://github.com/epigen/fetch_ngs): Downloads public bulk ATAC-seq data.
2.  [ATAC-seq pipeline](https://github.com/epigen/atacseq_pipeline): Quantifies accessible genomics regions and determines a set of consensus regions to produce count matrices and annotations.
3.  [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/): Creates genome tracks for visual quality control and analysis of genomic regions of interest.
4.  [<ins>Sp</ins>lit, F<ins>ilter</ins>, Norma<ins>lize</ins> & <ins>Integrate</ins>](https://github.com/epigen/spilterlize_integrate/): Filters, normalizes, and integrates data for downstream analysis.
5.  [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis): Explores data structure and sample similarity using PCA and UMAP.
6.  [Differential Analysis with limma](https://github.com/epigen/dea_limma): Identifies statistically significant genes between cell types using linear modeling.
7.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis): Provides biomedical interpretation of differential analysis results using prior knowledge.
8.  [Crossprediction analysis](https://github.com/epigen/MrBiomics/blob/main/workflow/scripts/crossprediction.py): A custom script to computationally reconstruct human hematopoietic lineage.

Templates of corresponding *Methods* sections for a scientific publication can be found in each module's `README`.

> [!NOTE]
> **Checkpoint:** You have reviewed the function of each module by visiting their respective GitHub pages. You should have a conceptual map of how raw data is transformed into biological insight.

(*)The [Recipe's real rulegraph](https://raw.githubusercontent.com/epigen/MrBiomics/refs/heads/main/workflow/dags/CorcesATAC_rulegraph.svg) visualizes all steps and their dependencies. While its scale may seem daunting, the rulegraph powerfully illustrates the complexity and sheer number of analytical steps that are fully automated by this Recipe, offering a direct appreciation for the workflow's depth and transparency. It is best treated as a navigable blueprint: you can zoom in to trace the flow of data and dependencies, providing a detailed, step-by-step understanding of the entire workflow.

## 3 • Code & Configuration

A key advantage of this recipe is that it requires **no custom coding**. The entire analysis is orchestrated through Snakemake using our pre-existing modules and one custom script, with all parameters controlled by simple configuration files. This approach ensures maximum reproducibility and accessibility for users with varying levels of expertise.

> [!IMPORTANT]
> **Prerequisites:** The total disk space required is approximately **745GB**, and the workflow takes **~5 hours** to run on a high-performance computing (HPC) cluster. Experience in [Snakemake](https://snakemake.github.io/) workflow usage is highly recommended.

The main components are:
*   **Main configuration** ([`config/config.yaml`](https://github.com/epigen/MrBiomics/tree/main/config/config.yaml)): The central file that points to all other analysis configurations in the section `CorcesATAC`.
*   **Dataset/analysis-specific files** ([`config/CorcesATAC/`](https://github.com/epigen/MrBiomics/tree/main/config/CorcesATAC)): A dedicated directory containing all annotation and configuration files for the `CorcesATAC` analysis. This modular organization makes it easy to adapt the recipe for other datasets.
*   **Workflow logic** ([`workflow/rules/CorcesATAC.smk`](https://github.com/epigen/MrBiomics/tree/main/workflow/rules/CorcesATAC.smk)): The dedicated Snakemake workflow file that defines the rules and connects the modules.
*   **Custom script** ([`workflow/scripts/crossprediction.py`](https://github.com/epigen/MrBiomics/tree/main/workflow/scripts/crossprediction.py)): A Python script for lineage reconstruction using crossprediction.

> [!TIP]
> **Why:** Separating the code (modules) from the configuration (YAML/CSV files) is a core principle of reproducible research ([separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns)). It allows anyone to re-run the exact analysis by simply using the same configuration files, and it allows others to easily apply the same workflow to new data by creating a new set of configuration files.

> [!NOTE]
> **Checkpoint:** You have located all the configuration, annotation and Snakemake files mentioned above within the project structure.

## 4 • Step-by-Step Tutorial & Results

This section details each stage of the analysis, explaining the methods, key decisions, and results.
We are re-analyzing bulk ATAC-seq data from [Corces et al. _Lineage-specific and single-cell chromatin accessibility charts human hematopoiesis and leukemia evolution._ (2016) Nature Genetics](https://doi.org/10.1038/ng.3646) containing 47 healthy donor samples across 13 cell types of human hematopoiesis.

<div align="center">
  <img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fng.3646/MediaObjects/41588_2016_Article_BFng3646_Fig1_HTML.jpg" alt="Figure 1 from Corces et al." width="600"/>
<p><em><strong>Figure 1</strong> from <a href="https://doi.org/10.1038/ng.3646">Corces et al.</a> introducing the dataset and underlying biology</em></p>
</div>

> [!NOTE]
> **Checkpoint:** You have looked at the original [Corces et al. paper](https://doi.org/10.1038/ng.3646) and understand the basic principles of human hematopoiesis.

### 4.1 • Data Acquisition with [`fetch_ngs`](https://github.com/epigen/fetch_ngs)

*Configuration:* [`config/CorcesATAC/CorcesATAC_fetch_ngs_config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_fetch_ngs_config.yaml)

> [!TIP]
> **How to execute each step:**
> Each step of this recipe is performed by a dedicated MrBiomics Module. For detailed instructions on its features and usage, please refer to the module's own documentation page always linked in the headline of the section.

We begin by downloading the raw sequencing data for the `CorcesATAC` project from the Gene Expression Omnibus (GEO) under accession [GSE74912 SuperSeries for the ATAC-seq profiles](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE74912). We first fetch the metadata for all samples in the SuperSeries (using the `metadata_only` feature) but selectively download only the 47 runs corresponding to healthy donors, excluding leukemia samples (i.e., configuring the selected samples based on the downloaded metadata). The data is downloaded and converted to unaligned BAM (uBAM) files.

> [!NOTE]
> **Checkpoint:** The `results/CorcesATAC/fetch_ngs/` directory contains a `metadata.csv` and 47 subdirectories, each with a `*.bam` file.


