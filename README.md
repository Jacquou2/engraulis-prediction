# Predicting the presence of European anchovy in the Mediterranean

Regression models that predict the probability of observing **European anchovy** (*Engraulis encrasicolus*) at unseen locations in the Mediterranean Sea, based on environmental measurements such as temperature, salinity, bathymetry, substrate and distance to rivers.

This was an individual project for the course *Information Retrieval and Data Mining* at Democritus University of Thrace (2021–2022). It ran as a class competition on Kaggle: [engraulis-prediction](https://www.kaggle.com/c/engraulis-prediction/).

## Data
- **Training set:** 437 observations with **6,831 features**.
- **Target:** `Overall Probability`, a value from 0 to 1.
- **Test set:** unseen points, used for the Kaggle leaderboard.

The data belongs to the competition and is not included here. To run the notebooks, download `train.csv` and `test.csv` from the competition page into the `data/` folder.

## Approach
1. **Exploratory analysis** ([01](notebooks/01_exploratory_analysis.ipynb)): how temperature, salinity, substrate, bathymetry and river distance relate to the target.
2. **Model:** Random Forest regressor with 5-fold cross-validation, evaluated with RMSE. The cross-validation framework comes from the course's starter notebook.
3. **Experiments**, each in its own notebook:
   - [02](notebooks/02_outlier_handling.ipynb) Outlier handling with Tukey's box-plot method
   - [03](notebooks/03_feature_selection_correlation.ipynb) Feature selection by Spearman correlation (> 0.9)
   - [04](notebooks/04_feature_selection_importance.ipynb) Feature selection by Random Forest importance (keeping features above the mean)
   - [05](notebooks/05_feature_engineering.ipynb) Feature engineering: shallow-water indicator and distance from "ideal" surface temperatures
   - [06](notebooks/06_final_model.ipynb) **Final model:** feature engineering combined with importance-based selection
4. **Hyperparameter tuning** of `max_depth`, `n_estimators` and `min_weight_fraction_leaf`.

All 22 runs are logged in [experiments.md](experiments.md).

## Results
| | Public leaderboard RMSE | CV RMSE |
|---|---|---|
| Baseline (initial features, depth 4) | 0.20926 | 0.18469 |
| Tuned Random Forest (initial features) | 0.20252 | 0.17654 |
| **Feature engineering + importance-based selection** | **0.19690** | 0.17733 |

**What worked:** removing features with below-mean importance, and adding domain-inspired temperature and bathymetry features.

**What did not work:** replacing outliers with the mean, and merging highly correlated features. Both made the leaderboard score worse.

| Target by seabed substrate | Feature importance (final notebook) |
|---|---|
| ![Overall probability by substrate type](images/substrate_type.png) | ![Random Forest feature importance](images/feature_importance_final.png) |

## Known limitations
- `obs_id` (the row identifier) was kept as a model feature. It should be excluded, because it carries no environmental information.
- The prediction-clipping line (`apply(lambda x: ...)`) is not assigned back to the output, so predictions are not actually clipped to [0, 1].
- The final notebook was saved with `max_depth=12` and `n_estimators=150`. The best leaderboard score (run 20) used `max_depth=7` and `n_estimators=130`.

## How to run
```bash
pip install -r requirements.txt
# put train.csv and test.csv in data/
jupyter notebook notebooks/
```
The code was written in 2022 on Kaggle/Colab. `requirements.txt` pins library versions that support it.

## Tools
Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · seaborn · Jupyter · Kaggle
