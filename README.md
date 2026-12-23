# Loan Default Prediction Using Machine Learning

## Project Overview
This project uses supervised machine learning algorithms to predict customer credit risk based on historical financial and personal information.

The objective is to classify customers into:
- Good Credit Risk (0)
- Bad Credit Risk (1)

## Dataset
- **Dataset:** German Credit Risk Dataset
- **Source:** OpenML (Dataset ID: 31)
- **Records:** 1,000
- **Input Features:** 20
- **Target:** Credit Risk

## Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Methodology
1. Dataset collection and loading
2. Data preprocessing
3. Handling missing values
4. Categorical encoding and feature scaling
5. Train-test splitting (80:20)
6. Model training
7. Model evaluation
8. New customer credit-risk prediction

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 78% | 66.67% | 53.33% | 59.26% | 0.804 |
| Decision Tree | 62% | 37.10% | 38.33% | 37.70% | 0.552 |
| Random Forest | 75.5% | 64.86% | 40% | 49.48% | 0.762 |

Logistic Regression achieved the best overall performance among the three evaluated models.

## Prediction Example
The selected Logistic Regression model predicted:
- Good Credit Risk: 96.23%
- Bad Credit Risk: 3.77%

## Project Outcome
Developed an end-to-end supervised machine learning workflow for credit-risk classification, including preprocessing, model comparison, evaluation and prediction.

## Disclaimer
This is an educational machine learning project using historical credit-risk labels. It is not intended for actual financial lending or credit approval decisions.
