# Chapter 5

* Occams razor, parsimony
* Model’s representational capacity <= effective capacity
* Vapnik-Chervonenkis dimension
* Generalization gap is bounded above by a quantity that increases with model capacity but decreases with number of training examples
* Bayes error is the error incurred by an oracle making predictions, due to noise in data generating distribution, or because feature vector x does not incur all driving variables
* Logical reasoning uses firm deterministic rules, machine learning uses probabilistic rules
* No free lunch theorem (Wolpert, 1996): all classification algorithms have the same average generalization error over all possible data generating distributions – so the challenge for ML practitioners is to decide what subset of all distributions is relevant to the real-world problem they are facing
* Regularization and model capacity (number of params) are two ways of defining a subset.
* The tolerances (epsilons), regularization weights (lambdas), and model capacities are typically hyper-parameters, meaning they are not trained but searched – and the generalization error on the validation set is chosen to select the bester hyper-params, before test error is evaluated.
* K-fold cross-validation is used when the data set is too small to yield a generalization error estimate with low enough variance
* Theta-hat is the point estimate of Theta
* In the frequentist perspective on statistics we assume that the true Theta is fixed but unknown, and Theta-hat is a function of the data 
* Point estimators have these properties:
  * The bias is the difference between the expected value of the point estimate (over the data) and/minus the true Theta.
  * An estimator is asymptotically unbiased if the limit of the bias is zero as the size of the sample set increases
  * The sample mean is the sum of the sample divided by the size (m) of the sample set
  * The sample mean is an unbiased estimator of the mean
  * The sample variance is the sum of the squared differences from the sample mean divided by the size (m) of the sample set
  * The sample variance is (rho)2 (m-1)/m
  * The unbiased sample variance estimator divides by (m-1)
  * Unbiased estimators are not always the best (why?)
  * The variance and standard error a point estimator is simply that – over the different training sets – they are attempts to answer how much an estimator varies over different samples
  * The standard error of the sample mean reduces to  (rho)/sqrt(m) where (rho)2 is the true variance (which is unknown) – but when using both unbiased and biased estimator of (rho) instead both underestimate the SE, for large m using the unbiased estimator of (rho) is reasonable 
  * In ML the variance of the test set sample mean of error is used as a confidence interval around the test set mean error
  * Bias measures expected deviation from true value and variance measures the expected deviation of any single sample.
  * The mean squared error (MSE) of an estimate is expected squared difference from the true
  * MSE = bias2 + variance, and the interpretation to overfitting/underfitting is that increasing model capacity increases the variance but decreases bias.
  * Informally, an estimator is (weakly) consistent if it plims to the true value when the sample size increases
* Maximum likelihood estimation searches for the parameters that make the data most likely 
* Maximizing MLE can be interpreted as minimizing the distance between the empirical distribution given by the training set (from) and the model distribution (to), when the degree of similarity is measured by the Kullback-Leibler (KL) divergence – the empirical/data-generating-process term (from) is not dependent on the model, so drops out when maximizing over Thetas, and leaves the minimization of the negative log-likelihood, which is equivalent to MLE
* Minimizing KL divergence corresponds to minimizing the (information theoretic) cross-entropy between the distributions.
* Cross-entropy is sometimes erroneously used to mean specifically negative log-likelihood (NLL) of a Bernoulli or softmax distribution, but is generally applicable
* For example, MSE is the cross-entropy between the empirical and a Guassian.
* Linear regression is MLE using a Guassian model family for p(y|x), where y-hat predicts the mean of a Gaussian with fixed variance
* Ideally we would use the true data-generating p as opposed to p-hat, but we don’t have access to the former.
* Under appropriate conditions MLE is a consistent estimator
* The Cramer-Rao lower bound shows that no consistent estimator has lower MSE than MLE, so MLE is efficient too
* In frequentist view the true Theta is fixed and the data is varying/being sampled
* 	
* Switching to Bayesian statistics: the data is observed and thus fixed, but the true Theta is a random variable
* Before observing the data the Bayesian approach identifies a prior distribution p(Theta) – usually with high entropy and high uncertainty about Theta. The estimation process then produces a posterior with less entropy that typically concentrates around a few likely values of the parameters.
* Instead of frequentist point estimates (with variance and SE estimates), Bayesian estimation produces a full (estimated) prediction over Theta.
* Critics of the Bayesian approach point at the prior as a source of subjective human affecting the predictions
* Bayesian methods typically generalize much better when limited training data but is more computationally expensive than frequentist
* The maximum a posteriori (MAP) point estimate strikes a balance between MLE and Bayesian by choosing the maximal posteria probability
* One can say MAP approximates full Bayesian
* In the same way many MLE-with-regularization strategies can be viewed as tractable approximations to Bayesian 
* The smoothness prior, aka local constancy prior, is a common implicit prior
* Smoothness prior is often sufficient for simple tasks and models, but insufficient for DL
* K-nearest-neighbors is an extreme version of smoothness prior
* Local kernels and decision trees have the “smoothness prior only” weakness too (does not scale to DL-complexity)
* With proper additional constraints on the prior (and therefore the manifold being modeled) it is possible to separate significantly more than O(k) regions with only k examples, up to O(2^k).
* DL can be regarded as learning the additional constraints in favor of explicitly stating them (although I suppose the model architecture does make some of the constraints very explicit…)
* The ML use of the word manifold is more loose than the formal math def, but still means a smaller number of degrees-of-freedom inserted into a higher-dimensional space
* Manifold learning basically assumes that the vast majority of the input space is “illegal” with the “legal” inputs concentrated on a (small set of) manifolds.
* Similarly one can say that the prior has high concentrations of probability mass.
* That is the “manifold hypothesis” 


# Chapter 10: Recurrent and recursive nets

* Recurrent DL builds on idea from 1980s statistics: share parameters across a model. 
* Without this sharing it would not be possible to generalize from sequence lengths not seen in training, nor possible to share statistical strength across time indices 
* Similar to how conv networks share parameters, but conv is shallow, it “only” shares with input close by – with recurrent on the other hand each member of the output is a function of the previous members of the output
* Computational graphs used to visualize, often unfolded from recursive calculation specifications
* The un-unfolded graphs use a black square to indicate a time delay of one step
* Essentially any function involving recurrence can be modelled as a recurrent network
* RNN learns a single function f that produces the next state (hidden layer h) given the previous state and the external input – as opposed to a series of functions g_t for each time step
* Many RNN configuration are possible:
  * Output at every timestep, or only output at sequence end
  * Recurrent hidden to hidden, hidden to output, output to output, output to hidden
* Hidden to hidden recurrence is Turing equivalent (but none of the other three are)
* BUT hidden to hidden recurrence requires Back Propagation Through Time (BPTT) which scales O(tau), tau being the number of time steps
* BPTT is nothing more than BP unrolled through the entire computation graph
* Teacher forcing is using the true output value of time step t to guide training, can parallelize training of time steps when only output to hidden/output connections (because the true output value is known)
* Teacher forcing can sometimes be problematic at test/production time because there can be a gap between the kinds of outputs seen at training (“true”) and the outputs seen during run (predicted)
* With hidden to hidden the hidden layer state can be regarded as a memory connecting the (distant) past with the future.
* The parameter sharing is efficient in terms of model size, but makes the model harder to train.
* There is a stationary assumption that the relationship between time step t and t+1 does not depend on t’
* When sampling a new sequence from the RNN how is it decided when to stop?
  * Train with special end symbols for discrete/symbolic outputs, or
  * Train with a sigmoid unit that predicts whether to continue, or
  * Or add tau as input (and output?)
* Bookmark section 10.5
