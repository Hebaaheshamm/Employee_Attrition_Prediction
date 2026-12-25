# Employee Attrition Prediction

A Python machine-learning classification project that predicts employee attrition using the IBM HR Analytics Employee Attrition dataset. The project compares five classifiers, tunes Random Forest with GridSearchCV, selects a classification threshold using validation data, and evaluates the final model on a held-out test set.

## Final experiment results

The tuned Random Forest was selected as the balanced candidate using a validation-selected threshold of **0.30**.

| Test metric | Tuned Random Forest |
|---|---:|
| Accuracy | 0.7925 |
| Precision | 0.3971 |
| Recall | 0.5745 |
| F1-score | 0.4696 |
| ROC-AUC | 0.7725 |

The default-threshold Logistic Regression baseline had F1 = 0.4511, precision = 0.3488, recall = 0.6383, and ROC-AUC = 0.8032. Logistic Regression may be preferable if minimizing false negatives is the primary goal; the tuned Random Forest provides a better precision/F1 balance in this run.

The Dummy baseline's accuracy was 0.8401 despite zero positive-class precision, recall, and F1. This shows why accuracy alone is misleading for this imbalanced dataset.

## Dataset

The project uses the IBM HR Analytics Employee Attrition & Performance dataset. The CSV is not committed to this repository. Place it at `data/WA_Fn-UseC_-HR-Employee-Attrition.csv` before running the notebook. Review the original dataset source and license terms before redistribution. Do not add private or organization-specific employee records to a public repository.

## Workflow

1. Load and inspect the dataset.
2. Perform exploratory data analysis.
3. Prepare the target and features.
4. Split data into training and test sets.
5. Preprocess numeric and categorical features within pipelines.
6. Compare Dummy, Logistic Regression, KNN, Decision Tree, and Random Forest.
7. Tune Random Forest using GridSearchCV.
8. Select a classification threshold using validation data.
9. Evaluate the final model on held-out test data.
10. Inspect feature importance and demonstrate predictions.

## Technologies

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn, Joblib, Jupyter Notebook.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook Employee_Attrition_Prediction.ipynb
```

The notebook expects the dataset at `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`.

## Files currently committed

- `README.md` — project overview, workflow, and verified evaluation summary.
- `requirements.txt` — Python dependencies.
- `.gitignore` — ignores local data and generated model binaries.
- `results/` — model comparison, ROC-AUC, threshold selection, final test metrics, and feature importance CSV files.

**Project completion note:** The executed notebook and dataset are included in the prepared project bundle, but the notebook binary has not yet been committed to this repository.

## Limitations and responsible use

This public sample dataset may not represent every company or workforce. Historical associations are not causal explanations, and HR datasets may encode bias. The model is educational and must not be used as the sole basis for hiring, promotion, termination, or other employment decisions. Any real deployment requires organization-specific validation, privacy safeguards, fairness evaluation, stakeholder-approved error costs, and ongoing monitoring.
