To ensure sustainable development, implicit documentation, and reproducibility each `{module}` has to fulfill the following requirements:
- **GitHub repository** for development and version control.
    - Descriptive name (i.e., what it does and its purpose e.g, `dea_limma`) using Snakecase i.e., split by underscores `_`.
    - `README` according to the provided [template](https://github.com/epigen/mr.pareto/blob/main/README_template.md).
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
    - via [automated GitHub hook](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content) 
    - every GitHub release will trigger the creation of a new release in the Zenodo repository, and thereby a new DOI
    - the Zenodo repository will be annotated using the provided information in the CITATION.cff file in your GitHub repository
    - there is one permanent DOI that can be used to reference/cite all releases/versions of a given repository. We recommend using this DOI and the release version for referencing e.g., in publications
    - add the dynamic DOI badge to the GitHub repository
    - add the permanent project DOI to the README in the introduction, in the methods, at the bottom (Zenodo link), and to the CITATION.cff.
- **[Snakemake Workflow Catalog](https://snakemake.github.io/snakemake-workflow-catalog/) entry** to increase visibility and findability.
   - increase visibility by fulfilling the requirements for [Standardized Usage](https://snakemake.github.io/snakemake-workflow-catalog/?rules=true)
   - every GitHub release will trigger the entry to be updated
- **Snakemake Report** for implicit documentation and collaboration
    - following the specified [[Report|Results-&-Reports]] structure to enhance reproducibility (via export of used software and configuration) and ensure module compatibility
- **Result directory**
    - following the specified [[Result|Results-&-Reports]] structure to enhance reproducibility (via export of used software and configuration) and ensure module compatibility
- **Software Management with [conda](https://docs.conda.io/en/latest/)** for reproducibility and portability.
  - specify the version of every entry in your conda environment specification files (`workflow/envs/*.yaml`)
- (COMING SOON) Containerization with Docker/Singularity for OS-level virtualization
    - this final virtualization frontier is to be explored and implemented across all MR.PARETO modules
    - automated containerization has been supported since Snakemake 6.0.0 (released 2021-02-26)
- Finally, add the `{module}` to the summary table with all modules in this repository's README under [Modules](https://github.com/epigen/mr.pareto?tab=readme-ov-file#modules).

# Checklist
- [ ] GitHub repository with README, LICENSE, CITATION.cff, [Snakemake Workflow Catalog entry](https://snakemake.github.io/snakemake-workflow-catalog/), conda `YAML`specifications with exact versions.
- [ ] Zenodo repository via GitHub webhook.
- [ ] GitHub release to trigger Zenodo DOI generation.
- [ ] Add general and version-specific DOI to the GitHub README, CITATION.cff and MR.PARETO [Modules](https://github.com/epigen/mr.pareto?tab=readme-ov-file#modules).
- [ ] Final GitHub release with minor version bump including generated DOI.



