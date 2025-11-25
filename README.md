# Liver Cancer Diagnosis with Stacking Ensemble — Independent Reimplementation

## Stacking Ensemble Learning

Stacking combines predictions from diverse base models (KNN, MLP, SVM, RF) using a meta-learner trained on their validation outputs. K-fold cross-validation prevents overfitting by generating reliable meta-features. This approach improves generalization and robustness, especially on noisy, high-dimensional gene expression data, enhancing liver cancer diagnosis accuracy.

## Dataset

The gene expression dataset used is included in the `Dataset/` folder as a CSV file.
