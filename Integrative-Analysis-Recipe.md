The **Integrative ATAC-seq & RNA-seq Analysis Recipe** takes you from unaligned (raw) BAM files derived from matched bulk RNA-seq and bulk ATAC-seq experiments to enrichment analysis results of deviating genes between the modalities (termed epigenetic potential vs relative transcriptional abundance) while providing unsupervised analyses of the integrated dataset and genome browser tracks for quality control.

```mermaid
flowchart LR;
    ngs_fetch_RNA-->rnaseq_pipeline;
    ngs_fetch_ATAC-->atacseq_pipeline;
    rnaseq_pipeline-->genome_tracks_RNA;
    atacseq_pipeline-->genome_tracks_ATAC;
    rnaseq_pipeline-->spilterlize_integrate;
    atacseq_pipeline-->spilterlize_integrate;
    spilterlize_integrate-->unsupervised_analysis;
    spilterlize_integrate-->dea_limma;
    dea_limma-->enrichment_analysis;
```

# Modules
The following Modules are used in this Recipe:

1. (optional) Fetch publicly available bulk RNA-seq and bulk ATAC-seq data (coming soon).
2.  (coming soon) [RNA-seq pipeline](https://github.com/epigen/rnaseq_pipeline) to quantify gene expression, resulting in count matrices and annotations.
3.  [ATAC-seq pipeline](https://github.com/epigen/atacseq_pipeline) to quantify chromatin accessibility at the promoter/TSS locus of each gene, resulting in count matrices and annotations.
4. [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/) for quality control and visual analysis of genomic regions of interest or top hits from downstream analyses.
5. [<ins>Sp</ins>lit, F<ins>ilter</ins>, Norma<ins>lize</ins> and <ins>Integrate</ins> Sequencing Data](https://github.com/epigen/spilterlize_integrate/) to integrate the two modalities into one common feature space and prepare for downstream analysis.
6. [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis) for quality control and to understand and visualize similarities and variations between samples of the integrated dataset in the shared feature space.
7. [Differential Analysis with limma](https://github.com/epigen/dea_limma) to identify and visualize statistically significant gene-promoter-pairs (deviating genes) that differ between modalities despite computational integration.
8.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis) for biomedical interpretation of differential analysis results using prior knowledge.

# Strategy
(only notes)
- motivation at the start of integrative analysis: point out differences between RNA-seq & ATAC-seq findings → integrative analysis explores the biological differences
- Input
    - matched bulk RNA-seq and bulk ATAC-seq samples
- Output
    - integrated dataset using spilterlize_integrate
    - deviating genes (epigenetic potential vs relative transcriptional abundance) using dea_limma
    - differential programs and TFs  using enrichment_analysis
- Features
    - integrate into the same feature space (eg by mapping of ATAC-seq reads to promoters, normalization, assay effect removal,…)
    - determination of deviating genes ie epigenetic potential and relative transcriptional abundance by differential analysis between assays
- Provide integrated analysis of RNA and ATACseq as a recipe
    - first, RNA and ATAC seq pipelines are run
    - put into split, filter, normalized and integrate → especially integrating across the differential modalities.
    - unsupervised analysis of data set to show/check integration
    - Then differential analysis module limma is used for finding deviating genes ie epigenetic potential and relative transcription abundance
    - genome track plots of RNA & ATAC for top hits, visually explaining epigenetic potential and relative transcriptional abundance
    - finally, enrichment analysis (including TFBS) for biological interpretation and gene regulation

Templates for a Methods section of a scientific publication can be found in each Module's README.

# Data

--- COMING SOON ---

# Code & Configuration

--- COMING SOON ---

# Results

--- COMING SOON ---