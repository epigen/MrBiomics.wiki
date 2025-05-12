The **RNA-seq Analysis Recipe** takes you from unaligned (raw) BAM files derived from a bulk RNA-seq experiment to enrichment analysis results of your differentially expressed genes while providing unsupervised analyses and genome browser tracks for quality control.

```mermaid
flowchart LR;
    fetch_ngs-->rnaseq_pipeline;
    rnaseq_pipeline-->genome_tracks;
    rnaseq_pipeline-->spilterlize_integrate;
    spilterlize_integrate-->unsupervised_analysis;
    spilterlize_integrate-->dea_limma;
    dea_limma-->enrichment_analysis;
```

# Modules
The following Modules are used in this Recipe:

1. (optional) [Fetch publicly available bulk RNA-seq data](https://github.com/epigen/fetch_ngs).
2. [RNA-seq pipeline](https://github.com/epigen/rnaseq_pipeline) to quantify gene expression, resulting in count matrices and annotations.
3. [Genome Browser Track Visualization](https://github.com/epigen/genome_tracks/) for quality control and visual analysis of genomic regions of interest or top hits form downstream analyses.
4. [<ins>Sp</ins>lit, F<ins>ilter</ins>, Norma<ins>lize</ins> and <ins>Integrate</ins> Sequencing Data](https://github.com/epigen/spilterlize_integrate/) for downstream analysis.
5. [Unsupervised Analysis](https://github.com/epigen/unsupervised_analysis) for quality control and to understand and visualize similarities and variations between samples.
6. [Differential Analysis with limma](https://github.com/epigen/dea_limma) to identify and visualize statistically significant genes that differ between sample groups using linear models.
7.  [Enrichment Analysis](https://github.com/epigen/enrichment_analysis) for biomedical interpretation of differential analysis results using prior knowledge.

# Code & Configuration

--- COMING SOON ---

# Results

--- COMING SOON ---