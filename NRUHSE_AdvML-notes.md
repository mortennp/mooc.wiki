# Course 5: Deep Learning in Computer Vision

## Intro
* Viola-Jonas was first successful face recognition (non-DL).
* David Marr's 1970 model of human vision system.
* Informally success of a CV solution could be measured by CV-specialized Turing test: what and where?
* Pin-hole model discussed by ancient Greeks still valid
* Upon projection from 3D to 2D angles and distances are always lost (a square can appear rect), and depending on optics linearity sometimes lost too
* Fundamentally a digital image is a sampling/discretization of the brightness in the the 2D projection - brightness scale represented with a fixed number of bits
* Human eye: lens ~ lens, pupil ~ aperture (pin-hole), retina ~ sensor array
* Human visual system has cones that measure color and rods that measure brightness, fovea has highest density of cones and almost absent of rods
* Fovea is 1 or 2 degrees wide, and outside cones are almost absent (and rods increase to max at 30 degrees each side of fovea)
* Physiological focus point moves every 100ms and thus the physical signal picked up by visual systems is a succession of samples of the scene with sharp focus around fovea
* The brain makes a stable perception out of this blurry input!
* There are three types of cones (S, M, L) with different response modes across the wavelength spectrum
* The human translation from spectrum input to cone response is lossfull, different spectrums can produce the same cone response: metamer
* Trichromatic color theory says one can obtain any color as weighted combo of three base colors
* Grassman's Laws encode that color matching appear to be linear
* CIE RGB 1931 correspond the primaries to the cone system (full analog, each primary is a wavelength)
* However, experiments show that negative weights are needed too to represent all wavelengths as an RGB combo
* RGB only uses weights, no explicit brightness and chromaticity info
* CIE XYZ 1931 was an attempt to explicitly code that (Y=brightness, X,Z chromacity)
* Difference between sRGB, AdobeRGB, etc. is the primaries they use, and hence the gamut they can cover
* Human perceive brightness diff in dark areas better than in bright, so models gamma-transform Y and store transformed
* In digital camera the sensor see only brightness, but in from is a Bayer filter with primary colors in in array, one for each pixel, and demosaicing is necessary to interpolate colors

## Basic image processing
* Linear brightness correction is very rarely "harmful" as preprocessing in CV pipeline
* But non-linear (gamma-parameterized) is sometimes necessary for perceptual improvement (high contrast images where you want to recover details in dark)
* Histogram normalization (non-parametric) sometimes used on high-contrast images too
* Spatial filter with weights ~ filter kernel, for example Box Filter is linear (non-weighted) average, any weight that sum top 1 are valid
* Convolution means application of filter
* Gaussian Kernel uses filter weights from bivariate Gaussian, best practices is to set filter half-width to approx 3\sigma, do-noise vs blur trade-off
* Sharpening is basically adding a fraction (\alpha) of the diff between the orig and the blurred, because that diff is the detail - usually implemented/encoded with umask
* Formally edges are defined in terms of intensity gradients, which in discretized land can be approximated with finite differences
* Finite difference filters: Roberts, Prewitt, Sobel, Sharr
* It follows that edge detection is very sensitive to noise, so usually (Gaussian) blur is applied before the edge filter - can be combined into single convolution.
* Canny edge detector (1986) applies non-maximum suppression to the map of gradient magnitude that result from FD filtering.
* DL can overcome some of the inherent limitations that Canny has because it is brightness-gradient-based. 

# Course 2: Competitive DS / How to win Kaggle 

(Search HM for "NRUHSE_AdvML notes")

## Instructors
Instructors
https://github.com/geffy
https://github.com/kaz-Anova 

