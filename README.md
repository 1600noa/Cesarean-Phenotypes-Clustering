# Preoperative Phenotypes in Cesarean Delivery

**A stability-aware clustering analysis of 37,507 cesarean-delivery cases**

Capstone project (grade: 96) · B.Sc. in Digital Technologies in Medicine, Holon Institute of Technology
Data Science specialization · In collaboration with Sheba Medical Center

## Overview

This project identifies clinically coherent **preoperative patient phenotypes** in cesarean delivery, using only information available before surgery. Intraoperative, medication, and postoperative variables were deliberately withheld from the clustering and examined only afterward, for descriptive validation — so the discovered structure cannot be an artifact of outcome leakage.

The dataset (not included in this repository — see *Data confidentiality*) contained **37,507 cases** and **125 variables**.

## Key findings

A stable **two-phenotype solution** emerged from a six-feature preoperative model (maternal age, cervical dilation, birth number, fetus count, pregnancy number, and main surgical indication):

| Phenotype | Share of cohort | Profile |
|---|---|---|
| Scheduled / repeat cesarean | **86.3%** | Planned or repeat cesarean delivery with minimal cervical dilation |
| Advanced-labor / urgent intrapartum cesarean | **13.7%** | Cesarean after advanced labor, typically following an attempted vaginal delivery |

- **Stability:** mean silhouette 0.413, mean repeat-stability adjusted Rand index (ARI) 0.836, and 97.6% mean patient-level agreement across repeated samples.
- **Sensitivity:** removing cervical dilation alone collapsed the structure (stability ARI fell to 0.217), showing the phenotypes reflect a genuine clinical pattern rather than a single dominant variable — and that dilation is central to it.
- **Outcome validation (descriptive, unadjusted):** the advanced-labor/urgent phenotype was associated with longer median length of stay, higher estimated blood loss, and higher recorded maternal and neonatal morbidity.

## What we did

- **Clinical data auditing and cleaning** of a complex real-world dataset: 125 raw variables audited, conflicting length-of-stay fields resolved, high-cardinality categorical fields reduced into clinically grounded groupings.
- **Anonymization**, including de-identification of free-text operative notes (the notes were not used in the clustering model).
- **Medication standardization:** 775 raw medication strings mapped into 18 therapeutic families (plus an "Other" category).
- **Temporal feature design:** variables separated into pre-, intra-, and postoperative blocks, with only preoperative features entering the clustering — a leakage-resistant design.
- **Missing-data handling guided by clinical meaning:** missingness was treated as information, not silently imputed.
- **Stability-aware clustering:** weighted Gower distance (mixed numeric/categorical variables, pairwise missing values) with average-linkage hierarchical clustering and a CLARA-like consensus procedure across repeated random samples.
- **Sensitivity experiments:** systematically removing or auditing candidate features (vaginal-delivery trial status, surgical urgency, labor-onset labels, cervical dilation) to test whether the structure survives.

## Tools

Python (Pandas, NumPy, SciPy, Scikit-learn) · Matplotlib / Seaborn · Jupyter Notebook

## Repository structure

```text
├── notebooks/
│   ├── preliminary-analysis/   # Anonymization, hospitalization-time and drug analyses
│   └── clustering/             # Feature preparation, classification and clustering experiments
├── docs/
│   ├── project-report.pdf      # Full project report
│   ├── presentation.pdf        # Project presentation
│   └── poster.pdf              # Project poster
└── README.md
```

Notebook outputs are cleared; the code documents the full methodology.

## Data confidentiality

The clinical data used in this project belongs to Sheba Medical Center and is **not included in this repository** — no patient data, extracts, or identifying details are published here. This repository contains code, methodology, and aggregate results only.

## Future work

Regression-based outcome modeling on top of the discovered phenotypes, and NLP-based use of the de-identified operative notes.

## Authors

Noa Galanti & Amit Savery
