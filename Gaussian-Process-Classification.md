# Gaussian Process Classification

We used scikit-learn's [Gaussian Process Classifier](http://scikit-learn.org/stable/modules/generated/sklearn.gaussian_process.GaussianProcessClassifier.html) as our classifier. It performs Gaussian Process (GP) classification using a Laplace approximation.

In order to train and evaluate the classifier, we randomly sampled 1% (326 examples) of it.

We compared the RBF kernel with length-scale=1, and the Matern kernel with length-scale=1 and nu=1.5. For each model, we created the classifier and fit it to the training data. We then computed the predictions using 10-fold cross-validation.

We then evaluated the classifier on the test set using an accuracy score. This resulted in an accuracy of ~75%.