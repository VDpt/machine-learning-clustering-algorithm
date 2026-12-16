# Chapter 4: Unsupervised Learning — Comparison & Implementation of 7 Clustering Algorithms

Name: Seada Hussen  
ID Number: 1692/16  
Section:B

## Project Overview

This repository presents a complete theoretical and practical comparison of **7 core clustering algorithms** across four major unsupervised learning families (based on Chapter 4, Slides 15–16 / PDF Pages 17–18).

### Covered Clustering Families & Algorithms

1. Centroid-Based Family:\*\*
   - K-Means: Fast partitioning around arithmetic mean centroids for compact, spherical clusters.
   - K-Medoids (PAM):Outlier-resistant partitioning using actual dataset observations as representative centers.
2. Hierarchical Family:
   - Agglomerative Clustering: Bottom-up merging visualized with a hierarchical dendrogram.
   - Divisive Clustering (`BisectingKMeans`):Top-down recursive splitting into sub-clusters.
3. Density-Based Family:
   - DBSCAN:Discovers arbitrary/curved shapes and flags isolated noise/outliers (`-1`).
   - HDBSCAN:Handles clusters of varying densities without requiring a fixed `eps` radius.
4. Distribution-Based Family:
   - Gaussian Mixture Models (GMM): Probabilistic soft clustering for overlapping elliptical distributions.

## Repository Contents

- `clusteringalgorithmfamilies.ipynb` — Complete Jupyter Notebook containing detailed explanations (_How It Works_, _When & Why to Use It_, _Limitations_), runnable Python demonstrations, inline visualizations, and a summary comparison table.

## How to Run Locally

```bash
pip install numpy pandas matplotlib scikit-learn scipy jupyter
jupyter notebook clusteringalgorithmfamilies.ipynb
```
