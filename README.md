# EDA and Regression on Diabetes Dataset

Exploratory data analysis and a simple regression model built on the Diabetes dataset (CSV format) using Python.

## Objective
Explore the dataset to understand its structure and relationships, then build a Linear Regression model to predict disease progression.

## Tools and Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Dataset
- Diabetes dataset from Scikit-learn, saved and loaded as a CSV file
- 442 rows, 10 numeric features (age, sex, bmi, bp, s1 to s6) and 1 target column (disease progression)
- No missing values or duplicate rows

## What the Notebook Covers
1. Loading data from a CSV file
2. Checking shape, data types, missing values, and duplicates
3. Summary statistics
4. Visual EDA: distributions, correlation heatmap, and boxplots for outliers
5. Train/test split (80/20)
6. Linear Regression model training
7. Evaluation using R2 score, MAE, and RMSE
8. Actual vs predicted plot and feature coefficients

## Key Findings
- `bmi` and `s5` show the strongest positive correlation with the target.
- `s3` shows a negative correlation with the target.
- The baseline Linear Regression model achieved an R2 score of about 0.45 (MAE ~42.8, RMSE ~53.9) on the test set.

## How to Run
1. Clone this repository or download the notebook.
2. Open `EDA_Regression_Diabetes.ipynb` in Jupyter Notebook or Google Colab.
3. Run all cells in order.

Install the required libraries if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Possible Improvements
- Try other models such as Random Forest or Ridge Regression
- Perform feature scaling and cross-validation
- Tune hyperparameters

## Author
Mitayi Ghar Shaheen
