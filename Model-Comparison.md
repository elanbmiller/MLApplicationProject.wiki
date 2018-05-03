# Model Comparison
We used 10-fold cross validation for each of the previous models and techniques we've used, and we repeated this 10 times for average results to accurately represent our models.

We performed this on our Ridge Classifier, Gaussian Processes (using both and RBF kernel and a Matern kernel), as well as PCA. We again performed PCA on the Iris data set; we couldn't use it on our data set because it contains categorical features.

The results clearly indicated what we had seen in the past: the Ridge Classifier is the strongest one we've used.

We found an average cross validation score of 83.95 % for the Ridge Classifier, 73.84 % for the GP with an RBF kernel, 74.5 % for the GP with a Matern kernel, and 80.1 % success for PCA using 2 principal components (down from 4) on the Iris data set. Without using PCA on the Iris data set, the Ridge Classifier had an average cross validation score of 83.5 %.

The Ridge Classifier is thus clearly the strongest model of the one's we've used. If we were able to use PCA with it, PCA might also prove useful in reducing complexity and learning time without compromising on the success rate.