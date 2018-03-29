# Linear Classifier
We used scikit-learn's [Ridge Classifier](http://scikit-learn.org/stable/modules/generated/sklearn.linear_model.RidgeClassifier.html) as our linear classifier. It's simply a classifier that uses ridge regression.

After creating the linear classifier and fitting it to the training data, we then computed the scores using 10-fold cross-validation for each fold. The score was determined using the mean accuracy metric.

We then evaluated the classifier on the test set. This resulted in an accuracy of ~84%.