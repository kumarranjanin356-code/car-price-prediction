# Ford Car Price Prediction

A linear regression model that predicts the resale price of used Ford cars based on features like model, year, mileage, fuel type, transmission, engine size, tax, and mpg. The dataset is sourced from Kaggle and contains listings of used Ford cars.

## Overview

- **Goal:** Predict used car price (`price`) from vehicle attributes.
- **Approach:** Exploratory data analysis followed by a linear regression model.
- **Result:** R² of 0.84 (adjusted R² of 0.84) on held-out test data.

## Workflow

1. **Exploratory Data Analysis**
   - Distribution plots for price, mileage, tax, mpg, and engine size
   - Correlation heatmap across numeric features
   - Boxplot of price by year
   - Scatterplot of mileage vs. price
   - Countplot of transmission types

2. **Preprocessing**
   - Categorical features (`model`, `transmission`, `fuelType`) one-hot encoded with `pd.get_dummies`
   - Numeric features (`year`, `mileage`, `tax`, `mpg`, `engineSize`) standardized with `StandardScaler`

3. **Modeling**
   - 67/33 train-test split
   - `LinearRegression` from scikit-learn

4. **Evaluation**
   - R² score and adjusted R² score on the test set

## Results

| Metric | Score |
|---|---|
| R² | 0.84 |
| Adjusted R² | 0.84 |

## Tech Stack

- Python
- pandas, NumPy
- seaborn, matplotlib
- scikit-learn

## How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn
   ```
3. Open `car-sales-prediction-linear-regression.ipynb` in Jupyter Notebook or JupyterLab and run all cells

## Dataset

Ford car price dataset from Kaggle: [Ford Car Price Prediction](https://www.kaggle.com/datasets/adhurimquku/ford-car-price-prediction)
