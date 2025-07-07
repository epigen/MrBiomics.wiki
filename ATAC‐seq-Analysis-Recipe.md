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

We begin by downloading the raw sequencing data for the `CorcesATAC` project from the Gene Expression Omnibus (GEO) under accession [GSE74912 SuperSeries for the ATAC-seq profiles](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE74912). We first fetch the metadata for all samples in the SuperSeries (using the `metadata_only` feature) but selectively download only the 77 runs corresponding to 47 healthy donor samples, excluding leukemia samples (i.e., configuring the selected samples based on the downloaded metadata). The data is downloaded and converted to unaligned BAM (uBAM) files.

> [!NOTE]
> **Checkpoint:** The `results/CorcesATAC/fetch_ngs/` directory contains a `metadata.csv` and 47 subdirectories, each with a `*.bam` file.

### 4.2 • Alignment, Consensus Region Set Generation and Quantification with [`atacseq_pipeline`](https://github.com/epigen/atacseq_pipeline)

*Configuration:* [`config/CorcesATAC/CorcesATAC_atacseq_pipeline_config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_atacseq_pipeline_config.yaml)\
*Annotation:* [`config/CorcesATAC/CorcesATAC_atacseq_pipeline_annotation.csv`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_atacseq_pipeline_annotation.csv)

Using the generated metadata file and the 77 uBAM files of the 47 selected samples, we quantify chromatin accessibility. The `atacseq_pipeline` module aligns the reads to the human genome (**GRCh38**) using the **Bowtie2 aligner**, calls peaks using **MACS2**, generates a set of consensus regions, thereby creating a data specific feature space to capture any potential signals (e.g., across cell types), and finally quantifies read counts per consensus region. This process generates a **count matrix** (consensus regions × samples), which is the primary input for all subsequent analyses. It also produces comprehensive consensus region and sample annotation files enriched with quality control (QC) metrics.

> [!IMPORTANT]  
> **Differences to RNA-seq**
> - For all downstream steps we will use the data-driven feature space i.e., consensus region set, with the respective count matrix and annotation. This represents the assay inherent measurement, which many find hard to analyze and intepret.
> - Additionally to the consensus region count matrix, a promoter and a TSS count matrix is generated. Both are "gene-level" quantifications, which are easier to interpret (for details see the [module docs](https://github.com/epigen/atacseq_pipeline/tree/main?tab=readme-ov-file#-features)). For their analysis we refer to our [RNA-seq Analysis Recipe](https://github.com/epigen/MrBiomics/wiki/RNA%E2%80%90seq-Analysis-Recipe). During result interpretation keep in mind how the matrices were generated and that chromatin accessibility was quantified (not gene expression).
> - When writing  “regions” we will always refer to "genomic consensus regions".
> - Because the consensus region set (i.e. feature space) is data-driven we recommend a two-step usage of the [`atacseq_pipeline`](https://github.com/epigen/atacseq_pipeline). First assess and select high-quality samples to be included, and only then continue with the consensus region set generation and all other downstream steps as described [here](https://github.com/epigen/atacseq_pipeline?tab=readme-ov-file#%EF%B8%8F-usage).

During a QC step, sample `NKcell_1022` (**SRR2920495**) caused an error because all its reads had a quality score of `0` and were filtered out by `fastp`. Therefore, we removed it from the sample annotation sheet and thereby our analysis. This leaves a final dataset of **46 high-quality samples** for downstream analysis.

```
samtools view results/CorcesATAC/fetch_ngs/SRR2920495/SRR2920495.bam | head -n 5
SRR2920495.1    77      *       0       0       *       *       0       0       CATGANTTACTTGAAGCTGCAAGTAGCAAGNCCAGAAATATCTATAACAGTNNNNNNNNNNNNNNNNNNNNANNAG    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!    RG:Z:A
SRR2920495.1    141     *       0       0       *       *       0       0       NAGTNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNN    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!    RG:Z:A
SRR2920495.10   77      *       0       0       *       *       0       0       GCACCNGACTAATCTCTGAACTTTTGATTCCCCATGTGTGAAATGGGATAATAATAATACCTGTCTCTTATACACA    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!    RG:Z:A
SRR2920495.10   141     *       0       0       *       *       0       0       NTATTATTATTNTNCNANNTNNNANANNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNACA    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!    RG:Z:A
SRR2920495.100  77      *       0       0       *       *       0       0       CACTGGAAAAGCTCAGTGGTCCAGGAGAATGAGAGCCTGTCACATATACACAACACCGAGCACCCCAGCCTGGCTA    !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!    RG:Z:A
```

A **MultiQC report** and a heatmap visualizing QC metrics with matching metadata of all samples are generated, aggregating QC metrics from all tools. Given that this is a re-analysis of a published, high-quality dataset, we retain all 46 samples although some would not pass our [standard QC thresholds](https://github.com/epigen/atacseq_pipeline?tab=readme-ov-file#-quality-control) (e.g., >90% alignment rate, >20M mapped reads). Clustering on QC metrics reveals a small donor-specific batch effect that must be accounted for downstream.

<div align="center">
  <img src="https://raw.githubusercontent.com/epigen/MrBiomics/main/docs/CorcesATAC/sample_annotation.png" alt="Visualization of sample QC metrics and annotation" width="500"/>
<p><em>Hierarchically clustered QC heatmap with matching metadata annotation</em></p>
</div>

> [!NOTE]
> **Checkpoint:** The `results/CorcesATAC/atacseq_pipeline/counts/` directory contains three key files: `consensus_counts.csv`, `sample_annotation.csv`, and `consensus_annotation.csv`. The MultiQC report in `results/CorcesATAC/atacseq_pipeline/report/` shows QC metrics across all 46 samples. The removed sample `NKcell_1022` is absent from the sample annotation file and results.

### 4.3 • Visual Quality Control with [`genome_tracks`](https://github.com/epigen/genome_tracks)

*Configuration:* [`config/CorcesATAC/CorcesATAC_genome_tracks_config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_genome_tracks_config.yaml)\
*Annotation:* [`config/CorcesATAC/CorcesATAC_genome_tracks_annotation.csv`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_genome_tracks_annotation.csv)

