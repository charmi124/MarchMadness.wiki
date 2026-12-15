Linear Regression - 
* How it works - Combines four variables into a weighted score and then turns it into the probability where Team A wins based off of historical matchups.

* Why we chose it
1. Binary outcome - Won(1) or Lost(0)
2. Interpretable coefficients - Easy to understand numbers and can help us understand how each team statistic effects predicted odds of winning
3. Probabilistic prediction - Gives us a probability that can be used to determine win/loss prediction
<img width="515" height="357" alt="Screenshot 2026-12-15 at 11 48 49 AM" src="https://github.com/user-attachments/assets/779900e2-6cdc-4f5f-bd3f-dedfe72249db" />


K-Nearest Neighbors - 
* How it works - Finds K most similar historical matchups using the four standardized features, and then predicts the winner based on the majority of those matchups.

* Why we chose it - 
1. Similar team matchups may have similar outcomes
2. Can capture patterns without assuming linear relationship, helping predict game outcomes.

* Why we chose K=31
We chose our K as 31 because we got the highest validation accuracy at 31. We did not test beyond that but would have liked to because we want to see where the highest validation accuracy would have been at. We tested odd numbers until 31 and at first (until around 15) the validation accuracy was fluctuating and then was increasing until 31. 
<img width="579" height="359" alt="Screenshot 2026-12-15 at 11 49 37 AM" src="https://github.com/user-attachments/assets/a0bf0c2c-d554-4369-b00f-f9d4fd88a1c9" />


