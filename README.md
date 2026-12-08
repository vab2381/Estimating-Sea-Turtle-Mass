# Estimating Sea Turtle Mass from Measurements

[Русская версия](README_RU.md) · [Russian notebook](sea_turtle_mass_estimation_RU.ipynb) · [English notebook](sea_turtle_mass_estimation_EN.ipynb)

## Business objective

The project estimates sea turtle mass from physical measurements. Validation and test have two targets: **MAE of 5 kg or less** and **R² of at least 0.97**. Measurement scales are checked before training because inconsistencies can affect regression coefficients and the reliability of estimates.

## Machine learning task

The regression target is the mass of a green sea turtle. MAE in kilograms is the primary metric, and R² measures the share of variance explained.

## Data and evaluation design

Each observation is an individual turtle with physical measurements and a recorded mass. Preparation checks missing values, duplicates, naming variants, and measurement ranges. A subset shows a systematic factor-of-ten scale discrepancy. The notebook examines the issue and applies a corresponding correction in the analysis. Candidates are compared on validation, and the selected model is assessed on held-out test data.

## Experiments

1. **Measurement checks.** Inspect feature consistency and investigate the scale discrepancy. Check associations and multicollinearity among related measurements.
2. **Regression baselines.** Compare linear regression, Ridge, Lasso, and SGDRegressor with predicting the mean mass. The linear estimators reduce validation MAE to roughly 3.6–3.7 kg.
3. **Scaling and regularization.** Compare numeric preprocessing and regularization configurations by MAE. Examine feature contributions and evaluate the selected pipeline on test.

## Results

The validation-selected **SGDRegressor** uses standardized features, L1 regularization, and epsilon-insensitive loss. It met both targets on the held-out test.

| Metric | Reference or split | Result |
| --- | --- | ---: |
| Model MAE | Validation | **3.62 kg** |
| Model MAE | Held-out test, target ≤ 5 kg | **3.76 kg** |
| Model R² | Held-out test, target ≥ 0.97 | **0.9798** |
| Mean prediction baseline MAE | Validation | About 28 kg |

The notebooks include the saved results from the original run. Individual animal registration records are omitted.

![Feature coefficients in the selected regression model](results.png)

## Interpretation

The error describes the turtle measurements and size range present in the study. New field measurements should be checked for consistent units, plausible feature ranges, and performance on less-represented groups. The study demonstrates the benefit of measurement checks and provides a reference against a simple baseline. Source observations are excluded.

**Tools.** pandas, scikit-learn, PhiK, Matplotlib, and seaborn.

## Project materials

- [English notebook](sea_turtle_mass_estimation_EN.ipynb)
