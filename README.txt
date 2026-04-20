# MSCS_634_ProjectDeliverable_3

## Overview
This project applies classification, clustering, and association rule mining techniques to analyze student performance data.

## Dataset
The dataset contains demographic, social, and academic features of students.

## Project Structure

MSCS_634_ProjectDeliverable_3/
│
├── notebook/
│ └── deliverable_3.ipynb
├── data/
│ └── student-por.csv
├── images/
│ ├── confusion_matrix.png
│ ├── roc_curve.png
│ ├── clustering.png
│ └── association_rules.png
└── README.md


## Classification
- Models used:
  - Decision Tree
  - K-Nearest Neighbors (KNN)
- Hyperparameter tuning performed using GridSearchCV
- Evaluation metrics:
  - Confusion Matrix
  - Accuracy, Precision, Recall, F1 Score
  - ROC Curve (AUC)

## Clustering
- Algorithm: K-Means (k=3)
- PCA used for visualization

### Insights:
- Cluster 0: Low-performing students
- Cluster 1: Average-performing students
- Cluster 2: High-performing students

## Association Rule Mining
- Algorithm: Apriori

### Key Findings:
- Higher study time and parental support increase likelihood of passing
- Strong relationships identified using lift metric

## Challenges
- Handling categorical variables
- Feature scaling for KNN and clustering
- Interpreting clusters meaningfully

## Conclusion
Machine learning techniques successfully identified patterns and predicted student success, providing insights useful for educational improvement.
