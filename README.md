# Employee Attrition Prediction

## Overview
This project is a Machine Learning classification project that predicts whether an employee is likely to leave a company using HR analytics data.

The goal is to help HR teams identify potential employee attrition and support better employee retention decisions.

## Dataset
**IBM HR Analytics Employee Attrition & Performance Dataset**

The dataset contains employee-related information such as age, job role, monthly income, overtime, job satisfaction, and other HR attributes.

The target variable is `Attrition`:
- `Yes (1)`: Employee leaves the company.
- `No (0)`: Employee stays in the company.

Download the dataset from Kaggle and upload the CSV file when running the notebook.

## Project Workflow

1. Problem Understanding
2. Data Loading and Exploration
3. Exploratory Data Analysis (EDA)
4. Data Cleaning and Preprocessing
5. Feature Engineering and Encoding
6. Train-Test Splitting
7. Model Training and Comparison
8. Hyperparameter Tuning using GridSearchCV
9. Classification Threshold Optimization
10. Model Evaluation
11. Feature Importance Analysis
12. Employee Attrition Prediction
13. Model Saving and Reloading

## Machine Learning Models

The following models were implemented and compared:

- Dummy Classifier (Baseline)
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

Random Forest was further optimized using GridSearchCV and validation-based threshold selection.

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Classification Report

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required libraries using:

   `pip install -r requirements.txt`

4. Download the IBM HR Analytics Employee Attrition dataset from Kaggle.
5. Upload the dataset CSV file when prompted by the notebook.
6. Run all notebook cells from top to bottom.

## Project Files

- `Employee_Attrition_Prediction.ipynb`: Main project notebook.
- `requirements.txt`: Required Python libraries.
- `README.md`: Project documentation.

## Limitations

- The dataset may not represent every company or industry.
- Historical correlations do not necessarily imply causation.
- HR data may contain biases.
- Predictions should be used as decision-support information, not as the sole basis for employment decisions.

## Future Improvements

- External validation using real organizational data.
- Model calibration.
- Fairness and bias analysis.
- Performance monitoring over time.
- Deployment through a web application.

---

**Note:** This project is an educational Machine Learning project.
