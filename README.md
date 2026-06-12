# House Price Prediction using Linear Regression

## Overview

This project implements a Linear Regression model to predict house prices based on various housing features. The project demonstrates the complete machine learning workflow including data exploration, visualization, model training, prediction, and performance evaluation.

The objective is to understand how different housing attributes influence property prices and build a predictive model using Linear Regression.

---

## Dataset

The dataset contains housing-related information and target house prices.

### Features Included

* Average Area Income
* Average Area House Age
* Average Area Number of Rooms
* Average Area Number of Bedrooms
* Area Population

### Target Variable

* House Price

---

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Code Implementation

### Data Loading

The housing dataset was loaded into a Pandas DataFrame for analysis.

### Exploratory Data Analysis (EDA)

Initial data exploration was performed using:

* head()
* info()
* describe()

to understand dataset structure and statistics.

### Data Visualization

Several visualizations were created to identify relationships between variables:

* Pair Plots
* Distribution Plots
* Correlation Analysis
* Scatter Plots

### Feature Selection

Independent variables were selected as input features, while house price was used as the target variable.

### Train-Test Split

The dataset was divided into training and testing sets to evaluate model performance.

### Model Training

A Linear Regression model was trained using Scikit-Learn.

### Prediction

The trained model was used to predict house prices on unseen test data.

### Model Evaluation

Performance was evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)

---

## Analysis Performed

### Housing Data Exploration

Examined housing characteristics and price distributions.

### Feature Relationship Analysis

Investigated relationships between housing features and property prices.

### Predictive Modeling

Built a Linear Regression model for house price prediction.

### Error Analysis

Compared predicted prices with actual prices to measure model accuracy.

---

## Visualizations Generated

The project includes:

* Pair Plots
* Distribution Plots
* Scatter Plots
* Regression Analysis Graphs
* Prediction Comparison Charts

---

## Key Insights

* Housing features showed strong relationships with property prices.
* Linear Regression successfully captured price trends.
* Model predictions were reasonably close to actual values.
* Data visualization helped identify important predictors of house prices.

---

## Skills Demonstrated

* Machine Learning
* Linear Regression
* Exploratory Data Analysis (EDA)
* Data Visualization
* Predictive Modeling
* Model Evaluation
* Scikit-Learn
* Python Programming

## Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

