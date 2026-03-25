# Election Prediction in Spain using Machine Learning

## Description

This project builds a complete machine learning pipeline to analyze and predict election outcomes in Spain using socio-economic and demographic data.

The project includes data preprocessing, feature selection, regression modeling, and classification techniques.

## Objectives

* Clean and preprocess real-world data
* Analyze relationships between variables and election results
* Predict:

  * Abstention rate (regression)
  * Political tendency (binary classification)
* Compare different model selection techniques
* Evaluate model performance and stability

## Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

## Project Pipeline

### 1. Data Preprocessing

* Data cleaning
* Handling missing values
* Outlier detection and treatment
* Feature engineering
* Variable transformation

### 2. Feature Selection & Analysis

* Cramer's V analysis
* Correlation analysis
* Variable importance evaluation

### 3. Regression Modeling (Abstention)

* Linear regression models
* Feature selection methods:

  * Forward
  * Backward
  * Stepwise
* Model comparison using AIC and BIC
* Cross-validation
* Evaluation using R²

### 4. Classification Modeling (Political Tendency)

* Logistic regression (GLM)
* Feature selection techniques
* Model evaluation using AUC
* ROC curve analysis
* Threshold optimization

### 5. Model Selection

* Comparison based on:

  * Performance
  * Complexity
  * Stability
* Selection of the best model

## Results

* Identification of key factors influencing election behavior
* Stable models with good predictive performance
* Balanced trade-off between accuracy and model complexity

