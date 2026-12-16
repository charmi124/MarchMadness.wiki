# 1. Overview (Do we need this)
After preparing our datasets and creating the predictor variables, we compared the Better Seed Baseline, Logistic Regression, and K-Nearest Neighbors (KNN) to determine which approach performed best to predict the NCAA tournament winner.

Our evaluation focused on two metrics: test accuracy and brier score. We used these results to compare the models and identify which approach was most effective for our March Madness predictions.

# 2. Model Performance
<img width="1041" height="303" alt="image" src="https://github.com/user-attachments/assets/bb43384b-0ee3-4044-937d-f2a4cb9f2b1e" />

## 2.1 Test Accuracy
The test accuracy results showed that Logistic Regression performed the best, followed by the Better Seed Baseline and KNN.

Logistic Regression achieved an accuracy of 71.86%, outperforming the Better Seed Baseline by 2.10 percentage points. It also performed 4.20 percentage points better than KNN.

The Better Seed Baseline achieved 69.76%, showing that team seeding alone provided a useful starting point for predicting tournament winners. KNN had the lowest accuracy at 67.66%, meaning it did not outperform the baseline.

## 2.2 Brier Score

We used the Brier Score to evaluate how closely each model’s predicted win probabilities matched the actual tournament outcomes. This helped us compare not only which team each model predicted to win, but also how reliable its probability predictions were.

Logistic Regression achieved the lowest Brier Score of 0.2009, compared to 0.2115 for KNN. Since a lower Brier Score indicates better probability predictions, Logistic Regression performed better in this comparison. This supports our test accuracy results and further shows why Logistic Regression was our strongest overall model.
<img width="675" height="418" alt="Screenshot 2026-12-15 at 7 56 30 PM" src="https://github.com/user-attachments/assets/6b49687b-824c-4d2e-8eb6-b65ace62cc87" />


# 3. Which Model Performed Best?

Based on our results, we consider Logistic Regression the best-performing model among the three approaches tested. It achieved 71.86% test accuracy and a Brier Score of 0.2009.

Although none of the models can predict every tournament outcome correctly, Logistic Regression provided the strongest results in our evaluation. We would use it as our preferred model for making March Madness game predictions.

<img width="791" height="498" alt="Screenshot 2026-12-15 at 7 37 34 PM" src="https://github.com/user-attachments/assets/83b50a62-7452-4a7d-8da7-5eba5ce15444" />
