## Linear Regression
* How it works - Combines four variables into a weighted score and then turns it into the probability where Team A wins based off of historical matchups.

* Why we chose it
1. Binary outcome - Won(1) or Lost(0)
2. Interpretable coefficients - Easy to understand numbers and can help us understand how each team statistic effects predicted odds of winning
3. Probabilistic prediction - Gives us a probability that can be used to determine win/loss prediction

How to interpret the coefficients - 
1. Seed - Negative coeffcient, as the seed number increases, the predicted probability of Team A winning decreases, assuming other variables stay the same.
2. Win % - Negative coefficient, as win percentage increases, the model's predicted probability of Team A winning decreases, assuming the other variables stay constant.
3. Points Scored - Positive coefficient, as points scored increases, the probability of Team A winning increases.
4. Points Allowed - Negative coefficient, as points allowed increases, the probability of Team A winning decreases.

<img width="2700" height="1500" alt="logistic_coefficients" src="https://github.com/user-attachments/assets/81b24051-5895-41ae-8acd-28a548bdce4f" />



## K-Nearest Neighbors (KNN)
* How it works - Finds K most similar historical matchups using the four standardized features, and then predicts the winner based on the majority of those matchups.

* Why we chose it - 
1. Similar team matchups may have similar outcomes
2. Can capture patterns without assuming linear relationship, helping predict game outcomes.

* Why we chose K=31
We chose our K as 31 because we got the highest validation accuracy at 31. We did not test beyond that but would have liked to because we want to see where the highest validation accuracy would have been at, but we should be careful not to go too high as that can cause underfitting. We tested odd numbers until 31 and at first (until around 15) the validation accuracy was fluctuating and then was increasing until 31. 

<img width="2700" height="1500" alt="knn_validation" src="https://github.com/user-attachments/assets/341b98d4-d7f4-450f-ae5a-85f8ffd1cc3c" />

