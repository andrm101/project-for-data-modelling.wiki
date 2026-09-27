# A3 Clustering Analysis

**Comparative clustering analysis (K-Means, Gaussian Mixture Models, Agglomerative/hierarchical clustering) on the A3 benchmark dataset (Kärkkäinen & Fränti, 2002) — 7,499 points, K=48 reference clusters.**

Cluster validity assessed via silhouette score, TD² (compactness), Adjusted Rand Index stability across repeated random-state runs, BIC/AIC (for GMM), and Davies-Bouldin/Calinski-Harabasz indices — not visual inspection alone.

## Data

A3 is a synthetic 2D clustering benchmark (University of Joensuu, Dept. of Computer Science, Report A-2002-6) purpose-built to test clustering algorithms against a known ground-truth structure of 50 approximately-Gaussian clusters (K=48 used here for the sklearn model fits; the dataset ships with a reference GA-based codebook solution, `a3-ga-cb.txt`/`a3-ga.pa`, used as an external comparison point). 7,499 points total.

## Results — 4-way method comparison

| Algorithm | TD² (compactness, lower better) | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ | σ(TD²) instability | Time (s) |
|---|---|---|---|---|---|---|
| K-Means (random init) | 39,069,955,716 | 0.544 | 0.675 | 18,167 | 5,426,930,806 | 2.08 |
| **K-Means++** | 30,816,969,495 | **0.594** | 0.546 | 23,073 | 1,107,939,138 | **0.21** |
| GMM/EM | 31,579,919,901 | 0.590 | 0.544 | 22,529 | 1,261,222,557 | 0.78 |
| GA-VQ (reference, external) | **28,952,407,208** | 0.604 | 0.519 | 24,578 | — | — |

**Headline finding: initialization matters more than algorithm family.** K-Means with random initialization is dominated on every metric by K-Means++ — nearly 5× the compactness variance across restarts (σ(TD²) = 5.4B vs. 1.1B) despite fitting 10× slower relative to its own instability. Once properly initialized, K-Means++ is competitive with GMM/EM on this dataset (silhouette 0.594 vs. 0.590, comparable TD²) and both come within ~6-9% of the specialized reference GA-VQ solution's compactness (28.95B) — a genetic-algorithm vector-quantization method purpose-built for this exact benchmark, which unsurprisingly wins outright but at a cost the general-purpose methods don't pay (no runtime reported for reference; standard sklearn methods complete in under 3 seconds).

See [Cluster Validity Methodology](Cluster-Validity-Methodology) for how stability, TD², and the GMM covariance-type/linkage sweeps were computed.

## Figures

![Silhouette score comparison across methods](images/06_silhouette_comparison.png)
*K-Means++ and GMM/EM are statistically comparable; random-init K-Means trails both.*

![K-Means stability under repeated random-state runs (Adjusted Rand Index)](images/10_kmeans_stability_ari.png)
*ARI agreement between repeated fits — quantifies how much a single run's cluster assignment should be trusted.*

![Agglomerative clustering dendrogram](images/04_dendrogram.png)
*Hierarchical structure recovered by agglomerative clustering, linkage-swept.*

![GMM cluster assignment](images/02_gmm_clusters.png)
*Gaussian Mixture Model soft-cluster assignment on the A3 point cloud.*

![TD² compactness comparison](images/08_td2_comparison.png)
*Total squared-distance compactness across all methods, including the external GA-VQ reference.*

## Architecture

```mermaid
flowchart TD
    Data["A3 set.txt — 7,499 points"] --> Prep["main.py"]
    Prep --> KMeans["KMeans k=48 + elbow/stability sweeps"]
    Prep --> GMM["Gaussian Mixture Model + covariance-type sweep"]
    Prep --> Agg["Agglomerative clustering + linkage sweep, dendrogram"]
    KMeans --> Metrics["silhouette_score, TD2, adjusted_rand_score"]
    GMM --> Metrics
    Agg --> Metrics
    Metrics --> RootPlots["01-14_*.png"]
    Data --> Analysis["analysis.py — independent 2nd comparison"]
    Analysis --> OutputPlots["output/ — fig1-fig12, metrics_summary.csv"]
    RootPlots --> Deck["generate_pptx.py"]
    OutputPlots --> Deck
    Deck --> PPTX["A3_Clustering_Analysis.pptx"]
```

## Pages

- [Cluster Validity Methodology](Cluster-Validity-Methodology)
