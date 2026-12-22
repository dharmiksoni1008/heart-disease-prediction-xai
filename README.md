# Heart Disease Prediction with Explainable AI

Source code for the MSc Computing dissertation **"Comparative Analysis of Machine Learning Models for Heart Disease Prediction with Explainable AI"**, University of Huddersfield.

Author: Dharmik Hiteshbhai Patadiya

## What the project does

- Compares five models: Logistic Regression, Decision Tree, Random Forest, Support Vector Machine and XGBoost
- Tunes Random Forest with Grid Search (108 combinations, five-fold cross-validation)
- Explains the tuned Random Forest with SHAP
- Measures how duplicate records change the results

## Files

| File | Purpose |
|---|---|
| `Heart_Disease_Project.ipynb` | All code, figures and results |
| `requirements.txt` | Python packages needed |

## Dataset

The dataset is **not included** in this repository. Download `heart.csv` from Kaggle:

https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

It is based on the UCI Heart Disease data (Janosi et al., 1989, https://doi.org/10.24432/C52P4X). The file has 1,025 rows, of which 723 are exact duplicates. After removing them, 302 distinct records remain. The target column is used as it is coded in the Kaggle file.

## How to run

**Google Colab**

1. Put `heart.csv` in the top folder of your Google Drive.
2. Open the notebook in Colab and select Runtime → Run all.

**On your own computer**

1. Put `heart.csv` in the same folder as the notebook.
2. Run:

```
pip install -r requirements.txt jupyter
jupyter notebook Heart_Disease_Project.ipynb
```

## Results on the 61 test records (%)

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 80.3 | 80.0 | 84.8 | 82.4 | 87.1 |
| Decision Tree | 80.3 | 81.8 | 81.8 | 81.8 | 80.2 |
| SVM | 77.0 | 77.1 | 81.8 | 79.4 | 84.2 |
| Random Forest | 75.4 | 76.5 | 78.8 | 77.6 | 86.1 |
| XGBoost | 72.1 | 75.0 | 72.7 | 73.8 | 85.0 |

McNemar's tests found no significant difference between Logistic Regression and any other model.

Step 39 of the notebook compares the results with the values reported in the dissertation.

## Note

This is an academic project. It is not a tool for medical diagnosis.
