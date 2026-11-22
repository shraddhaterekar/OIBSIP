# Sales Prediction Using Python

## Project Overview

This project focuses on predicting product sales based on advertising expenditure across three channels: **TV, Radio, and Newspaper** using Machine Learning techniques in Python.

The Advertising dataset is analysed to understand how advertising spending relates to product sales and to build models for sales prediction.

## Objective

- Explore and understand the Advertising dataset.
- Perform data analysis and visualization.
- Train regression models to predict sales.
- Compare model performance and identify the best model.

## Files
- Sales_Prediction.ipynb – Google Colab notebook containing the complete project.
- advertising.csv – Dataset used for analysis.

## Dataset Description

The dataset contains **200 records** with four columns:

- TV
- Radio
- Newspaper
- Sales (target variable)

**Dataset Source:** Advertising dataset.

## Technologies and Libraries Used

- **Python** – Programming language
- **Google Colab** – Development environment
- **Pandas and NumPy** – Data handling and numerical operations
- **Matplotlib and Seaborn** – Data visualization
- **Scikit-learn** – Machine learning and evaluation

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the dataset using Pandas.
- Checked data types, missing values, duplicates, and statistical summary.

### 2. Data Visualization
- **Pair Plot:** To observe relationships between variables.
- **Scatter Plots:** To understand advertising expenditure and sales.
- **Correlation Heatmap:** To identify relationships between features.

### 3. Model Training
Two regression models were trained:
- Linear Regression
- Random Forest Regression

The dataset was divided into training and testing sets using an 80:20 split.

### 4. Model Evaluation
Models were compared using:
- MAE
- RMSE
- R² Score

Residual analysis and feature importance were also performed.

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.2748 | 1.7852 | 0.9059 |
| Random Forest Regression | 0.9180 | 1.1989 | 0.9535 |

## Best Performing Model

**Random Forest Regression** achieved the highest R² score of **0.9535**, along with lower MAE and RMSE values.

## Conclusion

The project provided practical experience in data analysis, visualization, and regression modelling. Random Forest Regression performed better than Linear Regression, and TV advertising was identified as the most influential feature in predicting sales.

---

**Project:** Sales Prediction Using Python  
**Internship Track:** Data Science  
**Internship Organization:** Oasis Infobyte


