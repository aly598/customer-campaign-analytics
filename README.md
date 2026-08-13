# Marketing Campaign Customer Analysis
**Predicting Customer Response to Direct Marketing Campaigns Using Machine Learning**

[![Python](https://img.shields.io/badge/Python-3.x-blue)]()
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)]()
[![scikit--learn](https://img.shields.io/badge/scikit--learn-ML-orange)]()

---

## 📌 Overview

This is the **final project** for the **Digital Hub Data Analysis program**, run in collaboration with **Orange Digital Center**. A retail company runs multiple marketing campaigns but suffers from a low overall response rate (~15%) and a **negative campaign ROI (-45.23%)**. This project builds an end-to-end analytics pipeline — data cleaning, exploratory analysis, predictive modeling, and an interactive dashboard — to identify which customers are most likely to respond, enabling targeted, cost-effective campaigns.

**Dataset:** [Marketing Campaign Data – Customer Personality Analysis](https://www.kaggle.com/datasets/rodsaldanha/arketingcampaign) (Kaggle) — 2,240 customers, 29 original variables.

---

## 🎯 Business Problem

- Current campaign response rate: **14.9%**
- Break-even response rate required: **27.3%**
- Current campaign ROI: **-45.23%**

**Goal:** Build a predictive model to score every customer's likelihood of responding, so marketing spend can be concentrated on the highest-probability segments instead of blasting the full customer base.

---

## 🧹 Data Preparation

| Issue | Resolution |
|---|---|
| 24 missing `Income` values | Imputed with median ($51,373) |
| 1 extreme `Income` outlier (~$666K) | Removed (data entry error) |
| 3 rows with `Year_Birth` < 1920 | Removed |
| Inconsistent `Marital_Status` (Alone, Absurd, YOLO) | Standardized to "Single" |
| Constant columns (`Z_CostContact`, `Z_Revenue`) | Recorded for ROI calc, then dropped |

**Feature engineering:** `Age`, `Total_Spending`, `Total_Purchases`, `Children`, `Family_Size`, `Customer_Tenure_Days`. Categorical variables one-hot encoded to avoid false ordinal relationships. Final dataset: **2,236 customers, 27 ML-ready features.**

---

## 📊 Key Insights

- **Wine** is the top spending category ($680K total), followed by Meat ($373K)
- Income and Total Spending are strongly correlated (**r = 0.789**)
- Customers with no children spend **171% more** on average ($1,105 vs $407)
- **Recency** (days since last purchase) is the most stable predictor — recent buyers are more likely to respond (r = -0.199)
- High-income customers (>$60K) respond at **21.6%** vs **10.9%** for lower income — though the overall correlation is weak (r = 0.161)

![EDA Correlation Heatmap](IMAGE/correlation_heatmap.png)
![Spending by Category](IMAGE/spending_by_category.png)
![Customer Segments](IMAGE/customer_segments.png)

---

## 🤖 Modeling

Four classifiers were trained and compared on a stratified 80/20 split:

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|---|---|---|---|---|---|
| Logistic Regression | 0.8080 | 0.4228 | 0.7761 | 0.5474 | 0.8817 |
| Decision Tree | 0.7835 | 0.3810 | 0.7164 | 0.4974 | 0.7924 |
| Random Forest | 0.8683 | 0.5588 | 0.5672 | 0.5630 | 0.8924 |
| SVM | 0.8393 | 0.4762 | 0.7463 | 0.5814 | 0.8849 |

**Selected model: Logistic Regression** — chosen over the higher-accuracy Random Forest for its interpretability, stable coefficients (Recency = -0.93 across seeds), well-calibrated probabilities, and competitive AUC-ROC (0.8817 vs 0.8924). Accuracy alone is misleading on this ~15% imbalanced target.

**Customer scoring:** All customers were ranked into deciles by predicted probability. The **top decile shows a 69.64% actual response rate — a 4.66x lift** over random targeting.

![ROC Curves](IMAGE/roc_curves.png)
![Feature Importance - Logistic Regression](IMAGE/feature_importance_lr.png)

---

## 📈 Dashboard

An interactive 4-page Power BI dashboard was built to operationalize the findings:

1. **[Overview & KPIs](https://app.powerbi.com/groups/me/reports/33440ee1-f687-4694-8d6b-4bcb170cfbb1/14a4811094dc563a1aa5?experience=power-bi)** — Campaign ROI, response rate, average spending KPIs
2. **Spending Analysis** — Product category breakdown, spending vs. income
3. **Campaign Performance** — Acceptance rates, feature importance, model comparison
4. **Customer Segments** — K-Means clusters, decile lift chart, top-N contact list

> ⚠️ The live report link requires Power BI sign-in / workspace access. For visitors without access (e.g. recruiters browsing GitHub), rely on the screenshots below.

![Dashboard Overview Page](IMAGE/dashboard_overview.png)
![Dashboard Spending Analysis](IMAGE/dashboard_spending_analysis.png)
![Dashboard Campaign Performance](IMAGE/dashboard_campaign_performance.png)
![Dashboard Customer Segments](IMAGE/dashboard_customer_segments.png)

---

## 💡 Business Recommendations

1. **Deploy model-based targeting** — score all customers, contact only the top 3–4 deciles
2. **Time campaigns by Recency** — trigger outreach within 30 days of last purchase
3. **Wine-focused promotions** — highest-spending category, correlates with response
4. **Family-tiered offers** — customers with children need a different strategy
5. **Track ROI continuously** using `(Revenue × Response Rate − Cost) / Cost`

---

## 🗂️ Repository Structure

```
├── data/
│   └── AlyEldowaik_Final_Cleaned_Dataset.xlsx
│   └── AlyEldowaik_Final_scored_customers.csv
├── notebooks/
│   └── AlyEldowaik_Final_Notebook.ipynb
│   └── AlyEldowaik_Final_Notebook_Colab.ipynb
├── dashboard/
│   └── AlyEldowaik_Final_Dashboard.pbix
├── docs/
│   └── Dataset_Description.pdf
│   └── Project_Report.pdf
├── IMAGE/
│   └── (all screenshots — see Screenshot Strategy)
├── .gitignore
└── README.md
```

---

## 🛠️ Tools & Tech Stack

`Python` · `Pandas` · `Scikit-learn` · `Matplotlib` / `Seaborn` · `Jupyter / Google Colab` · `Power BI` · `AI-assisted analysis (ChatGPT / Gemini)`

---

## 👤 Author

**Aly Eldeen**
Digital Hub × Orange Digital Center – Data Analysis Program | July 2026
