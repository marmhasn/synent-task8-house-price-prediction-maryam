# House Price Prediction using Machine Learning

## Problem Statement

The objective of this project is to build a machine learning model that predicts house sale prices based on various property features. The project involves data preprocessing, feature selection, model training, and performance evaluation using regression techniques.

## Dataset Details

* Dataset: House Prices Dataset
* Source: Kaggle
* Total Records: 1,460 houses
* Target Variable: SalePrice
* Features: Property characteristics such as living area, number of rooms, garage capacity, basement area, overall quality, and other housing attributes.

## Approach

1. Loaded and explored the dataset using Pandas.
2. Performed data preprocessing by handling missing values and removing columns with excessive missing data.
3. Encoded categorical features using one-hot encoding.
4. Selected the most relevant features using SelectKBest and F-test regression.
5. Split the dataset into training and testing sets using an 80:20 ratio.
6. Trained and evaluated two machine learning models:

   * Linear Regression
   * Random Forest Regressor
7. Evaluated model performance using RMSE (Root Mean Squared Error) and R² Score.

## Results

### Linear Regression

* RMSE: 35,293.46
* R² Score: 0.8376

### Random Forest Regressor

* RMSE: 29,344.17
* R² Score: 0.8877

### Conclusion

The Random Forest Regressor outperformed Linear Regression, achieving a lower RMSE and higher R² score. The model demonstrated strong predictive performance and successfully estimated house prices based on property features.

