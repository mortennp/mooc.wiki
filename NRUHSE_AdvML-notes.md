# Course 2: Competitive DS / How to win Kaggle 

## EDA
* To understand and get intuition about the data, idea -> visual -> hypthesis -> idea
* Learn the domain
* Understand how the data was generated/sampled, to set up proper validation
* Visualizations to explore features:
  * histograms
  * plots (row index vs feature value)
  * statistics (df.describe)
  * row index vs feature index (with legend stating NA or empty string or large number or small number)
* Visualizations to explore feature _relations_:
  * Pairs: scatter plot, correlation plot (pd.scatter_matrix or df.corr+plt.matshow)
  * Groups: df.mean().plot(style='.'), df.mean().sort_values().plot(style='.')
* Cleaning: Look for constant features and duplicated features (nunique, factorize, drop_duplicates)
* Identify similarities and differences between train and test features and feature values/statistics

## Validation
* Holdout (ShuffleSplit), KFold, Leave-one-out
* Use stratified sampling to preserve the target distribution (of classes or target) over different folds
* Validation split of train should replicate train/test split of entire dataset
* In particular for time series prediction validation split should also be time based
* Tune hyperparams on one split, eval score on another split

## Metrics
* MSE is same scale as y, RMSE is not
* R2 is RMSE normalized to [0,1]
* Similarly Cohen’s Kappa (maybe the quadratic weighted?) is normalization of ... what?
* Best constant prediction for MSE family is mean of target value
* Best constant prediction for MAE is median of target value
* In general best constant prediction is derived by setting derivative of metric to zero and solving for the value of the constant
* Strictly loss is a proxy for metric when library does not support optimizing metric
* Most libraries support optimizing MSE family directly
* When library does not support metric one can always use early stopping (detecting when metric stops decreasing, even if loss is still decreasing)
* For some algos weighted resampling of the training data can also be used
