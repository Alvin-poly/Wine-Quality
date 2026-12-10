# Wine Quality Clustering Analysis

## Overview
This project applies **K-Means Clustering** to the Wine Quality dataset to identify natural groupings of wines based on their physicochemical properties. A regression analysis was also performed to compare clustering insights with quality prediction.

## Data Preparation
- Explored feature distributions and correlations.
- Found no missing values.
- Removed the `quality` column for clustering.
- Scaled features using `StandardScaler`.

## Clustering Results
- Used the **Elbow Method** to determine the optimal number of clusters.
- Selected **3 clusters**.
- Achieved a **Silhouette Score of ~0.42**, indicating reasonably separated clusters.

### Cluster Characteristics
- **Cluster 1:** Higher alcohol and sulphates (generally better-quality wines).
- **Cluster 2:** Higher volatile acidity and lower alcohol (generally lower-quality wines).
- **Cluster 3:** Balanced feature values.

## Regression Analysis
A Linear Regression model was used to predict wine quality.

### Key Findings
- **R² ≈ 0.40**
- Most important features:
  - Alcohol (+)
  - Sulphates (+)
  - Volatile Acidity (−)

SHAP analysis confirmed alcohol as the most influential feature.

## Conclusion
Both clustering and regression showed that alcohol, sulphates, and volatile acidity are key factors influencing wine quality. Clustering successfully identified meaningful wine groups without using quality labels, while regression highlighted the strongest predictors of quality.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- SHAP
