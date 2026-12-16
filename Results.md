# 1. Overview
After preparing our datasets and creating the predictor variables, we compared the Better Seed Baseline, Logistic Regression, and K-Nearest Neighbors (KNN) to determine which approach performed best to predict the NCAA tournament winner using 334 NCAA tournament games from 2021-2025.

Our evaluation focused on two metrics: test accuracy and brier score. We used these results to compare the models and identify which approach was most effective for our March Madness predictions.

# 2. Model Performance
<img width="1041" height="303" alt="image" src="https://github.com/user-attachments/assets/bb43384b-0ee3-4044-937d-f2a4cb9f2b1e" />

## 2.1 Test Accuracy

Accuracy measured the percentage of games where the model correctly predicted the winner. It could be calculated by Correct Predictions/Total Games * 100


Model | Test Accuracy | Correct Predictions
-- | -- | --
Logistic Regression | 71.86% | 240/334
KNN (K = 31) | 67.66% | 226/334
Better-Seed Baseline | 69.76% | 233/334

The test accuracy results showed that Logistic Regression performed the best, followed by the Better Seed Baseline and KNN.

Logistic Regression achieved an accuracy of 71.86% (correctly predicting 240/334 games), outperforming the Better Seed Baseline by 2.10 percentage points. It also performed 4.20 percentage points better than KNN.

The Better Seed Baseline achieved 69.76% (correctly predicting 226/334 games), showing that team seeding alone provided a useful starting point for predicting tournament winners. This also performed better than KNN, showing that the tournament seed rankings itself is useful for predicting winners.

KNN had the lowest accuracy at 67.66% (correctly predicting 233/334 games), meaning it did not outperform the baseline.


<img width="791" height="498" alt="Screenshot 2026-12-15 at 7 37 34 PM" src="https://github.com/user-attachments/assets/83b50a62-7452-4a7d-8da7-5eba5ce15444" />

## 2.2 Brier Score
The Brier score measured how accurate the model's predicted probabilities were in relation to whether it correctly predicted the winner. Though this wasn't necessary for our project, the brier score was useful in seeing how reliable its probability predictions were and which team each model predicted to win.

Logistic Regression achieved the lowest Brier Score of 0.2009, compared to 0.2115 for KNN. 

Since a lower Brier Score indicates better probability predictions, Logistic Regression performed better in this comparison. This supports our test accuracy results and further shows why Logistic Regression was our strongest overall model.

<img width="675" height="418" alt="Screenshot 2026-12-15 at 7 56 30 PM" src="https://github.com/user-attachments/assets/6b49687b-824c-4d2e-8eb6-b65ace62cc87" />


# 3. Which Model Performed Best?

Based on our results, we consider **Logistic Regression** the best-performing model among the three approaches tested. It achieved 71.86% test accuracy and a brier score of 0.2009.

Although none of the models can predict every tournament outcome correctly, **Logistic Regression** provided the strongest results in our evaluation. We would use it as our preferred model for making March Madness game predictions.