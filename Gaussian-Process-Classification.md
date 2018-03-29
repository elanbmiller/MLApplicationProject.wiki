# Gaussian Process Classification

We used scikit-learn's [Gaussian Process Classifier](http://scikit-learn.org/stable/modules/generated/sklearn.gaussian_process.GaussianProcessClassifier.html) as our classifier. It performs Gaussian Process (GP) classification using a Laplace approximation.

In order to train and evaluate the classifier, we create a training subset that is randomly sampled containing 1% (326 examples) of the original data and a test set contain 2% of the origin data also randomly sampled.

We compared the RBF kernel with length-scale=1, and the Matern kernel with length-scale=1 and nu=1.5. For each model, we created the classifier and fit it to the training data. We then computed the predictions using 10-fold cross-validation.

We then evaluated the classifier on the test set using the negative log predictive density (NLPD) as the error metric. The GP classifier using the RBF kernel resulted in an NLPD of -225.966 and the GP classifier using the Matern kernel resulted in an NLPD of -228.414.