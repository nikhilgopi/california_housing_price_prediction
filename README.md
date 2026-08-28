# California Housing Price Prediction | End-to-End Regression Project

A complete machine learning regression project that predicts **California median house prices** using the California Housing dataset from Scikit-learn. This project demonstrates an industry-standard data science workflow, including data preprocessing, exploratory data analysis, feature engineering, model development, hyperparameter tuning, and model evaluation.

## Project Overview

The objective of this project is to build and compare multiple regression algorithms to identify the most accurate model for predicting housing prices. The project emphasizes clean code, reproducibility, and model comparison using appropriate regression metrics.

**Business Goal:** Predict median house values to support data-driven real estate pricing decisions.

## Dataset

**Source:** Scikit-learn `fetch_california_housing()`

The dataset contains **20,640 observations** and **8 numerical features** describing housing characteristics across California districts.

| Feature    | Description             |
| ---------- | ----------------------- |
| MedInc     | Median income           |
| HouseAge   | Median house age        |
| AveRooms   | Average number of rooms |
| AveBedrms  | Average bedrooms        |
| Population | District population     |
| AveOccup   | Average occupancy       |
| Latitude   | Geographic latitude     |
| Longitude  | Geographic longitude    |

**Target Variable:** Median House Value

## Project Workflow

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Outlier detection using IQR
* Correlation analysis
* Feature standardization
* Train-test split
* Model training with GridSearchCV
* Performance evaluation (MAE, MSE, R²)
* Best model selection

## Machine Learning Models

The following regression algorithms were implemented and tuned using **GridSearchCV**:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* Support Vector Regressor (SVR)

## Model Performance

| Model                 |       MAE |       MSE |  R² Score |
| --------------------- | --------: | --------: | --------: |
| **Gradient Boosting** | **0.314** | **0.224** | **0.829** |
| Random Forest         |     0.328 |     0.254 |     0.806 |
| SVR                   |     0.397 |     0.357 |     0.727 |
| Decision Tree         |     0.458 |     0.497 |     0.620 |
| Linear Regression     |     0.533 |     0.555 |     0.576 |

**Best Model:** Gradient Boosting Regressor

## Key Insights

* Gradient Boosting achieved the highest predictive accuracy and strongest generalization performance.
* Ensemble tree models significantly outperformed Linear Regression on this dataset.
* Strong non-linear relationships exist between housing features and property values.
* Feature scaling improved the performance of Linear Regression and SVR, while tree-based models were trained on the original feature set.

## Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**

## Repository Structure

```text
California-Housing-Regression/
│
├── California_Housing_Regression.ipynb
├── model_training.py
├── README.md
└── requirements.txt
```

## Skills Demonstrated

* Data Cleaning & Preprocessing
* Exploratory Data Analysis
* Feature Engineering
* Outlier Detection
* Correlation Analysis
* StandardScaler
* Train/Test Split
* GridSearchCV
* Regression Modeling
* Model Evaluation
* Python & Scikit-learn

## Conclusion

Among the five regression models evaluated, **Gradient Boosting Regressor** delivered the best overall performance with an **R2 score of 0.829**, making it the most suitable model for predicting California housing prices. This project follows an end-to-end machine learning workflow aligned with industry best practices and demonstrates practical skills applicable to real-world predictive analytics.

**Author:** *Nikhil Gopi*
