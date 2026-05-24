# House Price Prediction using Machine Learning

Predictive machine learning project for estimating residential property prices using the Ames Housing dataset. This project demonstrates a complete regression workflow including data preprocessing, exploratory data analysis, feature engineering, model building, evaluation, and prediction generation using Python and Scikit-learn.

---

## Project Overview

This repository focuses on building an end-to-end machine learning pipeline for predicting house sale prices based on multiple residential property features. The project was developed to gain hands-on experience with regression algorithms, preprocessing pipelines, and practical ML workflows using real-world housing data.

The complete workflow covers:
- data preprocessing
- missing value treatment
- exploratory data analysis
- feature transformation
- regression modeling
- hyperparameter optimization
- prediction generation

---

## Problem Statement

House prices are influenced by several factors such as:
- property size
- neighborhood
- overall quality
- garage capacity
- basement area
- construction year
- number of rooms

The goal of this project is to train a machine learning regression model capable of accurately predicting the `SalePrice` of residential houses using historical housing records.

---

## Dataset

- Dataset: Ames Housing Dataset
- Source: Kaggle
- Competition: House Prices — Advanced Regression Techniques

Competition Link:  
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

### Files Used

- `train.csv` — training data with target variable (`SalePrice`)
- `test.csv` — unseen dataset for predictions
- `submission.csv` — exported prediction results

The dataset includes various housing-related features such as:
- lot area
- neighborhood
- number of bedrooms
- garage details
- basement information
- property condition
- construction quality
- year built
- and other structured residential attributes.

---

## Tech Stack

### Languages & Libraries
- Python
- Pandas
- NumPy

### Machine Learning
- Scikit-learn
- ElasticNet Regression
- GridSearchCV
- Pipeline API

### Visualization
- Matplotlib
- Seaborn

---

## Project Workflow

### 1. Data Collection & Inspection
- Loaded training and testing datasets
- Analyzed feature types and target distribution

### 2. Data Preprocessing
- Handled missing values
- Processed categorical and numerical features
- Built reusable preprocessing pipelines

### 3. Exploratory Data Analysis
- Studied feature correlations
- Visualized distributions and trends
- Identified important variables affecting sale price

### 4. Feature Engineering
- Encoded categorical variables
- Applied transformations for better model performance
- Reduced data leakage using pipeline architecture

### 5. Model Training
- Trained ElasticNet Regression model
- Performed hyperparameter tuning using `GridSearchCV`
- Evaluated performance using cross-validation

### 6. Prediction & Submission
- Generated predictions for unseen test data
- Exported submission file in Kaggle format

---

## Model Used

### ElasticNet Regression

The final regression model is based on `ElasticNet`, which combines:
- L1 Regularization (Lasso)
- L2 Regularization (Ridge)

Benefits of ElasticNet:
- minimizes overfitting
- improves generalization
- handles multicollinearity efficiently

The project uses Scikit-learn pipelines for:
- preprocessing
- feature transformation
- missing value handling
- model training
- evaluation

Hyperparameters were optimized using `GridSearchCV`.

---

## Results

- Successfully developed a complete house price prediction pipeline
- Built reusable preprocessing and modeling workflows
- Generated predictions for unseen residential properties
- Improved understanding of practical regression modeling and feature engineering

---

## Repository Structure

```text
house-price-prediction/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── submission.csv
│
├── notebooks/
│   └── house_price_prediction.ipynb
│
├── outputs/
│   ├── feature_analysis.png
│   ├── price_distribution.png
│   └── submission.csv
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Visualizations

### House Price Distribution

```text
outputs/price_distribution.png
```

### Feature Correlation Analysis

```text
outputs/feature_analysis.png
```

---

## Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Regression Modeling
- Machine Learning Pipelines
- Hyperparameter Tuning
- Cross Validation
- Predictive Modeling
- Data Visualization
- Kaggle Workflow

---

## Future Improvements

Future enhancements planned for this project:
- Compare multiple regression algorithms
- Implement Random Forest and XGBoost
- Add advanced feature selection methods
- Improve model explainability using SHAP
- Deploy the project using Streamlit
- Experiment with ensemble learning techniques

---

## Installation

Clone the repository:

```bash
git clone https://github.com/AryanGupta3479/house-price-prediction.git
```

Move to the project directory:

```bash
cd house-price-prediction
```

Install required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## Author

Aryan Gupta

B.Tech Computer Science student passionate about Machine Learning and building real-world AI-driven solutions using Python and modern data science tools.