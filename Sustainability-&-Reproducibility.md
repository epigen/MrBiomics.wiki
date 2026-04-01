To ensure sustainable development, implicit documentation, reproducibility and composability(!) each MrBiomics `{module}` has to fulfill the following requirements/specifications:
- **Follow [Snakemake Best Practices](https://snakemake.readthedocs.io/en/stable/snakefiles/best_practices.html)**
    - **Code Formatting**
        - Use the following tools for code formatting:
            - Snakemake: [snakefmt](https://github.com/snakemake/snakefmt)
            - Markdown/YAML: [prettier](https://github.com/prettier/prettier)
            - Python: [black](https://github.com/psf/black)
            - R: [styler](https://github.com/r-lib/styler/)
        - For local formatting, we provide a [conda environment](https://github.com/epigen/MrBiomics/blob/main/helpers/formatting.yml).
        - After creating the conda environment locally (`conda env create -f helpers/formatting.yml`), you can use the provided [formatting shell script](https://github.com/epigen/MrBiomics/blob/main/helpers/format.sh) (`sh helpers/format.sh`).
    - **GitHub Actions**
        - TODO: add more info on linting, formatting and testing and update action path/link below
        - For (automated) GitHub checks, see our [workflow](https://github.com/epigen/MrBiomics/blob/main/.github/workflows/lint.yml). Configure the workflow trigger according to your preferences; by default, it is set to manual trigger only.
    - **[Validate]((https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html#validation)) `config` & `annot` Files using Schemas**
        - Place all schema files in `{module}/workflow/schemas/`.
        - Validate within `{module}/Snakefile` after loading your config/annot files.
        ```python
        configfile: os.path.join("config", "config.yaml")
        validate(config, os.path.join("schemas", "config.schema.yaml"))
        ```
        - AI prompt to help in the schema generation:
            ```text
            Inspect the Snakemake workflow and corresponding docs and identify every configuration or annotation field that is actually used. Create JSON Schema documents in YAML format under `workflow/schemas/` to match the real contract enforced by the workflow, not just the docs. Keep the schemas strict but simple, and prefer validator-compatible keywords. Update nearby documentation only if it helps future maintainers understand the validation setup. Use `https://json-schema.org/draft/2020-12/schema` for `$schema`.
            ```
- **Traceability/Provenance & End-to-End Workflows**
    - If the workflow uses external resources (i.e., files) that are defined in `configs` they have to be defined as `input` to the respective `rule` (and not `params`) to enable traceability/provenance and end-to-end execution in multi-module workflows.
    - Never use any `configs` directly in scripts (or [shell](https://github.com/snakemake/snakemake/issues/1688)). Instead always provide them via `params`. Defining `params` for `configs` seems redundant but makes rules more readable/transparent and enables traceability for Snakemake. Otherwise, Snakemake can not notice a change in parameters and trigger a rerun upon changes in the `config`.
- **GitHub repository** for development and version control.
    - Descriptive name (i.e., what it does and its purpose e.g, `dea_limma`) using Snakecase i.e., split by underscores `_`.
    - `README` according to the provided [template](https://github.com/epigen/MrBiomics/blob/main/helpers/README_template.md).
    - Repository structure according to [Snakemake's best practice](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html).
    - [Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) (i.e., versions) according to the [semantic versioning scheme](https://semver.org/).
    - Workflow rulegraph in `workflow/dags/rulegraph.svg`
        ```console
        snakemake --rulegraph --forceall | dot -Tsvg > workflow/dags/rulegraph.svg
        ```
    - GitHub page displaying the `README`.
    - `LICENSE` file (recommendation: MIT).
    - `CITATION.cff` file.
      - [CFF docs](https://citation-file-format.github.io/).
      - [GitHub citation files](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files).
      - [Generator](https://citation-file-format.github.io/cff-initializer-javascript/#/).
    - (Optional, but recommended) Add example data and configurations for users as a starting point.
    - (Optional, but recommended) Provide resources and/or external data sources (e.g., reference data) as links, or Zenodo, or [Git Large File Storage](https://docs.github.com/en/repositories/working-with-files/managing-large-files).
- **Zenodo repository** to ensure compatibility, citability, and long-term archiving.
    - Via [automated GitHub hook](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content).
    - Every GitHub release will trigger the creation of a new release in the Zenodo repository, and thereby a new version-specific DOI.
    - The Zenodo repository will be annotated using the provided information in the `CITATION.cff` file in your GitHub repository.
    - There is one permanent DOI that can be used to reference/cite all releases/versions of a given repository. **We recommend using this DOI and the release version for referencing e.g., in publications.**
    - Add the version-specific DOI badge to the top of the GitHub repository.
    - Add the permanent project DOI to the `README` in the introduction, the methods, at the bottom (Zenodo link), and to the `CITATION.cff`.
- **[Snakemake Workflow Catalog](https://snakemake.github.io/snakemake-workflow-catalog/) entry** to increase visibility and findability.
   - By fulfilling the requirements for [Standardized Usage](https://snakemake.github.io/snakemake-workflow-catalog/?rules=true), the workflow will be automatically indexed.
   - Every GitHub release will trigger the catalog entry to be updated.
- **Snakemake Report** for implicit documentation and presentation of results.
    - Follow the specified [[Report|Results-&-Reports]] structure to enhance reproducibility (via [export](https://gist.github.com/sreichl/c6bda9e4193329ead05e5f2a39b22709) of used software and configuration) and to ensure module composability.
- **Result directory**
    - Follow the specified [[Result|Results-&-Reports]] structure to enhance reproducibility (via [export](https://gist.github.com/sreichl/c6bda9e4193329ead05e5f2a39b22709) of used software and configuration) and to ensure module composability.
- **Software Management with [conda](https://docs.conda.io/en/latest/)** for reproducibility and portability.
  - Specify the exact version of every entry in your conda environment specification files (`workflow/envs/*.yaml`).
  - (CAVEAT: Currently **not** recommended due to an unresolved [Snakemake issue](https://github.com/snakemake/snakemake/issues/3212)) For maximal compatibility define your [global workflow dependencies](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html#global-workflow-dependencies) in `workflow/envs/global.yaml` containing all required software for the execution of the `Snakefile`.
- **Workflow specific profile**
  - Provide a [workflow specific profile](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles) in `workflow/profiles/default/config.yaml` for workflow-specific parameters or resources.
- Use the `min_version` directive in your `Snakefile`
  ```python
  ##### set minimum snakemake version #####
  min_version("8.20.1")
  ```
- (COMING SOON) Containerization with Docker/Singularity for OS-level virtualization.
    - This final virtualization frontier will be explored and implemented across all MrBiomics modules in the future.
    - Automated containerization has been supported since Snakemake 6.0.0 (released 2021-02-26).
- **Add the `{module}` to the summary table** with all modules in this repository's README under [Modules](https://github.com/epigen/MrBiomics?tab=readme-ov-file#-modules).

# Checklist
- [ ] GitHub repository with README, LICENSE, CITATION.cff, [Snakemake Workflow Catalog entry](https://snakemake.github.io/snakemake-workflow-catalog/), conda `YAML`specifications with exact versions, and automated GitHub checks.
- [ ] Zenodo repository via GitHub webhook.
- [ ] GitHub release to trigger Zenodo DOI generation.
- [ ] Add general and version-specific DOI to the GitHub README, CITATION.cff, and MrBiomics [Modules](https://github.com/epigen/MrBiomics?tab=readme-ov-file#-modules).
- [ ] Final GitHub release with minor version bump including generated DOI.



