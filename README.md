# Delivery Delay Prediction and Risk-Based Prioritisation

A machine learning project exploring how order-level characteristics can be used to predict delivery delays and support operational decision-making in logistics.

## Project Motivation

Delivery delays can negatively affect customer satisfaction, operational efficiency and resource allocation. Identifying high-risk deliveries in advance could help logistics companies prioritise monitoring and allocate resources more effectively.

This project investigates the predictive value of historical order information and explores how machine learning can support risk-based decision-making.

## Dataset

The project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Following data cleaning, integration and feature engineering, the final dataset contains:

- 96,470 completed orders
- 12 predictor variables
- 6.77% delayed deliveries

## Methodology

- Data cleaning and integration of multiple relational datasets
- Exploratory data analysis
- Feature engineering
- Chronological train-test splitting
- Missing-value imputation, standardisation and one-hot encoding
- Classification with imbalanced data
- Model evaluation and interpretation
- Risk-based prioritisation and cumulative gains analysis

## Machine Learning Models

Three classification models were implemented and compared:

- Dummy Classifier
- Logistic Regression
- Random Forest

Scikit-learn pipelines were used to ensure reproducible preprocessing and prevent preprocessing-related data leakage.

## Results

| Model | ROC-AUC | Average Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Dummy Classifier | 0.5000 | 0.0349 | 0.0000 | 0.0000 |
| Logistic Regression | 0.7160 | 0.0759 | 0.2136 | 0.1129 |
| Random Forest | 0.5335 | 0.0408 | 0.0148 | 0.0253 |

Logistic Regression achieved the strongest overall predictive performance, with an Average Precision approximately 2.17 times the baseline.

## Business Insights

Interstate deliveries exhibited a delay rate approximately 2.18 times higher than within-state deliveries in the historical analysis.

Geographical and temporal characteristics showed relevant associations with delivery risk.

The risk-based prioritisation analysis demonstrated that:

- Monitoring the highest-risk 5% of orders identified 13.35% of delayed deliveries.
- Monitoring the highest-risk 30% of orders identified 58.01% of delayed deliveries.
- Model-based monitoring identified approximately 1.93 times as many delayed deliveries as expected under random selection at 30% monitoring capacity.

These findings demonstrate the potential of machine learning as a decision-support tool for logistics operations, despite limited individual classification precision.

## Technologies

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook, Git and GitHub.

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies using `pip install -r requirements.txt`.
4. Download the Olist dataset and extract the CSV files into a local `data/` directory.
5. Open and run `analysis.ipynb`.

## Limitations

The project is limited by class imbalance, temporal distribution shift and the absence of detailed operational logistics data. Further validation would be required before applying the model in a real-world logistics environment.