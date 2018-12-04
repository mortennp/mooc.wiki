# Course 2: Competitive DS / How to win Kaggle 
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
