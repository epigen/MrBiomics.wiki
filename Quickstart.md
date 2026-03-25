
To quickly get a grasp of  what **MrBiomics** can do in practice, in this quickstart, we use genetic regions resulting from RNAseq differential expression processing from different hematopoietic cell types within an enrichment analysis, and recover the enrich terms associated to the input clel types. This small but realistic example shows how **MrBiomics** turns a set of genomic regions into interpretable biological results.


# What This Example Shows
The quickstart uses four BED files with genomic regions and one shared background BED file:
- `docs/quickstart/data/Bcell_up_features.bed`
- `docs/quickstart/data/CD8cell_up_features.bed`
- `docs/quickstart/data/Ery_up_features.bed`
- `docs/quickstart/data/Mono_up_features.bed`
- shared background: `docs/quickstart/data/ALL_features.bed`
These regions comes from a RNAseq differential expression analysis made using the [`MrBiomics' differential analysis`](https://github.com/epigen/dea_limma)module from different cells in the hematopoietic group. 
All four region sets are assigned to one group, `hematatopoietic`, in the annotation file `config/quickstart/quickstart_enrichment_analysis_annotation.csv`. 

We then run a GREAT analysis, using the [`enrichment_analysis`](https://github.com/epigen/enrichment_analysis) module on the `resources/Azimuth_2023.gmt` database, to see which motifs are enriched and see if we can recover the cell types with this analysis.
The analysis results are written to:
`results/quickstart/`

Here, the quickstart demonstrates how region sets from different hematopoietic lineages can be connected back to known cell-type annotations.

This demonstrates one of the central use cases of **MrBiomics**: starting from feature sets of interest and comparing them against curated biological knowledge bases in a fully reproducible way.

Concretely, the quickstart shows how to:
- run an enrichment analysis on genomic regions
- generate per-feature-set result tables and plots
- aggregate multiple feature sets into grouped summary plots for fast interpretation


# Execution
If you want to set everything up from scratch, you can use the following commands:
```console
# create a dedicated conda environment containing Snakemake
conda create -n snakemake -c conda-forge -c bioconda snakemake
# clone the `MrBiomics` repository from GitHub
git clone https://github.com/epigen/MrBiomics.git
# move into the repository directory
cd MrBiomics
# activate the Snakemake environment
conda activate snakemake
```

Once you already have the repository and a working Snakemake environment, you can simply run:
```console
snakemake --software-deployment-method conda --cores 1
```

This starts the active default workflow, which currently points to the quickstart enrichment analysis.

> [!NOTE]
> The first run may take a few minutes because the required conda environments have to be created.

# How To Read The Results
After the run finishes, the most informative files to inspect first are the grouped GREAT summary outputs in:

`results/quickstart/enrichment_analysis/hematatopoietic/GREAT/Azimuth_2023/`

In particular:
- `hematatopoietic_Azimuth_2023_summary_specificTerms.png`

These grouped outputs summarize the enrichment signals across all four input region sets and provide the fastest overview of the quickstart.

<a href="https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/hematopoietic.png">
    <img src="https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/hematopoietic.png" alt="Grouped GREAT summary plot for the hematopoietic quickstart" width="700"/>
</a>

*Grouped GREAT summary plot showing how the quickstart region sets map to specific Azimuth annotations.*

You can then look at the individual result folders for each region set, for example:
- `results/quickstart/enrichment_analysis/Bcell/GREAT/Azimuth_2023/`
- `results/quickstart/enrichment_analysis/CD8/GREAT/Azimuth_2023/`
- `results/quickstart/enrichment_analysis/Ery/GREAT/Azimuth_2023/`
- `results/quickstart/enrichment_analysis/Mono/GREAT/Azimuth_2023/`

These per-set outputs are useful when you want to move from a high-level summary to the detailed enrichment results for one specific feature set.

# Why This Matters
The purpose of the quickstart is not just to show that the workflow runs. It is meant to help you build intuition for what **MrBiomics** gives you:
- a reproducible way to run standard bioinformatics pipeline without recoding everything from scratch : your results are just a configuration away.
- standardized outputs that are easy to compare across feature sets
- a project structure that can later be adapted to your own data


# Next Steps
Once you have run the quickstart and inspected the results, the most useful follow-up pages are:
- [[Configuration|Configuration]] to understand how to adapt the example to your own inputs and databases.
- [[Execution|Execution]] for more details on local and cluster execution.
- [[Module Usage in Projects|Module-Usage-in-Projects]] to understand how to embed MrBiomics modules into your own workflows.
- [[How to use Recipes|How-to-use-Recipes]] If the quickstart results look sensible to you, the next step is usually to replace the example inputs, databases, and configurations with your own experimental data and analysis goals. Some recipes on how to run more advanced modules and analysis with MrBiomics are available at ...
