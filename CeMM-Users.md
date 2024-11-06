# Snakemake profile
We created a Snakemake profile and job conductor script for the HPC at [CeMM](https://cemm.at/). You can find the repository including documentation and instructions here [cemm.slurm.sm](https://github.com/epigen/cemm.slurm.sm).

# Migration to Snakemake 8
If you have been a **MrBiomics** user for a long time, here are the steps to migrate your setup to Snakemake 8.

1. Install the latest Snakemake version (tested `v8.20.1`) in a new `conda` environment.
    ```shell
    conda create -c conda-forge -c bioconda -n snakemake8_20_1 snakemake
    ```
2. Install the [SLURM executor plugin](https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/slurm.html) (tested `v0.10.0`).
    ```shell
    conda activate snakemake8_20_1
    conda install snakemake-executor-plugin-slurm
    ```
3. Pull the latest changes from [cemm.slurm.sm](https://github.com/epigen/cemm.slurm.sm).
    ```shell
    cd cemm.slurm.sm
    git pull
    ```
4. If you have local clones of MrBiomics modules pull the latest changes from GitHub, while stashing your modifications.
    ```shell
    cd {module}
    git pull --autostash --rebase
    ```

> [!TIP]
> Make sure conda (and conda-libmamba-solver) are up-to-date.
> ```cemm
> conda activate base
> conda update conda
> conda update conda-libmamba-solver
> ```