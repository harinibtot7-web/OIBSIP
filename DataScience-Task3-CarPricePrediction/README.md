# Car Price Prediction using Machine Learning

## Project Overview
This project focuses on predicting the selling prices of used cars using Machine Learning regression algorithms.

## Objective
To analyze used car data and build models that estimate car selling prices based on features such as manufacturing year, kilometres driven, fuel type, mileage, engine capacity and transmission.

## Dataset
**Vehicle Dataset from CarDekho**

Dataset file: `Car details v3.csv`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature selection and encoding
5. Training and testing data split
6. Model training using Linear Regression and Random Forest Regression
7. Model evaluation using MAE, RMSE and R² Score
8. Actual vs Predicted price visualization
9. Feature importance analysis

## Machine Learning Models
- Linear Regression
- Random Forest Regression

## Model Evaluation Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 168794.82 | 273142.47 | 0.660 |
| Random Forest | 77173.57 | 133054.54 | 0.919 |

### Best Performing Model
Random Forest Regression performed better than Linear Regression, achieving a higher R² score and lower prediction errors on the test dataset.

## Conclusion
This project demonstrates how Machine Learning regression techniques can be used to estimate used car prices based on vehicle characteristics. It provided practical experience in data preprocessing, exploratory data analysis, model training and evaluation.
