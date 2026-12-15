Linear Regression - 
* How it works - Combines four variables into a weighted score and then turns it into the probability where Team A wins based off of historical matchups.

* Why we chose it
1. Binary outcome - Won(1) or Lost(0)
2. Interpretable coefficients - Easy to understand numbers and can help us understand how each team statistic effects predicted odds of winning
3. Probabilistic prediction - Gives us a probability that can be used to determine win/loss prediction

K-Nearest Neighbors - 
* How it works - Finds K most similar historical matchups using the four standardized features, and then predicts the winner based on the majority of those matchups.

* Why we chose it - 
1. Similar team matchups may have similar outcomes
2. Can capture patterns without assuming linear relationship, helping predict game outcomes.

* Why we chose K=31
We chose our K as 31 because we got the highest validation accuracy at 31. We did not test beyond that but would have liked to because we want to see where the highest validation accuracy would have been at. We tested odd numbers until 31 and at first (until around 15) the validation accuracy was fluctuating and then was increasing until 31. 

