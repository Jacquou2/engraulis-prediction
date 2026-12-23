# Experiment log

All experiments use a Random Forest regressor with 5-fold cross-validation (`random_state=2022`).
Scores are **RMSE** (lower is better):

- **Public score:** the Kaggle public leaderboard.
- **CV score:** the mean RMSE over the 5 validation folds.

Experiments are numbered in the order they were run. This table is translated from my original Greek report.

| # | Public score | CV score | Parameters | Features | What changed / conclusion |
|---|---|---|---|---|---|
| 1 | 0.20926 | 0.18469 | depth 4, trees 100, mwfl 0.05 | Initial features | Baseline |
| 2 | 0.21303 | 0.18874 | depth 4, trees 100, mwfl 0.05 | Outliers | Tukey's box-plot method; outliers replaced with the feature mean |
| 3 | 0.21185 | 0.18860 | depth 4, trees 100, mwfl 0.05 | Feature selection | Features with Spearman correlation above 0.9 treated as one feature |
| 4 | 0.20859 | 0.18362 | depth 5, trees 100, mwfl 0.05 | Initial features | Changed `max_depth` |
| 5 | 0.20831 | 0.18337 | depth 6, trees 100, mwfl 0.05 | Initial features | Changed `max_depth` |
| 6 | 0.20829 | 0.18323 | depth 7, trees 100, mwfl 0.05 | Initial features | Changed `max_depth` |
| 7 | 0.21030 | 0.18766 | depth 6, trees 100, mwfl 0.08 | Initial features | Changed `min_weight_fraction_leaf` |
| 8 | 0.20429 | 0.17810 | depth 6, trees 100, mwfl 0 | Initial features | Changed `min_weight_fraction_leaf`; 0 is the best value |
| 9 | 0.20284 | 0.17782 | depth 7, trees 130, mwfl 0 | Initial features | Changed `max_depth` and `n_estimators` |
| 10 | 0.20252 | **0.17654** | depth 8, trees 150, mwfl 0 | Initial features | Changed `max_depth` and `n_estimators` (best CV score) |
| 11 | 0.20289 | 0.17862 | depth 7, trees 130, mwfl 0 | Outliers | Replacing outliers makes performance worse |
| 12 | 0.20632 | 0.17963 | depth 7, trees 130, mwfl 0 | Feature selection | Correlation-based selection makes performance worse |
| 13 | 0.20181 | 0.17727 | depth 7, trees 130, mwfl 0 | Feature engineering | New features: `IsBathymetryCloseToZero` (1 when depth < 10 m) and `IdealMeanTemp`, `IdealMinTemp`, `IdealMaxTemp` = (x − ideal)² / max(x)², with ideal = 10.8, 7.1 and 18 |
| 14 | 0.20181 | 0.17727 | depth 7, trees 130, mwfl 0 | Feature engineering | Ideal-temperature features changed to (x − ideal)³ / max(x)³ |
| 15 | 0.20280 | 0.17725 | depth 7, trees 130, mwfl 0 | Feature engineering | Added `salinitySurface_August_mean_Inv`, an inverted and normalised version of the feature most correlated with the target (−0.747); did not improve the overall score |
| 16 | 0.20168 | 0.17733 | depth 7, trees 130, mwfl 0 | Feature engineering | `IsBathymetryCloseToZero` threshold changed to 50 m |
| 17 | 0.19790 | 0.17769 | depth 7, trees 130, mwfl 0 | Feature selection | Random Forest run twice: the first run gives feature importances, the second drops features with zero or below-mean importance |
| 18 | 0.20565 | 0.18376 | depth 7, trees 130, mwfl 0 | Feature selection | Both selection methods (correlation and importance) combined |
| 19 | 0.21518 | 0.18550 | depth 7, trees 130, mwfl 0 | Feature selection | Random Forest run twice; the second run uses only the 20 most important features |
| 20 | **0.19690** | 0.17733 | depth 7, trees 130, mwfl 0 | Selection + engineering | Importance-based selection (above mean) combined with feature engineering (**best public score**) |
| 21 | 0.19783 | 0.17817 | depth 8, trees 100, mwfl 0 | Selection + engineering | Changed `max_depth` and `n_estimators` |
| 22 | 0.20084 | 0.17656 | depth 8, trees 150, mwfl 0 | Feature engineering | Changed `max_depth` and `n_estimators` |

*depth = `max_depth`, trees = `n_estimators`, mwfl = `min_weight_fraction_leaf`*
