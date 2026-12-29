# NBA Player Performance Prediction — Linear Regression

## Project Overview

This project explores **Linear Regression** using NBA player statistics to predict player performance based on minutes played.

The main objective is to understand how playing time relates to player performance and evaluate whether adding another feature can improve the model's predictive performance.

## Dataset

The project uses an NBA player dataset containing the following features:

| Feature | Description |
|---|---|
| `season` | NBA season |
| `poss` | Possessions |
| `mp` | Minutes played |
| `do_ratio` | Do ratio |
| `pacing` | Pacing |
| `win_rating` | Player performance rating (target variable) |

## Methodology

The project follows these steps:

1. **Data Loading:** Importing the NBA dataset using Pandas.
2. **Exploratory Data Analysis:** Examining the relationship between minutes played and player performance through scatter plots.
3. **Cross-Validation:** Evaluating the Linear Regression model using 5-fold cross-validation.
4. **Model Evaluation:** Comparing minimum, maximum, and mean validation scores.
5. **K-Fold Analysis:** Investigating how different numbers of folds affect model performance and execution time.
6. **Model Training:** Fitting a Linear Regression model using minutes played (`mp`) as the initial feature.
7. **Prediction:** Predicting the performance rating of a player who played 1,000 minutes.
8. **Feature Selection:** Exploring additional variables and selecting `do_ratio` as a second feature.
9. **Model Improvement:** Comparing the performance of the single-feature and two-feature models.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Key Concepts

- Simple Linear Regression
- Multiple Linear Regression
- Exploratory Data Analysis (EDA)
- K-Fold Cross-Validation
- Model Evaluation
- Feature Selection
- Predictive Modeling

## Project Structure

```text
S16D1-S-data-linear-regression/
│
├── Linear_Regression.ipynb
├── README.md
├── Makefile
└── tests/
```

## Conclusion

This project demonstrates an end-to-end introductory regression workflow, from exploratory data analysis and cross-validation to prediction and feature selection.

It highlights how additional relevant features can contribute to improving a regression model's predictive performance.

---

**Author:** Melis Babaç
