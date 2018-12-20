* Estimator is the core fitting interface, the estimated params are accessible as the ‘%s_’-named attributes of the estimator.
* Estimator has .score method that takes test data and returns a bigger is better number.
* Np.logspace is a good tool for producing hyperparm candidates
* L2/Shrinkage/Ridge, L1/Sparsity/Lasso
* The cross_val_score function takes a cross validator parameter (cv) and one can also override the score function used, defaults to the score function of the estimator passed
* cross_val_score splits, fits, scores as dictated by cv
* For the cv parameter use one of the cross-validation generators, for example: KFold, StratifiedKFold, GroupKFold
* GridSearchCV is for fitting hyper-params, it has the same signature as a base estimator, so can be passed to cross_val_score too! - resulting in nested cv
* Some estimator algorithms have dedicated more efficient grid search exposed separate estimator, e.g. Lasse vs LassoCV
* pipelines are for combining estimators
* A double underscore __ in param names is used in dicts when passed to a GridSearchCV with a pipeline, such as: ‘pca__n_components’ and ‘logistic__alpha’
* sklearn support different algorithms/optimizers for the same problems: Lasso, LassoLars, LassoCV, LassoLarsCV, BayesianLasso
* Logistic regression supports name of different solvers on the command line, different solvers support different regularizers and have different characteristics
* Transforms (of features) use the same .fit signature as estimators
* Many of the sklearn estimators support multi-output in the sense that the dimensions of the output has intra-dependencies, so would not be the same to fit D single-dimension models