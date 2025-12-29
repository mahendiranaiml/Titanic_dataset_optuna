# 🚢 Titanic Survival Prediction

This project is a machine learning workflow designed to predict the survival of passengers on the Titanic. It utilizes the famous Titanic dataset to perform data analysis, preprocessing, and model building using various classification algorithms.

## 📝 Overview

The goal of this project is to build a predictive model that answers the question: "What sorts of people were more likely to survive?" using passenger data (i.e., name, age, gender, socio-economic class, etc.).

The notebook covers the complete machine learning pipeline:

1. Exploratory Data Analysis (EDA): Understanding the data distribution and relationships.
2. Data Preprocessing: Cleaning data, handling missing values, and encoding categorical variables.
3. Feature Engineering: Creating new features to improve model performance.
4. Model Selection: Training multiple classifiers to find the best baseline.
5. Hyperparameter Tuning: Optimizing model parameters (using Optuna) for better accuracy.

## 🛠️ Libraries Used

The following Python libraries are used in this project:

* **Data Manipulation**: `numpy`, `pandas`
* **Visualization**: `matplotlib`, `seaborn`
* **Statistical Analysis**: `scipy`
* **Machine Learning**: `scikit-learn` (sklearn), 
* **Optimization**: `optuna`

## 📊 Workflow Detailed

### 1. Data Loading & Inspection

The dataset consists of training (`train.csv`) and testing (`test.csv`) sets.
Initial inspection includes checking data dimensions, column data types, and summary statistics.

### 2. Exploratory Data Analysis (EDA)

Univariate Analysis: Analyzing distributions of individual features like `Survived`, `Pclass`, `Sex`, `Age`, and `Fare` using count plots and histograms.
Missing Values: Identifying null values in columns such as `Age`, `Cabin`, and `Embarked`.

### 3. Data Preprocessing

* Handling duplicates (checked and found none).
* Separating numerical and categorical columns for distinct processing strategies.
* Imputation strategies for handling missing data.

### 4. Model Building

Various classification algorithms are implemented and compared, including:

* Logistic Regression
* Random Forest Classifier
* Support Vector Classifier (SVC)
* K-Nearest Neighbors (KNN)
* Gradient Boosting Classifier

### 5. Optimization

Optuna is utilized for hyperparameter optimization to maximize the accuracy of the selected models.
Cross-validation (`cross_val_score`) is used to ensure the model's robustness.
Got 85% accuraccy on test data in crossvalidation = 10.

