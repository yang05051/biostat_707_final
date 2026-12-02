# biostat_707_final
Final project for BIOSTAT 707. 

# Health Data Project
By: Sydney Shimizu (sydney.shimizu@duke.edu), Tirzah Asir (tirzah.asir@duke.edu), Ahmed Hussain (ahmed.hussain1@duke.edu), and Yaoyang Li (yaoyang.li@duke.edu)

## Goals
Our goal is to test whether unsupervised clustering of METABRIC gene expression recovers the PAM50 breast cancer subtypes, whether those clusters are stable under resampling, and how well regularized and tree-based models predict the subtype from a small gene set.

## Repository file guide

### Research question and project overview

| File | What it does |
| --- | --- |
| [README.md](README.md) | Introduces the project, lists team roles, and explains where to find each analysis. |
| [METABRIC_Subtypes.pdf](METABRIC_Subtypes.pdf) | Outlines the research aims, METABRIC data sources, and planned clustering, stability, and prediction methods. |

### Dataset and exploratory analysis

The notebooks use METABRIC data obtained separately from cBioPortal.

| File | What it does |
| --- | --- |
| [SS_707_exploratory_PCA_kmeans_20PCs.ipynb](SS_707_exploratory_PCA_kmeans_20PCs.ipynb) | Joins clinical, mutation, and expression data, examines missingness, and runs PCA and k-means with 20 principal components. It also checks k-means stability across subsamples. |
| [Sydney Description of Code and Main Findings (2).pdf](Sydney%20Description%20of%20Code%20and%20Main%20Findings%20%282%29.pdf) | Gives setup instructions and summarizes the exploratory analysis, gene filtering, PCA, and k-means findings. |

### Clustering

| File | What it does |
| --- | --- |
| [Ward Clustering and comparison to PAM50.ipynb](Ward%20Clustering%20and%20comparison%20to%20PAM50.ipynb) | Applies Ward hierarchical clustering to 20 principal components and compares cluster membership with PAM50 subtype labels. |
| [daniel_experimental/PCA_KMeans_METABRIC_grid.ipynb](daniel_experimental/PCA_KMeans_METABRIC_grid.ipynb) | Varies the number of principal components and k-means clusters, then measures cluster separation, agreement with PAM50, and stability across subsamples. |

### Stability and clustering negative controls

| File | What it does |
| --- | --- |
| [K-Means Negative Control.ipynb](K-Means%20Negative%20Control.ipynb) | Compares k-means clustering on observed expression data with results from shuffling each gene across samples. |
| [Ward Negative Control.ipynb](Ward%20Negative%20Control.ipynb) | Compares Ward clustering on observed expression data with results from shuffling each gene across samples. |
| [daniel_experimental/PCA_KMeans_METABRIC_grid_negative_control.ipynb](daniel_experimental/PCA_KMeans_METABRIC_grid_negative_control.ipynb) | Tests how gene-wise shuffling changes cluster separation, PAM50 agreement, and subsampling stability across the PCA and k-means grid. |

### Prediction

| File | What it does |
| --- | --- |
| [daniel_experimental/PAM50_LASSO_METABRIC.ipynb](daniel_experimental/PAM50_LASSO_METABRIC.ipynb) | Fits multinomial LASSO models with different gene limits and evaluates subtype prediction and probability calibration with nested cross-validation. |
| [daniel_experimental/PAM50_PCA_LASSO_METABRIC.ipynb](daniel_experimental/PAM50_PCA_LASSO_METABRIC.ipynb) | Uses principal components as LASSO inputs and tunes the component count and penalty with nested cross-validation. |
| [daniel_experimental/PAM50_LASSO_METABRIC_negative_controls.ipynb](daniel_experimental/PAM50_LASSO_METABRIC_negative_controls.ipynb) | Reruns both LASSO approaches with shuffled PAM50 labels and compares held-out accuracy with results from the recorded labels. |
| [daniel_experimental/PAM50_LASSO_accuracy_drop.png](daniel_experimental/PAM50_LASSO_accuracy_drop.png) | Plots held-out accuracy for both LASSO approaches with recorded and shuffled labels, overall and by fold. |
| [LASSO Report/PAM50_LASSO_Report.pdf](LASSO%20Report/PAM50_LASSO_Report.pdf) | Summarizes prediction performance, calibration, and label-shuffling results for the two LASSO approaches. |
| [LASSO Report/PAM50_LASSO_Report.tex](LASSO%20Report/PAM50_LASSO_Report.tex) | Provides the editable LaTeX source for the LASSO report. |

## Roles
Sydney: Missingness plots and exploratory analysis, PCA, and k-means clustering

Ahmed: Negative controls and sensitivity runs; lasso model and its calibration. Write up sections on calibration, evaluation of lasso model Brier Score

Tirzah: Hierarchical clustering, comparison of clusters with PAM50, random forest model, writing up sections on hierarchical clustering, stability, the forest and the baselines

Yaoyang: Stability by resampling; random forest, baselines and discrimination. Write up on random forest, baselines and discriminations.

All: Decisions on genes, k range and label  classes; discussion and limitations; fresh-clone test with a README that gives the commands and run time; review code, final presentation

For more information, please see our comprehensive doc titled [METABRIC_Subtypes.pdf](METABRIC_Subtypes.pdf), thanks! :)

