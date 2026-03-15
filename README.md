# Machine Learning QSAR Pipeline for PfCDPK4 Inhibitor Discovery

This repository contains a reproducible machine learning workflow for ligand-based prediction of PfCDPK4 inhibitors using molecular fingerprints and multiple classification algorithms.

## Features

- Scaffold-based external validation
- Repeated stratified cross-validation (5×10)
- Model comparison across 9 ML algorithms
- Statistical comparison of models
- Applicability domain analysis
- Y-randomisation test
- Substructure interpretation of important ECFP4 bits
- External screening of SBVS compounds

## Dataset

Training data consists of experimentally tested compounds classified as:

Active: IC50 < 80 nM  
Inactive: IC50 > 90 nM  

Ambiguous compounds (80–90 nM) were excluded to improve class separation.

Total dataset:

Actives: 77  
Inactives: 79  

## Models Evaluated

- Logistic Regression
- Support Vector Machine
- K-Nearest Neighbors
- Bernoulli Naive Bayes
- Decision Tree
- Random Forest
- Extra Trees
- Gradient Boosting
- AdaBoost

## Validation Strategy

- Murcko scaffold split external test set
- Repeated stratified cross-validation (5 folds × 10 repeats)
- Model selection using Matthews Correlation Coefficient (MCC)

## Performance (Best Model)

Model: K-Nearest Neighbors

External Test Set:

ROC-AUC: 0.873  
MCC: 0.63  
Balanced Accuracy: 0.80  

## Orthogonal Validation

Top compounds from structure-based virtual screening (SBVS) were evaluated with the trained QSAR model to assess concordance between ligand-based and structure-based predictions.
