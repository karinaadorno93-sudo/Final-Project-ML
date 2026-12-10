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

The proposed extension compares the reproduced GMM with K-Means using the same 47 SKUs, features, preprocessing, and number of clusters. The comparison uses the **Silhouette Score** and **Davies–Bouldin Index** to assess cluster quality.

After aligning the cluster labels, the analysis examines which SKUs change groups and how those changes could affect inventory priorities.
