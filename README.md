# Stability-Aware Feature Selection and Mixed-Type Clustering for Socioeconomic Profiling

This repository contains the experiment notebook and selected main-paper artifacts for the socioeconomic profiling benchmark of KIP scholarship applicants.

## Main Notebook

- `Analisis_KIP_KMeans_final.ipynb`

## Main Paper Tables

### Table 2. Dataset and socioeconomic constructs used in the benchmark

| Block | Construct | Attributes | Levels | Role |
| --- | --- | --- | --- | --- |
| Records | 2022 | Candidate records | 181 | Input |
| Records | 2023 | Candidate records | 173 | Input |
| Records | 2024 | Candidate records | 184 | Input |
| Records | Total | Merged records | 538 | Benchmark sample |
| Socioeconomic | Parental occupation | Father job; Mother job | 6 | Nominal profile |
| Socioeconomic | Parental income | Father inc.; Mother inc. | 6 | Ordinal hardship proxy |
| Socioeconomic | Household burden | Dependents | 3 | Ordinal profile |
| Socioeconomic | Housing | Ownership; Land; Building | 5 | Mixed profile |
| Socioeconomic | Utilities | Electricity; Water; MCK | 3-5 | Nominal profile |
| Socioeconomic | Geography / achievement | Distance; Achievement | 5 | Ordinal profile |

### Table 3. Feature-selection outcomes across feature-space schemes

| Feature-selection scheme | Input features | Retained features | Reduction |
| --- | --- | --- | --- |
| FS0_All | 64 | 64 | 0 (0.00%) |
| FS1-Correlation / Cramer’s V | 64 | 64 | 0 (0.00%) |
| FS2-MI Dependency | 64 | 39 | 25 (39.06%) |
| FS3-mRMR-NMI | 64 | 20 | 44 (68.75%) |

### Table 4. Clustering benchmark summary for key configurations

| Role(s) | Model | Feature scheme | K*/feat | Silhouette ↑ | DBI/proxy ↓ | Stability ↑ | Balanced ↑ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Internal-quality; Balanced; Best Gower | Gower-med. | FS3-mRMR-NMI | 7/5 | 0.355200 | 1.541100 | 0.846600 | 0.902200 |
| Stability winner | LCM | FS0-All | 2/13 | 0.107000 | 1.507200 | 0.989400 | 0.729600 |
| Best K-Means | KMeans | FS3-mRMR-NMI | 4/20 | 0.110000 | 2.450500 | 0.612700 | 0.472500 |
| K-Means baseline | KMeans | FS0-All | 5/64 | 0.055100 | 3.999100 | 0.556700 | 0.278600 |
| Mixed baseline | Gower-med. | FS0-All | 3/13 | 0.115600 | 1.558100 | 0.648800 | 0.560300 |

## Main Paper Figures

### Figure 1. Proposed stability-aware feature-selection and mixed-type clustering framework

![Figure 1. Proposed stability-aware feature-selection and mixed-type clustering framework](outputs/main_paper/figures/fig_1_proposed_framework.png)

### Figure 2. Quality-stability landscape and Pareto pattern

![Figure 2. Quality-stability landscape and Pareto pattern](outputs/main_paper/figures/fig_4_quality_stability_benchmark.png)

### Figure 3. Stability and year-wise replication. (a) shows ARI-based seed, subsample, and full-vs-subsample stability for selected configurations. (b) shows year-wise Silhouette scores across the 2022, 2023, and 2024 cohorts.

![Figure 3. Stability and year-wise replication](outputs/main_paper/figures/fig_5_stability_yearwise_replication.png)

### Figure 4. Post-hoc socioeconomic profile heatmap

![Figure 4. Post-hoc socioeconomic profile heatmap](outputs/main_paper/figures/fig_7_cluster_profile_heatmap.png)