For an intuitive quality check, we visualize the aligned data as genome browser tracks. We use the `genome_tracks` module to generate coverage plots for **22 known hematopoietic marker genes** (e.g., *CD34* for stem cells, *MS4A1*-aka *CD20*-for B-cells). Samples are grouped by cell type, so all replicates for a given cell type are merged into a single track.

This visualization serves as a critical sanity check. For example, we expect to see high signal for the *MS4A1* gene in the `Bcell` track and low signal elsewhere. Confirming these known patterns gives us confidence in the cell type labels and the overall quality of our data.

<div align="center"><strong>Genome browser tracks</strong></div>

| *CD34* (stem-ness) | *MS4A1* (aka CD20; B cells) | 
|:--:|:--:|
|![CD34](https://raw.githubusercontent.com/epigen/MrBiomics/main/docs/CorcesATAC/CD34.svg)|![MS4A1](https://raw.githubusercontent.com/epigen/MrBiomics/main/docs/CorcesATAC/MS4A1.svg)|


> [!NOTE]
> **Checkpoint:** The directory `results/CorcesATAC/genome_tracks/tracks/` contains PDF/PNG/SVG images for all 22 marker genes. Visual inspection confirms that expression patterns align with known hematopoietic biology.

### 4.4 • Filtering, Normalization and Integration with [`spilterlize_integrate`](https://github.com/epigen/spilterlize_integrate)

*Configuration:* [`config/CorcesATAC/CorcesATAC_spilterlize_integrate_config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_spilterlize_integrate_config.yaml)\
*Annotation:* [`config/CorcesATAC/CorcesATAC_spilterlize_integrate_annotation.csv`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_spilterlize_integrate_annotation.csv)

Raw counts from ATAC-seq, similar to RNA-seq, require filtering of lowly accessible regions, normalization to account for technical artifacts like library size or region length/GC-content and integration to address potential batch effects. The `spilterlize_integrate` module is used for these crucial pre-processing steps.

> [!TIP]
> **General analysis strategy** for large data sets with complex design
> - Generate a consensus region set for all QC'd samples to capture all potential signals.
> - Split your data accordingly for each analysis (e.g., cell type A analysis -> subset to cell type A samples).
> - Remove lowly accessible regions in each subset to improve statistical power and reduce statistical estimation issues.
> - Perform the desired analysis (e.g., differential accessibility analysis) on the processed subset datasets.
> -> This approach facilitates integrating common signals across subsets while not losing subset-specific signals.

Region filtering is controlled by multiple parameters, of which `min.count` has the biggest impact. We filter quite harshly to reduce the number of regions from `294,386` to more managable `61,732`. A key diagnostic, the mean-variance plot, subsequently reveals no upward trend among lowly accessible regions, confirming that the filtering effectively removes noise prior to normalization, a [critical prerequisite for reliable linear modeling downstream](https://bioconductor.org/packages/release/workflows/vignettes/RNAseq123/inst/doc/limmaWorkflow.html#data-pre-processing). 

