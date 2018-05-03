# Decision Tree Classifier
We used scikit-learn's [Decision Tree Classifier](http://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) as our classifier. It uses an optimized version of the CART algorithm.

After creating the classifier and fitting it to the training data, we then computed the scores using 10-fold cross-validation for each fold. The score was determined using the mean accuracy metric.

We then evaluated the classifier on the test set. This resulted in an accuracy of ~81% and took 3.128 seconds to run.