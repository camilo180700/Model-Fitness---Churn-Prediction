# 🏋️ Predicting Customer Churn at a Gym Chain Using ML

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=flat-square&logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-F7931E?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

## 📌 Overview

Customer retention is one of the biggest challenges in the fitness industry.
A client who stops showing up rarely sends a cancellation notice — they simply disappear.

This project analyzes real customer data from **Model Fitness**, a gym chain looking
to build a data-driven retention strategy. Using machine learning and customer segmentation,
we identify **who is likely to leave, why, and what actions can bring them back.**

---

## 🎯 Business Goals

- Predict the probability of churn for each customer in the next month.
- Segment customers into meaningful behavioral groups.
- Identify the key factors that drive cancellations.
- Deliver actionable recommendations to reduce churn and improve loyalty.

---

## 📂 Dataset

The dataset contains anonymized profiles of **4,000 gym members** with 14 columns:

| Feature | Description |
|---|---|
| `Churn` | Target variable — 1 if customer left next month |
| `Lifetime` | Months since the customer first joined |
| `Contract_period` | Contract length (1, 3, 6 or 12 months) |
| `Month_to_end_contract` | Months remaining until contract expires |
| `Avg_class_frequency_current_month` | Average weekly visits this month |
| `Avg_class_frequency_total` | Average weekly visits overall |
| `Avg_additional_charges_total` | Total spending on extra services |
| `Age` | Customer age |
| `Group_visits` | Whether the customer attends group classes |
| `Partner` | Whether the customer works at a partner company |
| `Promo_friends` | Whether the customer joined via a friend referral |
| `Near_Location` | Whether the customer lives/works near the gym |
| `gender` | Customer gender |
| `Phone` | Whether the customer provided a phone number |

---

## 🛠️ Tools & Techniques

| Area | Tools |
|---|---|
| Data manipulation | pandas, numpy |
| Visualization | matplotlib, seaborn |
| Classification | Logistic Regression, Random Forest |
| Clustering | K-Means, Hierarchical Clustering |
| Preprocessing | StandardScaler, train_test_split |

---

## 📊 Project Structure

```
📁 gym-churn-prediction/
│
├── 📓 gym_churn_prediction.ipynb   ← Main notebook
├── 📄 README.md                    ← This file
└── 📁 datasets/
    └── gym_churn_us.csv            ← Source data
```

---

## 🔍 Key Findings

### EDA — What separates churners from loyal customers

The most significant behavioral differences between groups:

| Feature | Retained | Churned | Difference |
|---|---|---|---|
| `Contract_period` | 5.75 months | 1.73 months | -4.02 |
| `Lifetime` | 4.71 months | 0.99 months | -3.72 |
| `Month_to_end_contract` | 5.28 months | 1.66 months | -3.62 |
| `Avg_class_frequency_current_month` | 2.03 visits/week | 1.04 visits/week | -0.99 |
| `gender` | 0.51 | 0.51 | 0.00 |

> `gender` and `Phone` showed zero predictive power and were essentially irrelevant.

A notable multicollinearity finding: `Contract_period` and `Month_to_end_contract`
are correlated at **0.97** — they carry nearly identical information.

---

## 🤖 Model Performance

Both models were trained on an 80/20 split with `random_state=42`.

| Model | Accuracy | Precision | Recall |
|---|---|---|---|
| **Logistic Regression** | **0.92** | **0.87** | **0.78** |
| Random Forest | 0.91 | 0.85 | 0.78 |

**Logistic Regression won** — contrary to expectations, it slightly outperformed
Random Forest across all metrics. This is consistent with the mostly linear
relationships identified during EDA.

> With a Recall of 0.78, the model correctly identifies **78 out of every 100
> customers who will actually churn** — giving the retention team a real
> intervention window.

### Top 5 predictors (Random Forest feature importance)

1. `Lifetime` — 0.28
2. `Avg_class_frequency_current_month` — 0.17
3. `Age` — 0.13
4. `Avg_class_frequency_total` — 0.13
5. `Avg_additional_charges_total` — 0.09

---

## 👥 Customer Segments

K-Means clustering (n=5) revealed five clearly distinct customer personas:

| Cluster | Name | Churn Rate | Profile |
|---|---|---|---|
| 3 | 🔴 Ghost Members | 53% | 0-1 month tenure, 0 visits this month, monthly contract |
| 0 | 🔴 Fading Newcomers | 45% | 1-5 months tenure, low visits, monthly contract |
| 2 | 🟡 Middle Ground | 25% | Average engagement, mixed contracts, recoverable |
| 4 | 🟢 Steady Members | 7% | 6-month contracts, regular visits, stable |
| 1 | 🟢 Loyal Champions | 2% | Annual contracts, highest tenure, most active |

> Churn is not evenly distributed — it is **heavily concentrated in Clusters 3 and 0**,
> both sharing monthly contracts and low visit frequency as their defining traits.

---

## 💡 Retention Recommendations

### 1. First-60-Days Onboarding Program
Target Ghost Members and Fading Newcomers. Customers who survive the first
two months are significantly more likely to stay long-term.

- Assign a personal advisor to every new member during month one.
- Send automated check-ins at day 7, 14, and 30.
- Offer a free group class trial in the first two weeks.

### 2. Incentivize Longer Contracts
The contract period is the sharpest structural dividing line in the data.

- Monthly contracts → 45-53% churn
- 6-month contracts → 7% churn
- Annual contracts → 2% churn

Offer a 15-20% discount for customers who upgrade from monthly to longer plans.

### 3. Real-Time Churn Alert System
Any member who has not visited in 10+ days should trigger an automatic
re-engagement campaign. Use the trained model to score each customer
monthly and prioritize outreach above a 0.5 probability threshold.

### 4. Convert Middle Ground Customers
Cluster 2 sits exactly at the overall average and represents the most
recoverable opportunity. A personalized loyalty reward after month 3
and a targeted group class invitation could shift them toward the loyal segments.

### 5. Replicate the Loyal Champions Profile
With only 2% churn, Cluster 1 is the benchmark. Use their profile to guide
marketing targeting — annual contracts, group classes, and corporate partnerships
are the strongest acquisition channels for long-term members.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/gym-churn-prediction.git
cd gym-churn-prediction

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn scipy

# 3. Open the notebook
jupyter notebook gym_churn_prediction.ipynb
```

---

## 📈 Results Summary

> *The combination of a 92% accurate predictive model and five clearly defined
> customer segments gives Model Fitness the tools to move from reactive
> cancellation management to proactive retention strategy.*





---

*Developed as part of the Data Science program — Sprint 14: Forecasting & Predictions.*
