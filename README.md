# Gym Churn Prediction — Machine Learning Project

Predicting which gym customers are likely to cancel their membership using classification models and customer segmentation.

---

## Overview

This project analyzes customer behavior data from a gym chain to understand what drives churn and how to anticipate it. The goal is to go from a reactive approach — waiting for customers to leave — to a proactive one, where at-risk customers are identified before they cancel.

---

## What's inside

- Exploratory data analysis comparing customers who stay vs. those who churn
- Correlation analysis to identify the most influential variables
- Two classification models: Logistic Regression and Random Forest
- K-Means clustering to segment customers into behavioral profiles
- Actionable recommendations based on findings

---

## Results

| Model               | Accuracy | Precision | Recall |
|---------------------|----------|-----------|--------|
| Logistic Regression | 0.92     | 0.87      | 0.78   |
| Random Forest       | 0.91     | 0.88      | 0.75   |

Logistic Regression performed best overall. With a recall of 0.78, the model correctly flags roughly 78% of customers who are going to cancel — before they do.

**Key findings:**
- Contract type is the strongest churn predictor. Monthly contracts → churn rates of 45–53%. Annual contracts → churn drops to 2%.
- The first 60 days are the highest-risk window for new members.
- A drop in visit frequency is the clearest real-time warning signal.

---

## Tech stack

`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn` · `SciPy`

---

## Dataset

`gym_churn_us.csv` — 4,000 customers, 13 features including contract type, visit frequency, tenure, age, and additional charges.

---

## How to run

```bash
git clone https://github.com/your-username/gym-churn-prediction
cd gym-churn-prediction
pip install -r requirements.txt
jupyter notebook Sprint14_Churn_Prediction.ipynb
```
