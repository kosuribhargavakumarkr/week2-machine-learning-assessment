# Week 2 – Machine Learning Assessment

## Project Overview

This repository contains my Week 2 Machine Learning assessment completed as part of the technical training at Yoho Technologies.

The project demonstrates practical machine learning concepts, including data preprocessing, feature engineering, supervised learning, unsupervised learning, model evaluation, and hyperparameter tuning.

## Objectives

- Understand machine learning concepts and workflows.
- Perform training, validation, and testing splits.
- Handle missing values and encode categorical features.
- Build reusable preprocessing and machine learning pipelines.
- Train and compare classification and regression models.
- Apply clustering techniques.
- Evaluate models using appropriate performance metrics.
- Perform hyperparameter tuning.

## Dataset

**Dataset:** Loan Default Dataset

- Records: 1,000
- Target for classification: `is_default`
- Target for regression: `loan_amount_usd`
- Dataset type: Synthetic sample data

Source: https://fundata.dev/samples/loan-default-1000.csv

The dataset is used for educational experimentation and does not represent real customer loan records.

## Project Structure

```text
week2-weekly-assessment/
│
├── data/
│   └── raw/
│       └── loan-default.csv
│
├── models/
│   └── loan_default_pipeline.pkl
│
├── notebooks/
│   ├── Task1_Concepts_Splits_Leakage.ipynb
│   ├── Task2_Preprocessing_Features_Pipeline.ipynb
│   ├── Task3_Supervised_Unsupervised_Models.ipynb
│   └── Task4_Evaluation_and_Tuning.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Tasks Completed

### Task 1 – Machine Learning Concepts, Splits and Leakage
- Performed stratified 60/20/20 train-validation-test splitting.
- Compared Decision Tree models with different maximum depths.
- Applied 5-fold cross-validation using Logistic Regression.
- Demonstrated data leakage.
- Reviewed supervised and unsupervised learning examples.
- Documented the machine learning workflow.

### Task 2 – Data Preprocessing and Feature Engineering
- Demonstrated SimpleImputer and KNNImputer.
- Applied OneHotEncoder and OrdinalEncoder.
- Created additional features.
- Built a preprocessing pipeline using ColumnTransformer.
- Saved and reloaded a fitted pipeline using Joblib.
- Generated predictions for new raw records.

### Task 3 – Supervised and Unsupervised Models
- Trained Logistic Regression, Decision Tree, Random Forest and XGBoost classifiers.
- Compared validation accuracy.
- Examined feature importance.
- Compared Linear Regression, Ridge and Lasso.
- Applied K-Means clustering and evaluated cluster quality using silhouette scores.

### Task 4 – Model Evaluation and Hyperparameter Tuning
- Evaluated classification models using accuracy, precision, recall and F1-score.
- Generated confusion matrices and ROC curves.
- Explored classification thresholds.
- Applied GridSearchCV and RandomizedSearchCV.
- Compared regression models against a mean baseline.
- Evaluated the selected classification model on the held-out test set.

## Classification Results

The selected Logistic Regression model achieved the following test-set results at the default 0.5 classification threshold:

| Metric | Score |
|---|---:|
| Accuracy | 52.50% |
| Precision | 9.28% |
| Recall | 56.25% |
| F1-score | 15.93% |

The dataset is imbalanced, so accuracy alone is not sufficient to assess model performance. Precision, recall and F1-score are also important.

## Regression Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 11821.09 | 14433.60 | 0.62 |
| Ridge | 11810.77 | 14395.51 | 0.62 |
| Lasso | 11820.49 | 14432.39 | 0.62 |
| Mean Baseline | 20293.02 | 23507.50 | Approximately 0.00 |

Ridge achieved the lowest MAE and RMSE among the tested regression models.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib
- Jupyter Notebook
- Git and GitHub

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/kosuribhargavakumarkr/week2-machine-learning-assessment.git
```

2. Navigate to the project directory:

```bash
cd week2-machine-learning-assessment
```

3. Create a virtual environment:

```bash
python -m venv .venv
```

4. Activate it in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Start Jupyter Notebook:

```bash
jupyter notebook
```

7. Open and run the notebooks in order, from Task 1 to Task 4.

## Important Notes

- The test set was kept separate from model selection and tuning.
- The dataset is synthetic and intended for educational purposes.
- Results are experimental and should not be interpreted as production-ready financial predictions.
- The saved preprocessing pipeline is included in the `models/` directory.

## Author

Machine Learning Assessment – Week 2  
Yoho Technologies Training
