# Employee Attrition Prediction

A Machine Learning classification project that explores employee attrition using HR analytics data. The notebook covers data exploration, preprocessing, model comparison, hyperparameter tuning, threshold selection, evaluation, feature importance, and reusable predictions.

> **Project status:** The notebook is uploaded as a source notebook. It currently has no saved cell outputs, and its final recommendation section is a prompt to be completed after running the experiment. Do not interpret this repository as containing verified model metrics until the notebook has been executed successfully.

## Objective

Predict whether an employee is likely to leave the company (`Attrition = Yes`) using the IBM HR Analytics Employee Attrition & Performance dataset. The intended use is decision support for exploring retention risks, not automated employment decisions.

## Dataset

**IBM HR Analytics Employee Attrition & Performance** (commonly distributed through Kaggle).

The target column is `Attrition`:
- `Yes` → 1 (employee leaves)
- `No` → 0 (employee stays)

The dataset is not included in this repository. Obtain it from its original Kaggle source and upload the CSV when prompted by the notebook. Please review the dataset's license and terms before reuse.

## Workflow

1. Problem definition and target identification
2. Data loading, structure inspection, descriptive statistics, missing values and duplicates
3. Exploratory Data Analysis (EDA)
4. Feature/target separation and removal of identifier or constant columns
5. Stratified train/test split
6. Preprocessing with categorical encoding and numerical scaling in pipelines
7. Baseline and classifier training
8. Model comparison and evaluation
9. Random Forest hyperparameter tuning with GridSearchCV
10. Validation-based classification threshold selection
11. Final evaluation on the held-out test set
12. Feature importance and single-/multi-employee prediction examples
13. Exporting evaluation tables and saving/reloading model artifacts

## Models

The notebook implements:
- Dummy Classifier (most-frequent baseline)
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

Random Forest is further tuned using GridSearchCV. A classification threshold is selected using validation data, while the held-out test set is reserved for final evaluation.

## Evaluation

The notebook calculates Accuracy, Precision, Recall, F1-score and ROC-AUC, and creates confusion matrices, classification reports and ROC/threshold visualizations.

**No performance figures are stated here** because the uploaded notebook has not been executed and contains no saved outputs. Run it to generate project-specific results before making a final model recommendation.

## Repository Structure

```
Employee_Attrition_Prediction/
├── Employee_Attrition_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Requirements

Python 3.9+ is recommended. Install dependencies with:

```bash
pip install -r requirements.txt
```

## Run the Notebook

1. Clone or download this repository.
2. Open `Employee_Attrition_Prediction.ipynb` in Google Colab or Jupyter Notebook.
3. Install the dependencies.
4. Download the IBM HR Analytics dataset from Kaggle and upload the CSV when prompted (the notebook currently uses Google Colab's upload interface).
5. Run all cells from top to bottom.
6. Review the computed metrics and complete the final recommendation based on the actual validation/test results.

## Generated Artifacts

When the corresponding notebook cells are run, the notebook exports:
- `all_models_comparison.csv`
- `models_roc_auc.csv`
- `final_project_results.csv`
- `validation_threshold_optimization.csv`
- `test_threshold_comparison.csv`
- `final_feature_importance.csv`
- `final_employee_attrition_model.pkl`
- `optimal_threshold.pkl`
- `employee_attrition_feature_columns.pkl`

These are generated outputs and are not included by default. Avoid committing large or sensitive datasets and model artifacts unless there is a clear reason and the data license permits it.

## Limitations and Responsible Use

- The dataset may not represent every company, industry, or country.
- Historical correlations do not prove that a feature causes employee attrition.
- HR datasets may encode historical biases.
- Predictions should support careful human review, not determine hiring, promotion, termination, or other employment decisions.
- Any real-world use requires organizational validation, fairness assessment, privacy safeguards, and ongoing monitoring.

## Future Improvements

- Validate on data from a real organization (with appropriate permissions).
- Assess calibration and decision thresholds against documented business costs.
- Conduct fairness and subgroup performance analysis.
- Monitor drift and model performance over time.
- Consider a deployment interface only after validation.

---

**Educational project — not a production HR decision system.**
