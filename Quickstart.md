This quickstart gets you started with **MrBiomics** in minutes while already showcasing one of its coolest use cases 🚀: we use [`enrichment_analysis`](https://github.com/epigen/enrichment_analysis) and **GREAT** to turn hard-to-interpret BED files into biological functions and cell identities.

## Input regions and question 🧬
The quickstart uses four query BED files and one shared background BED file:

- [`docs/quickstart/data/Bcell_up_features.bed`](https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/data/Bcell_up_features.bed)
- [`docs/quickstart/data/CD8Tcell_up_features.bed`](https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/data/CD8Tcell_up_features.bed)
- [`docs/quickstart/data/Ery_up_features.bed`](https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/data/Ery_up_features.bed)
- [`docs/quickstart/data/Mono_up_features.bed`](https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/data/Mono_up_features.bed)
- shared background: [`docs/quickstart/data/ALL_features.bed`](https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/data/ALL_features.bed)

These files are a compact copy of outputs from the full [[ATAC-seq Analysis Recipe|ATAC‐seq-Analysis-Recipe]], where the corresponding enrichment step is configured in [`config/CorcesATAC/CorcesATAC_enrichment_analysis_annotation.csv`](https://github.com/epigen/MrBiomics/blob/main/config/CorcesATAC/CorcesATAC_enrichment_analysis_annotation.csv). They come from a one-versus-all differential accessibility analysis of ATAC-seq data. The `up` BED files contain regions that are **more open**, meaning chromatin is more accessible in that cell type than in the average of the other hematopoietic cell types.

Their mapping to names, groups, and background is defined in [`config/quickstart/quickstart_enrichment_analysis_annotation.csv`](https://github.com/epigen/MrBiomics/blob/main/config/quickstart/quickstart_enrichment_analysis_annotation.csv). All four query sets belong to the group `hematopoietic`.

The analysis settings are defined in [`config/quickstart/quickstart_enrichment_analysis_config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/quickstart/quickstart_enrichment_analysis_config.yaml). Here, **GREAT** is run on [`Azimuth_2023`](https://azimuth.hubmapconsortium.org/) and writes outputs to `results/quickstart/`.

> [!IMPORTANT]
> **Can we recover the cell types from these BED files?**
> That is the central question of this quickstart: starting only from differentially open genomic regions, can enrichment analysis recover the expected hematopoietic cell identities?

> [!TIP]
> Click the BED files above before you run anything. Seeing the real inputs makes the rest of the quickstart much less abstract.

## Run it ▶️
If you want to set everything up from scratch:

```console
conda create -n snakemake -c conda-forge -c bioconda snakemake
git clone https://github.com/epigen/MrBiomics.git
cd MrBiomics
conda activate snakemake
```

Then run the quickstart from the repository root:

```console
snakemake --software-deployment-method conda --cores 1
```

> [!NOTE]
> The first run may take around 10 minutes because Snakemake has to create the required conda environments.

## How it is wired 🛠️
The quickstart is a small **MrBiomics workflow** in the main repository, not a standalone module run.

- [`config/config.yaml`](https://github.com/epigen/MrBiomics/blob/main/config/config.yaml) activates the quickstart.
- [`workflow/Snakefile`](https://github.com/epigen/MrBiomics/blob/main/workflow/Snakefile) loads the configured workflows.
- [`workflow/rules/quickstart.smk`](https://github.com/epigen/MrBiomics/blob/main/workflow/rules/quickstart.smk) imports the external [`enrichment_analysis`](https://github.com/epigen/enrichment_analysis) module.
- `docs/quickstart/data/` contains the example input BED files.
- `results/quickstart/` contains the outputs.

## What to look at first 🔎
Start with the grouped summary results in:

`results/quickstart/enrichment_analysis/hematopoietic/GREAT/Azimuth_2023/`

The most useful file for a first read is:

- `hematopoietic_Azimuth_2023_summary_specificTerms.png`

This plot summarizes the enrichment signal across all four region sets and is the fastest way to see whether the quickstart recovered the expected biology.

<a href="https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/hematopoietic.png">
    <img src="https://github.com/epigen/MrBiomics/blob/main/docs/quickstart/hematopoietic.png" alt="Grouped GREAT summary plot for the hematopoietic quickstart" width="700"/>
</a>

*Grouped GREAT summary plot showing how the quickstart region sets map to specific Azimuth annotations.*

✅ This is the key result: the B-cell, CD8 T-cell, erythroid, and monocyte region sets enrich for matching Azimuth annotations, showing that the differential accessibility signatures are strong enough to recover the underlying cell identities from genomic regions alone.


## Next steps 🌱
After the quickstart, the most useful pages are:

- [[Configuration|Configuration]] to understand the YAML and CSV files that control a module when you want to swap in your own BED files, backgrounds, databases, or parameters.
- [[Execution|Execution]] for running a **module or recipe standalone** from its own repository or directory, locally or on a cluster.
- [[Module Usage in Projects|Module-Usage-in-Projects]] for the recommended MrBiomics pattern: loading modules into **your own Snakemake project workflow** and combining them with custom rules or additional modules.
- [[How to use Recipes|How-to-use-Recipes]] to move from this small example to full end-to-end analyses. Recipes explain the scientific logic of multi-step workflows and how to adapt them to your own data iteratively, module by module.

If you want to understand where these quickstart BED files came from and see the full analysis chain that produced them, continue with the [[ATAC-seq Analysis Recipe|ATAC‐seq-Analysis-Recipe]]. The quickstart uses the endpoint of that recipe: differentially open regions from one-versus-all differential accessibility analysis, already converted to BED and ready for enrichment analysis.
