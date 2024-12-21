The following instructions should take less than 10 minutes to execute and hold true for any Snakemake workflow, including all **MrBiomics** modules.

1. Install [Snakemake](https://snakemake.readthedocs.io/en/stable/) (**once**), which requires [conda](https://docs.conda.io/en/latest/) and [mamba](https://mamba.readthedocs.io/en/latest/), following the offical [documentation](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) (the full installation is recommended). 
	  ```console
	  conda install -n base -c conda-forge mamba
	  conda activate base
	  mamba create -c conda-forge -c bioconda -n snakemake snakemake
	  ```
	  Most modules were developed and tested with Snakemake version `8.25.3` (recommended).
	  ```console
	  mamba create -c conda-forge -c bioconda -n snakemake snakemake=8.25.3
	  ```
	  In case you are using multiple Snakemake versions simultaneously, indicate the version in the environment name.
	  ```console
	  mamba create -c conda-forge -c bioconda -n snakemake8_25_3 snakemake=8.25.3
	  ```

> [!NOTE]
> **Full** Snakemake installation is required to [load modules directly from GitHub](https://snakemake.readthedocs.io/en/stable/snakefiles/modularization.html#code-hosting-providers). Using the **minimal** version requires including the provided global environment at the top of the `Snakefile`, but disables module loading from GitHub due to an unresolved [Snakemake issue](https://github.com/snakemake/snakemake/issues/3212).

2. Setup Snakemake (**once**), by setting Snakemake environment variables for convenience (optional, but highly recommended).
	1. Configure a **dedicated Snakemake conda environment folder** (e.g., on a non-backed-up partition of your cluster) to avoid redundant installations and consolidate all conda environments installed by Snakemake in one easy-to-manage location.
	 	```bash
	 	# add this to your ~/.bashrc profile
	 	export SNAKEMAKE_CONDA_PREFIX=path/to/conda/directory
	 	```
	2. Create a [global Snakemake profile](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles) to configure default command line arguments (CLI) e.g., `--software-deployment-method: conda`. Set the location of your **global** Snakemake profile.
		 ```bash
		 # add this to your ~/.bashrc profile
		 export SNAKEMAKE_PROFILE=path/to/your/global/profile
		 ```
	3. If you work on a cluster and/or cloud provider you should install the respective [Snakemake executor and storage plugins](https://snakemake.github.io/snakemake-plugin-catalog/index.html), which serve as the interface between Snakemake and your infrastructure e.g., workload managers such as [SLURM](https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/slurm.html) or data providers such as [Azure](https://snakemake.github.io/snakemake-plugin-catalog/plugins/storage/azure.html). You can use the global Snakemake profile to configure default behavior e.g., executor or default resources. We are using [this](https://github.com/epigen/cemm.slurm.sm).
3. Clone the `{module}` repository (only once per module).
     ```console
     git clone git@github.com:user/{module}.git
     ```


> [!NOTE]
> All workflow-specific software dependencies are installed and managed automatically via Snakemake and conda/mamba. They are installed upon the first run of the module.