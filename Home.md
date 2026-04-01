# Welcome to the MrBiomics wiki!

> [!TIP]
> **⚡ Start discovering biology right now with only 5 commands!**
> *(assuming `conda` is installed)*
> ```bash
> conda create -y -n snakemake -c conda-forge -c bioconda snakemake=8.25.3
> git clone https://github.com/epigen/MrBiomics.git
> cd MrBiomics
> conda activate snakemake
> snakemake --software-deployment-method conda --cores 1
> ```
> 🚀 Check the full [[Quickstart]] page to see what you just produced!

Here you find: 
* A [[quickstart|Quickstart]] guide to see first results within minutes using a pre-configured workflow applied to a real-world dataset.
* Detailed instructions, including code snippets, on how to use individual MrBiomics [**Modules**](https://github.com/epigen/MrBiomics/blob/main/README.md#-modules).
* A [[tutorial|Module-Usage-in-Projects]] on how to use [**Modules**](https://github.com/epigen/MrBiomics/blob/main/README.md#-modules) within your Snakemake workflows or projects. 
* Module [[specifications|Sustainability-&-Reproducibility]] that ensure compatibility, reproducibility, and sustainability.
* A [[tutorial|How-to-use-Recipes]] on how to use our best-practice [**Recipes**](https://github.com/epigen/MrBiomics/blob/main/README.md#-recipes) on your own data or projects.
* [**Recipes**](https://github.com/epigen/MrBiomics/blob/main/README.md#-recipes) for the most common standard analyses, including tutorials, e.g., for comprehensive [[RNA-seq Analysis|RNA‐seq-Analysis-Recipe]]. 

> [!TIP]
> Use the sidebar for easier navigation.

<a href="https://github.com/epigen/MrBiomics/blob/main/docs/2024-11-06_MrBiomics.pdf">
    <img src="https://github.com/epigen/MrBiomics/blob/main/docs/2024-11-06_MrBiomics.gif" alt="Slide Deck" width="600"/>
</a>

*Click to view the latest project slide deck.*

## 🌟 Motivation
Three (subjective) key observations at the end of 2021 motivated me to start this project.
  * Increased demand, but limited resources.
    * The balance between data generators and data analysts is getting worse and communication suffers.
    * There is no sustainable framework to preserve complex inventions and best practices.
    * Established innovation methods (e.g., design thinking, fast prototyping, agile concepts,...) can not be leveraged.
  * An increasing number of fields of relevance and interest, but not more time.
    * Staying current in one field is getting harder.
    * Getting into novel fields takes time and is risky.
    * Method development is very competitive and takes a lot of time, hence it requires determination and focus.
  * Reproducibility crisis and recent technological developments.
    * Established analyses/approaches are often “reinvented”, leading to irreproducible results.
    * Recent developments in workflow management enable a mindset shift towards software engineering best practices.
    * Compounding effects of re-using established best practices become possible.

## 💡 Conference poster

<div align="center">
<a href="https://github.com/epigen/MrBiomics/blob/main/docs/MrBiomics_Poster.png">
    <img src="https://github.com/epigen/MrBiomics/blob/main/docs/MrBiomics_Poster.png" alt="MrBiomics Poster" width="600"/>
</a>

<p><em>Conference poster featured at<br>
    AITHYRA's Symposium "AI for Life Science" (2025-09)<br>
    CSHL Genome Informatics (2025-11)</em></p>

</div>