# PDL1-inhi-predictor-code
Code-only Jupyter notebooks for the PDL1 inhibitor ML workflow (classification + regression).
# PDL1 Machine Learning Pipeline (Reproducible Code)

This repository provides the **code implementation** of the machine learning
workflow described in the manuscript in Bioorganic Chemistry:

**“PDL1-inhi.predictor: a two-tiered machine learning framework for predicting and prioritizing PDL1 inhibitors”**

⚠️ This repository contains **codes_for_reproducing**.  
Datasets could be downloaded from open database.

---

## Overview

The pipeline integrates:
- Molecular similarity-based deduplication
- Bemis–Murcko scaffold-based data splitting
- Drug-likeness filtering (Lipinski's Rule of Five)
- Chemical space analysis
- Machine learning classification (Random oversampling) and regression models
- Virtual screening and docking preparation utilities

Each Jupyter notebook corresponds to one methodological step in the paper.

---

## Notebooks

| Notebook | Description |
|--------|------------|
| `Morgan_similarity_0.99delete.ipynb` | Similarity-based deduplication using Morgan fingerprints |
| `Bemis_murcko_scaffoldsplit.ipynb` | Scaffold-based train/test splitting |
| `Split_traing_test_dataset_stratify.ipynb` | Stratified dataset splitting |
| `Lipinski's_rule_of_five.ipynb` | Drug-likeness filtering |
| `molecular_cluster.ipynb` | Chemical space clustering and PCA |
| `ML_model_RandomOverSampler.ipynb` | ML training with class imbalance handling |
| `Prediction.ipynb` | Activity and affinity prediction |
| `Backbone_similarity.ipynb` | Structural similarity analysis |
| `Docking_smile_to_sdf.ipynb` | SMILES to SDF conversion for docking |
| `forwebpage.ipynb` | Batch prediction logic used in the web server |

---

## Data Availability

Datasets used in this study were obtained from:
- ChEMBL
- PubChem BioAssay
- Commercial compound libraries

Due to licensing and size limitations, **no data are included in this repository**.

---

## Requirements

python>=3.9
rdkit
scikit-learn
imbalanced-learn
pandas
numpy
matplotlib
seaborn
jupyter


---

## Citation

If you use this code, please cite the associated publication (https://doi.org/10.1016/j.bioorg.2025.109182).