## Intro
* No free lunch: There is no method which outperforms all others for all tasks, or For every method we can construct a task for which this particular method will not be the best
* sklearn has instruction illustration of [decision surfaces]( http://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html)
* Linear models separate space with hyperplane, tree-based models split space into boxes, k-NN rely on distance metric between points
* NN and GBDT are most powerful and produce smooth non-linear decision surfaces

## Feature preprocessing
* Non-tree-based models depend hugely on scaling of features
* sklearn has MinMaxScaler, StandardScaler
* Order common transform are rank, log1p, np.clip to remove outliers, or np.sqrt
* An Ordinal feature is a Categorical with sequence/order
* Use sklearn LabelEncoder or Pandas factorize to convert categories to numbers
* Categorical features can be frequency encoded ...
* ... or expanded to several new feature columns with one-hot encoding
* One-hot used for non-tree-based
* Label or frequency encoding used for tree-based
* Common features to add for base date features:
  * Number of day in week, month, quarter, year
  * Time after/until next important date (holiday, earnings announcement, etc.)
* Missing values
  * Can be filled with -1, -999, mean, median, imputation (fillna)
  * Or an explicit "XIsNull" feature can be added
  * But do not fill missing values until after feature generation
* Bag of words for text features
  * Create a representation the size of the vocubulary 
  * First preprocessing: lowercase, lemmatization, stemming, stopwords
  * Then use bag of words, perhaps on N-grams (CountVectorizer)
  * Finally apply TFIDF (TfIdfVectorizer)
* Use embeddings to generate smaller representations (Word2vec, Glove, FastText, Doc2vec)
* Use cross-training/fine-tuning of CNNs to create vectors/embeddings from images 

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
* On Kaggle leaderboard shuffle can occur due to: randomness, too little data in total, different public/private test set distributions

## Metrics
* MSE is same scale as y, RMSE is not
* R2 is MSE normalized to [0,1] 
* Best constant prediction for MSE family is mean of target value
* Mean Absolute Error (MAE) - favor it over MSE if you are sure there are outliers (of target value?) as it is more robust than MSE
* Best constant prediction for MAE is median of target value
* Mean Squared Percentage Error (MSPE) - weighted version of MSE, best constant prediction is weighted target mean
* Mean Absolute Percentage Error (MAPE) - weighted version of MAE, best constant prediction is weighted target median
* Mean Squared Logarithmic Error (MSLE) - MSE in log space, best constant prediction is target mean in log space
* Bookmark "Classification metrics review"
* 
* Similarly Cohen’s Kappa (maybe the quadratic weighted?) is normalization of ... what?
* In general best constant prediction is derived by setting derivative of metric to zero and solving for the value of the constant
* Strictly loss is a proxy for metric when library does not support optimizing metric
* Most libraries support optimizing MSE family directly
* When library does not support metric one can always use early stopping (detecting when metric stops decreasing, even if loss is still decreasing)
* For some algos weighted resampling of the training data can also be used

## Mean encodings (aka Advanced Features I)
* For interaction of categorical feature with binary classification target
* With Goods = number of ones and Bads = number of zeros
  * Likelihood (avg/mean)
  * Weight of evidence (ln(Goods/Bads)*100)
  * Sum
  * Diff
* Regularization of mean encodings
  * Stratified k-fold CV (calc mean encoding on train and add as feature in holdout, use global mean for NA, then fit (using another CV loop))
  * Smoothing (mean(target)*nrows + globalmean * alpha)/(nrows+alpha)
  * Noise - crucial for LOO mean encoding, which is otherwise very leaky
  * Expanding mean - implemented in CatBoost
* Extensions exist to multiclass as well as to regression.

## Hyperparam tuning
* Feature engineering is usually much more valuable than hyperparam tuning
* Understand how parameters influence model
* Select the most influential 
* Tune them (find the overfitting threshold and reduce to higher bias/lower variance from there)
* Tree-based models (XGBoost, LightGBM, CatBoost, RandomForest, ExtraTrees): 
  * Increasing max depth, num estimators, num rounds, subsample/fraction allow more (over)fitting
  * Increasing min_data_in_leaf acts as regularizer
* Neural nets:
  * Number of layers, number of neurons, activation, and network architecture in general are obvious hyperparams
  * Modern optimizers like Ada and Adam tend to overfit more than good old SGD, which can hence be regarded a regularizer
  * Small batch size is a regularizer too
  * Are there are dedicated regularizers such as L1/L2 weight penalty, drop connect, dropout

## Tips and Tricks / Practical advice
* Downcast from 64 bit types to 32 bit types when possible lossless to memory and fit time
* Convert from CSV to hdf5/npy
* Process large datasets in chunks
* Start with LightGBM as lightning fast
* Start with simple model in e2e pipeline of reading data, adding features, fitting, tuning, submitting
* While feature engineering use simple model such as RandomForest to measure quality of added features, the more complex models will get same or better lift from good features
* Fix seeds for reproduceability
* Us CVS system, such as Git 
* Read research papers
* Follow forums and public kernels
* One notebook pr. submission
* Organise code so switching from cross validation (train/val) to submission (full train/test) is factored out

## Advanced Features II
* Group on something (categorical) and use any math/stat function: min, max, mean, median, std, var, sum, quantile
* If not obvious grouping use mean encode all variables and use kNN with BrayCurtis distance metric
* Matrix factorization can be regarded as both dim reduction and feature encoding: PCA, SVD, NMF
* Feature interactions: categorical features can be 
  * ...textually joined with separator, and the text-join can then be one-hot encoded
  * or each feature can be separately one-hot encoded, and the resulting feature columns can be pairwise multiplied
  * or some other math/stat op
* Bulk generate features and use RandomForest of some sparsity constraint to find most important
* Some tree models (and neural networks) implicitly generate an encoding
* tSNE: play with perplexity or get fooled easy

## Ensembling
* Ensemle methods come in two flavors: bagging and boosting
* Bagging is averaging several deep/full-variance base estimator fits to reduce variance/overfitting. Depending on whether each fit is on subset of data and/or features bagging is called: pasting, bagging, random subspaces or random patches
* Boosting is sequentially combining shallow/week base estimators to reduce their combined bias
* Random Forest and Extra Trees are two averaging algos for decision trees
