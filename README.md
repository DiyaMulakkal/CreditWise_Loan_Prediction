# CreditWise – Intelligent Loan Approval Prediction

<p align="center">
  <b>An end-to-end Machine Learning project for intelligent loan approval prediction.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/ML-Classification-orange" />
  <img src="https://img.shields.io/badge/Scikit--learn-Models-f7931e?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Status-Mini%20Project-success" />
</p>

---

## Overview

**CreditWise** is a supervised Machine Learning project that predicts whether a loan application should be approved or rejected based on an applicant's financial, personal and employment information.

The project explores three classification algorithms and compares their predictive performance through multiple evaluation metrics.

## Machine Learning Models

| Algorithm | Description |
|---|---|
| Logistic Regression | Linear classification baseline |
| K-Nearest Neighbors (KNN) | Distance-based classification |
| Gaussian Naive Bayes | Probabilistic classification |

## Dataset

The dataset consists of 950 labelled loan application records and 19 potential input features.

**Feature categories:**

- **Financial:** Applicant income, co-applicant income, savings, collateral value and loan amount.
- **Credit:** Credit score, existing loans and DTI ratio.
- **Personal:** Age, gender, marital status, dependents and education level.
- **Employment:** Employment status and employer category.
- **Loan:** Loan purpose, loan term and property area.

**Target variable:** `Loan_Approved`

- `Yes` – Loan Approved
- `No` – Loan Rejected

## Project Workflow

1. **Exploratory Data Analysis:** Analysing distributions, class balance and feature relationships.
2. **Data Preprocessing:** Handling missing values, categorical encoding and feature scaling.
3. **Feature Engineering:** Exploring polynomial transformations of selected features.
4. **Model Development:** Training Logistic Regression, KNN and Gaussian Naive Bayes.
5. **Model Evaluation:** Comparing classification performance using multiple metrics.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

These metrics help analyse classification performance and understand the different types of prediction errors.

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Programming language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualisation |
| Scikit-learn | ML algorithms and preprocessing |
| Jupyter Notebook | Development environment |

## Project Structure

```text
CreditWise-Loan-Prediction/
│
├── CreditWise.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Future Improvements

- Hyperparameter tuning and cross-validation.
- Experimenting with ensemble classification models.
- Model interpretability and feature importance analysis.
- Fairness and bias evaluation.
- Building an interface for new loan application predictions.

## Disclaimer

This project is developed for educational purposes. Its predictions are experimental and are not intended to replace professional financial assessment or actual loan approval decisions.

---

<p align="center">
  <i>Built as a Machine Learning mini-project.</i>
</p>
