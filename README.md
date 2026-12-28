# Cardiac patients: clustering and classification, tabular and ECG

Course project, *Data Analytics for Digital Health*, Department of Computer Science, University of Pisa, 2025/2026 (exchange semester). Group project of two: Alexander Mittet and Dominik Garstenauer. Supervisors: Prof. Anna Monreale and Prof. Francesca Naretto. Full report: [`submission/DM_Report_2.pdf`](submission/DM_Report_2.pdf).

## Results

| Task | Method | Result |
|---|---|---|
| Clustering, tabular | K-means (k=2) | silhouette 0.635 |
| | DBSCAN (eps=6.14) | silhouette 0.868, noise points flagged as outliers, so not directly comparable |
| | Hierarchical Ward (k=3) | silhouette 0.64 |
| Classification, tabular (ischemic vs. non-ischemic) | Gradient Boosting | ROC-AUC 0.930, balanced accuracy 0.860 |
| | Random Forest | AUC 0.924 |
| Clustering, ECG | K-means (k=5), Ward | silhouette 0.210, 0.231 |
| Classification, ECG (1,184 patients, 96 features: PAA, SAX, DFT, HRV) | Shapelet classifier, the best of those tried | F1 0.576, recall 0.661 |

Main predictors in the tabular model: heart failure (`has_hf`), total procedures, valvular disease.

## How to read the weak rows

The ECG results are modest. Clustering silhouettes are low, consistent with continuous physiology rather than discrete phenotypes. For classification, we interpret the result as global approximation features missing subtle ST and T-wave changes.

![PAA approximation of an ECG](tex/plots/3.1_paa_approximation.jpg)
![Tree-based feature importance](tex/plots/4_classification_30_0.png)
![Top shapelets](tex/plots/6.tsc_top_shapelets_visualization.jpg)

## The data and the pipeline

Four linked tables on 4,864 cardiac patients: diagnoses and clinical notes (4,864 x 25), laboratory events (978,503 x 14), microbiology events (15,587 x 14) and procedure codes (14,497 x 6), plus 1,786 ECG Lead II recordings (5,000 samples at 500 Hz).

- Tabular: cleaned non-standard missing values, merged the tables into one patient profile on the patient and admission identifiers, engineered 11 composite clinical features (for example a metabolic stress index, renal injury score, hematologic stability score and procedure density).
- ECG: band-pass (0.5 to 40 Hz) and notch filtering, z-normalisation, detrending, Piecewise Aggregate Approximation (PAA).

## Provenance

Group project of two. Used, not built: scikit-learn, XGBoost, tslearn (shapelets, SAX), scipy signal filters. No custom models. Written in Python with pandas, NumPy, SciPy, UMAP, matplotlib, seaborn, Jupyter and LaTeX.

## Run

```bash
pip install -r requirements.txt            # or: conda env create -f etc/environment.yml
jupyter notebook code/
```

Order: `1.1 df*`, `1.2_create_patient_profile`, `2.1` to `2.4` (clustering), `3.1_timeseries_v2`, `4_classification`, `5-ts-clustering_v2`, `6-ts_2.0 version`. The source data and raw ECG recordings are not distributed with this repo, so a clean clone cannot re-run the notebooks.

```
code/   plots/   tex/   submission/   etc/
```

Exchange semester at the University of Pisa, autumn 2025, as part of the MSc in Computer Science (Machine Learning & Data Science), University of Copenhagen.
