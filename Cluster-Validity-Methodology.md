# Cluster Validity Methodology

Because clustering has no ground-truth labels to score against with ordinary accuracy, this project uses four complementary validity checks rather than relying on any single number (or, worse, visual inspection alone).

## 1. Silhouette score, Davies-Bouldin, Calinski-Harabasz — internal validity

Standard internal cluster-quality indices computed once per fitted model at K=48: silhouette (higher better, in [-1,1]), Davies-Bouldin (lower better — ratio of within-cluster to between-cluster distances), Calinski-Harabasz (higher better — variance-ratio criterion). All three metrics agree on the qualitative ranking (K-Means++ ≈ GMM/EM > random-init K-Means), which is itself a useful cross-check — internal indices can disagree with each other on some datasets, and here they don't.

## 2. TD² (total squared distance) — compactness

TD² sums squared distances from each point to its assigned cluster center — the same quantity K-Means directly minimizes (its inertia), reported here for every method (including GMM and the external GA-VQ reference) as a common currency for compactness comparison across model families that don't all optimize the same objective natively.

## 3. Stability via Adjusted Rand Index across repeated random-state runs

**The question this answers:** if you re-ran the same algorithm with a different random seed, would you get essentially the same clustering back? A method whose result changes drastically run-to-run is not trustworthy regardless of how good any single run's silhouette score looks.

**Procedure (K-Means):** fit K-Means at each K in `range(2, 51)` across `N_STATES=10` different random seeds; compute the Adjusted Rand Index (ARI) pairwise between all 10×9/2=45 run pairs at each K; report the distribution of pairwise ARI (mean/spread) per K.

**Procedure (GMM):** same logic, `GMM_STATES=5` seeds at the fixed K=48, per covariance type (`full`, `tied`, `diag`, `spherical`), 5×4/2=10 pairwise ARI comparisons per covariance type.

**Result:** K-Means++ shows substantially lower TD² instability (σ=1.11B) than random-init K-Means (σ=5.43B) — nearly a 5× reduction in run-to-run variance from initialization alone, at essentially no runtime cost (K-Means++'s smarter initialization is a one-time O(n·k) pass, not a repeated optimization).

## 4. Model-selection sweeps

- **K-Means elbow + silhouette sweep:** inertia and silhouette computed across `k_range = 2..50`, with `delta_td2` (successive inertia ratios) used to help locate the elbow quantitatively rather than by eye.
- **GMM covariance-type sweep:** `full`, `tied`, `diag`, `spherical` covariance structures compared on log-likelihood, BIC, and AIC — BIC/AIC penalize the extra parameters of less-constrained covariance types (`full` has the most free parameters), so the comparison is a genuine model-selection exercise, not just "which fits best on the training data."
- **Agglomerative linkage sweep:** multiple linkage criteria (e.g. `ward`, `complete`, `average`) compared via the same silhouette/TD²/ARI battery, visualized via `13_agg_linkage_scatter.png` and `14_agg_linkage_metrics.png`, with the dendrogram (`04_dendrogram.png`) providing a complementary structural view that the flat metrics alone don't show (e.g. how balanced the hierarchy is, whether there's an obvious natural cut height).

## External reference comparison

The A3 dataset ships with a genetic-algorithm vector-quantization (GA-VQ) reference solution (`a3-ga-cb.txt` codebook, `a3-ga.pa` partition), from the same University of Joensuu report that introduced the dataset (Kärkkäinen & Fränti, 2002) as a clustering-algorithm benchmark. Including it in the comparison table is a deliberate choice: it shows where general-purpose sklearn methods stand relative to a method purpose-built and tuned for exactly this benchmark, rather than only comparing sklearn methods against each other (which would risk over-stating how good "the best of these four" actually is in absolute terms).

## A second, independently-built comparison (`analysis.py`)

`analysis.py` reproduces the KMeans/GMM comparison independently of `main.py` — a from-scratch second implementation rather than a refactor of the first — writing its own figure set (`output/fig1_raw_data.png` … `fig12_comparison_grid.png`) and its own `output/metrics_summary.csv`. Running two independently-coded analyses of the same data and confirming they agree is a basic but effective robustness check against implementation bugs in either one.

---

**Software:** scikit-learn (`KMeans`, `GaussianMixture`, `AgglomerativeClustering`, `silhouette_score`, `adjusted_rand_score`), scipy (`linkage`, `dendrogram`). Presentation deck built via `python-pptx` (`generate_pptx.py`). Full written analysis: `A3 Sets - Research Paper.pdf` is the original A3-benchmark reference paper (Kärkkäinen & Fränti, 2002), included as the dataset's primary citation, not this project's own writeup.
