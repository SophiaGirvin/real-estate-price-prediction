# real-estate-price-prediction
Machine learning project predicting real estate prices using statistical analysis, feature engineering, and optimized regression models.
# Real Estate Price Prediction

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-green)

## Project Overview

An end-to-end machine learning project focused on predicting real estate prices per unit area in Sindian District, New Taipei City, Taiwan.

This project combines statistical analysis, exploratory data analysis, feature engineering, machine learning, hyperparameter optimization, and model evaluation to identify the factors associated with property values.

## Key Results

| Metric | Result |
|---|---:|
| Models compared | 10 |
| Models optimized | 4 |
| Training observations | 289 |
| Independent test observations | 83 |
| Final model | Tuned Random Forest |
| Test R² | 0.7700 |
| Test RMSE | 6.1028 |
| Test MAPE | 11.97% |
| RMSE reduction vs. linear regression | 11.59% |

## Technologies

- Python
- Pandas and NumPy
- SciPy
- Scikit-learn
- XGBoost
- LightGBM
- Matplotlib and Seaborn
- Jupyter Notebook
- Joblib

## Methodology

1. **Exploratory Data Analysis:** Examined distributions, correlations, geographic patterns, and potential outliers.
2. **Feature Engineering:** Created four additional features to capture nonlinear relationships and geographic accessibility.
3. **Baseline Modeling:** Established dummy and linear regression benchmarks.
4. **Model Comparison:** Evaluated ten regression models using five-fold cross-validation.
5. **Hyperparameter Optimization:** Tuned Random Forest, Gradient Boosting, XGBoost, and Support Vector Regression using RandomizedSearchCV.
6. **Ensemble Learning:** Combined four optimized models using VotingRegressor.
7. **Final Evaluation:** Tested the selected Random Forest on previously unseen data.

## Model Comparison

![Model Comparison](model_comparison.png)

## Hyperparameter Optimization

![Tuned Model Comparison](tuned_model_comparison.png)

All four models improved following hyperparameter optimization. The tuned Random Forest achieved the lowest cross-validation RMSE of 6.6910.

## Final Model Performance

| Metric | Linear Regression | Tuned Random Forest |
|---|---:|---:|
| RMSE | 6.9032 | 6.1028 |
| MAE | 5.3773 | 4.4820 |
| R² | 0.7057 | 0.7700 |
| MAPE | 15.83% | 11.97% |

The final model reduced test RMSE by 11.59% compared with linear regression and explained 77% of the variation in test property prices.

### Predicted vs. Actual Prices

![Predicted vs Actual](final_pred_vs_actual.png)

### Residual Analysis

![Residual Distribution](residual_histogram.png)

### Feature Importance

![Feature Importance](feature_importance.png)

The most influential predictive features were:

1. Distance to the nearest MRT station
2. Distance to the city center
3. House age

## Limitations

The dataset is relatively small and geographically limited. Additional information, including property condition, renovations, and economic factors, could potentially improve predictive performance.

## Getting Started

Install the project dependencies:

```bash
pip install -r requirements.txt
```

The notebooks are numbered in the order of the analytical workflow. To reproduce the results locally, name the project directory `real-estate-project` and place the authorized training and test datasets in `data/raw/`.

Run the notebooks sequentially, starting with exploratory data analysis and ending with final model evaluation.

## Project Background

Developed as part of a Fall 2026 Data Science Project, using the real estate dataset and project guidance provided by the program organizers.

[Original Project Repository](https://github.com/MintMena/Data-Science-Project-FS2026)

## Author

**Sophia Girvin**  
Statistics Major | Michigan State University

Interests: Data Science, Statistical Modeling, Machine Learning, and Technology
