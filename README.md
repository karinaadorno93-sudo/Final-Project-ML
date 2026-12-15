# Inventory Prioritization with Gaussian Mixture Models and K-Means

Machine Learning final project reproducing the Gaussian Mixture Model from Zowid et al. (2019) and comparing it with K-Means to prioritize 47 hospital inventory items.

## Business Question

Which inventory items should be prioritized?

## Research Paper

Zowid, F. M., Babai, M. Z., Douissa, M. R., & Ducq, Y. (2019). Multi-criteria inventory ABC classification using Gaussian Mixture Model. *IFAC-PapersOnLine, 52*(13), 1925–1930.

[Read the research paper](https://doi.org/10.1016/j.ifacol.2019.11.484)

## Dataset

The dataset consists of 47 stock keeping units (SKUs) from a hospital respiratory therapy unit. The data are available in Table 1 of the research paper.

Each SKU is described by three features:

- **Annual dollar usage** — the dollar value of the units used in a year.
- **Average unit cost** — the average cost per unit.
- **Lead time** — the time between placing an order and receiving it.

## Objective and Methodology

The project aims to reproduce the paper’s ABC inventory classification using a Gaussian Mixture Model (GMM). The reproduction involves scaling the three features to a 0–1 range and fitting a GMM with three components. The paper’s reported Silhouette Score of **0.36221** and cluster sizes of **10, 16, and 21 items** serve as reference points.

## Individual Contribution

The project compares the reproduced Gaussian Mixture Model (GMM) with K-Means using the same 47 inventory items, the same three normalized features, and three clusters for each model.

The Silhouette Score measures how closely items fit within their own cluster and how well the clusters are separated. Higher scores indicate better-defined clusters.

After matching the cluster labels across models, the analysis identifies which inventory items are assigned to different groups and discusses how these changes could affect inventory priorities.

## Results

| Model | Silhouette Score |
|---|---:|
| Reproduced GMM | 0.36221 |
| K-Means | 0.40399 |

The reproduced GMM recovered the published assignments for all 47 SKUs.
K-Means improved the Silhouette Score by 0.04178. After aligning the
cluster labels, both models assigned 44 of 47 SKUs to corresponding
groups, with an Adjusted Rand Index of 0.807. The 3D comparison highlights
the three items that changed groups: SKUs 9, 12, and 23.

## How to Run

1. Install the project dependencies with `pip install -r requirements.txt`.
2. Place `Hospital inventory.csv` and `paper_gmm_labels.csv` in the same
   directory as the notebook.
3. Open the notebook in Jupyter and run all cells from top to bottom.

The inventory values and the published GMM assignments come from Table 1
of Zowid et al. (2019).
