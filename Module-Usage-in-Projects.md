As a concrete example, we will apply the [`unsupervised_analysis`](https://github.com/epigen/unsupervised_analysis) module to the [UCI ML hand-written digits dataset](https://archive.ics.uci.edu/ml/datasets/Optical+Recognition+of+Handwritten+Digits) `digits` imported from [sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html). 

# Data
We provide a minimal example of an unsupervised analysis of the [UCI ML hand-written digits datasets](https://archive.ics.uci.edu/ml/datasets/Optical+Recognition+of+Handwritten+Digits) imported from [sklearn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html):
- Configuration
    - configuration: `config/digits/digits_unsupervised_analysis_config.yaml`
    - annotation: `config/digits/digits_unsupervised_analysis_annotation.csv`
- Data (automatically generated within the example)
    - dataset (1797 observations, 64 features): `data/digits/digits_data.csv`
    - metadata (consisting only of the ground truth label "target"): `data/digits/digits_labels.csv`
- Results will be generated in the configured results folder `results/digits/`
- Performance: On an HPC it took less than 7 minutes to complete a full run split into 92 jobs with up to 32GB of memory per job. Excluding conda environment installations.

# Code & Configuration

First, we provide the configuration file for the application of the `unsupervised_analysis module` to `digits` using this specific and predefined structure within your project's [config/config.yaml](https://github.com/epigen/MrBiomics/tree/main/config/config.yaml#L12-L15).
```yaml
#### Datasets and Workflows to include ###
workflows:
    digits:
        unsupervised_analysis: "config/digits/digits_unsupervised_analysis_config.yaml"
```
> [!TIP]
> Recommended folder and naming scheme for config files: `config/{dataset_name}/{dataset_name}_{module}_config.yaml`.

Second, within the main Snakefile ([`workflow/Snakefile`](https://github.com/epigen/MrBiomics/tree/main/workflow/Snakefile)) we have to do three things
- load and parse all configurations into a structured dictionary.
  ```python
  # load configs for all workflows and datasets
  config_wf = dict()

  for ds in config["workflows"]:
      for wf in config["workflows"][ds]:
          with open(config["workflows"][ds][wf], 'r') as stream:
              try:
                  config_wf[ds+'_'+wf]=yaml.safe_load(stream)
              except yaml.YAMLError as exc:
                  print(exc)
  ```
- include the `workflow/rules/digits.smk` analysis snakefile from the rule subfolder (see last step).
  ```python
  ##### load rules (one per dataset) #####
  include: os.path.join("rules", "digits.smk")
  ```
- require all outputs from the used module as inputs to the target rule `all`.
  ```python
  #### Target Rule ####
  rule all:
      input:
          #### digits Analysis
          rules.digits_unsupervised_analysis_all.input,
          ...
  ```
Finally, within the dedicated Snakefile for the analysis of `digits` ([`workflow/rules/digits.smk`](https://github.com/epigen/MrBiomics/tree/main//workflow/rules/digits.smk)) we import the `digits` dataset using a custom rule and script before loading the specified version of the `unsupervised_analysis` module from a local copy or directly from GitHub, provide it with the previously prepared configuration and use a prefix for all (`*`) loaded rules. 
```python
# digits Analysis

### digits - Load data with custom rule and script ####
rule load_digits:
    output:
        data = os.path.join('data','digits','digits_data.csv'),
        labels = os.path.join('data','digits','digits_labels.csv'),
    resources:
        mem_mb=1000,
    threads: 1
    conda:
        "../envs/sklearn.yaml"
    log:
        os.path.join("logs","rules","load_digits.log"),
    script:
        "../scripts/digits/load_digits.py"

### digits - Unsupervised Analysis ####
module digits_unsupervised_analysis:
    snakefile:
        #"/path/to/clone/unsupervised_analysis/workflow/Snakefile"
        github("epigen/unsupervised_analysis", path="workflow/Snakefile", tag="v3.0.0")
    config:
        config_wf["digits_unsupervised_analysis"]

use rule * from digits_unsupervised_analysis as digits_unsupervised_analysis_*
```

> [!TIP]
> Recommended naming scheme:
> - Datasets/projects always in camelCase (no `_` recommended) e.g. `ATACtreated`.
> - Filename for the analysis/dataset-specific rule file:  `./workflow/rules/{dataset_name}.smk`.
> - Module name: `{dataset_name}_{module}`
> - Prefix for the loaded rules: `{dataset_name}_{module}_`.

# Results (_UNDER CONSTRUCTION_)
Below we show selected results to illustrate an unsupervised analysis, mirroring the modules' features.

## Dimensionality Reduction
To visualize high-dimensional data we employed three different approaches: Principal Component Analysis (PCA; linear), Uniform/Density-preserving Manifold Approximation and Projection (dens/UMAP; non-linear), and Heatmaps (not shown).


| Method | Metadata `target` | Feature `pixel_0_2` | Clustering  <br /> Leiden `ModularityVertexPartition` <br /> `euclidean` with knn=`15` |
|--------|--------|--------|--------|
|PCA|![PCA of `digits` colored by metadata target](https://github.com/user-attachments/assets/7cb29509-ee05-4cff-8353-dee69b3bc452)*PCA of `digits` colored by metadata target* | ![PCA of `digits` colored by feature pixel_0_2](https://github.com/user-attachments/assets/725c8c79-cefe-447b-be17-f61b370ae81e)*PCA of `digits` colored by feature pixel_0_2* |![PCA of `digits` colored by clustering](https://github.com/user-attachments/assets/4d4d4333-cf09-4b8a-9ab3-c8404ea43fd5)*PCA of `digits` colored by clustering* |
|UMAP <br /> `euclidean`|![UMAP of `digits` colored by metadata target](https://github.com/user-attachments/assets/8b38ff38-606c-4ff8-ae63-91797b1ab211)*UMAP of `digits` colored by metadata target* | ![UMAP of `digits` colored by feature pixel_0_2](https://github.com/user-attachments/assets/dcf9b5db-1c8b-4f2a-b25a-125ea1b56f1f)*UMAP of `digits` colored by feature pixel_0_2* |![UMAP of `digits` colored by clustering](https://github.com/user-attachments/assets/20a1c699-3769-470e-98f3-8818195b513c)*UMAP of `digits` colored by clustering* |
|densMAP <br /> `euclidean`|![densMAP of `digits` colored by metadata target](https://github.com/user-attachments/assets/222042c4-dd19-40fc-8a77-0010d0776bae)*densMAP of `digits` colored by metadata target* | ![densMAP of `digits` colored by feature pixel_0_2](https://github.com/user-attachments/assets/b4f0207a-84a7-41c6-99b7-baa00ef50976)*densMAP of `digits` colored by feature pixel_0_2* |![densMAP of `digits` colored by clustering](https://github.com/user-attachments/assets/2c704825-8455-42e0-88f2-d725c1ad7a63)*densMAP of `digits` colored by clustering* |

## Cluster Analysis
For clustering, i.e., grouping data points by similarity with respect to their features, we support `Leiden`, a graph-based clustering algorithm, applied directly on the UMAP k-nearest neighbors graph. For the analysis and validation of clustering results we provide `clustree`, external clustering indices for comparison to metadata (not shown) and internal clustering indices in combination with Multi-Criteria-Decision-Making (MCDM) using `TOPSIS` to find the "best" clustering.

![`clustree` for comparing cluster memberships across clustering results](https://github.com/user-attachments/assets/95d0b9c0-3c5a-490a-aacb-44847ab30ec6)*`clustree` for comparing cluster memberships across clustering results*

![Clustering results ranked by MCDM TOPSIS from best to worst](https://github.com/user-attachments/assets/993cc738-57b4-4324-a3ab-1d8f50b9d93e)*Clustering results ranked by MCDM TOPSIS from best to worst*

## Conclusion
To visualize the `digits` dataset we used different dimensionality reduction methods, of which UMAP and densMAP captured the structure best. Then we investigated clustering results and found `Leiden_euclidean_15_ModularityVertexPartition` to fit the data the best, according to internal clustering indices.
Here, we only showed a small selection of results. For a detailed description of all features, e.g., 3D interactive visualizations and diagnostics, check out the [comprehensive module documentation](https://github.com/epigen/unsupervised_analysis#-features).
