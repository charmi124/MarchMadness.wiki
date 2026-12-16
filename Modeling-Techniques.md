Our project utilized 2 machine learning models to predict the winners of the NCAA March Madness games:
1. Logistic Regression
1. K-Nearest  Neighbors (KNN)

Both models are supervised classification models which utilized our 4 predictor variables (seed difference, win percentage difference, points scored difference, and points allowed difference) to predict our target variable (whether Team A wins (1) or loses (0))

`EXPLAIN WHY WE SELECTED THESE MODELS`


## Logistic Regression

**How it works:**
Logistic Regression combines four predictor variables into a weighted score and then turns it into the probability where Team A wins based off of historical matchups. It essentially converts the score into a probability between 0 and 1

Example)
* **Probability above 50%:** Predict Team A wins (1)
* **Probability below 50%:** Predict Team A loses (0)

**Why we chose it:**
1. **Binary outcome** - Our target variable has 2 outcomes: Won(1) or Lost(0)
2. **Interpretable coefficients** - Easy to understand numbers and can help us understand how each team statistic effects predicted odds of winning
3. **Probabilistic prediction** - Gives us a probability that can be used to determine win/loss prediction

_**How to interpret the coefficients:**_

Logistic Regression assigned a coefficient to each of our 4 predictor variables using our historical NCAA tournament results. 

A positive coefficient increases the odds of Team A winning which means that increasing a predictor increases the predicted odds of Team A winning, while a negative coefficient means that increasing it decreases the predicted odds, assuming the other predictors remain constant.
 
1. **Seed** - Negative coefficient, as the seed number increases, the predicted probability of Team A winning decreases, assuming other variables stay the same.
2.** Win %** - Negative coefficient, as win percentage increases, the model's predicted probability of Team A winning decreases, assuming the other variables stay constant.
3. **Points Scored** - Positive coefficient, as points scored increases, the probability of Team A winning increases.
4. **Points Allowed** - Negative coefficient, as points allowed increases, the probability of Team A winning decreases.

<img width="1422" height="783" alt="Screenshot 2026-12-15 at 7 58 13 PM" src="https://github.com/user-attachments/assets/302ac07b-ca41-41ac-8308-ad37e26fac00" />

***


## K-Nearest Neighbors (KNN)

**How it works:**

Finds K most similar historical matchups using the four standardized features, and then predicts the winner based on the majority of those matchups.

**Why we chose it:**
1. **Similar matchups:** Similar team matchups may have similar outcomes. KNN uses nearby historical matchups to predict winners by comparing the similarities between matchups (using our 4 numerical predictors) and classifying games based on their nearest neighbors.
2. **Different approach:** KNN can capture patterns without assuming linear relationship, helping predict game outcomes. This allows us to capture patterns that Logistic Regression might miss. 


**Why we chose K=31**

We tested the following values:

**K = 3, 5, 7, 9, 11, 15, 21, and 31**

By training KNN using the training dataset and measuring the accuracy of the validation dataset for each value we determined that: **K=31 achieved the highest validation accuracy of approximately 69.4%.**
<img width="399" height="222" alt="Screenshot 2026-12-15 at 9 15 35 PM" src="https://github.com/user-attachments/assets/164324c2-09bc-44fc-9776-a3b34c4ee1fd" />

We didn't test K values greater than 31, so it is important to note that we cannot say that K=31 was the best possible value overall. We should have tested some values higher such as 41 and even 51, but also be careful to not go too high as that could cause underfitting.


<img width="1340" height="742" alt="Screenshot 2026-12-15 at 7 52 16 PM" src="https://github.com/user-attachments/assets/bdb8e31a-2788-4e84-b5e4-8b51e354f6f1" />

