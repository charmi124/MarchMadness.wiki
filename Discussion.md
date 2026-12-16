
## What Went Well

Several parts of our March Madness prediction research went well:
* Successfully combined and preprocessed our three datasets
* Created four predictor variables to compare team performance
* Successfully trained and evaluated Logistic Regression and K-Nearest Neighbors (KNN)
> Logistic Regression achieved testing accuracy of 71.86%, which outperformed KNN (testing accuracy: 67.66%) and the baseline model (testing accuracy: 69.76%).

## Areas for Improvement

* **Testing Additional K values:** Testing additional values of K in order to improve KNN performance and to hopefully get more accurate data. We used K=31, but since our K graph was going up we could have tested additional values of K to go further such as K=41 or K=51 and see if that yielded better results.
* **Confusion Matrix:** Using the confusion matrix to see if we predicted wins and losses correctly rather than the brier score to see how reliable our predicted probabilities are since brier scores would have been better to see how likely a team is to win rather than selecting a winner.

## Future Research Questions

* Can other machine learning models produce better predictions?
* Which team statistics are most useful for predicting tournament outcomes?
* Are later tournament rounds more difficult to predict that earlier rounds?