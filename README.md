# Credit-Card-Customer-Segmentation
# 🎯 Credit Card Customer Segmentation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-green)

## 📌 Project Goal
This project segments active credit card customers into distinct behavioral groups using K-means clustering. By moving beyond descriptive analytics, the goal is to provide actionable, data-driven marketing and product recommendations to maximize customer lifetime value and mitigate default risk.

## 📊 The Data
The dataset used in this project is the **Credit Card Dataset for Clustering**, sourced from [Kaggle](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata). 

It contains the behavioral data of roughly 9,000 active credit card holders over a 6-month period. Features include 18 behavioral variables such as current balance, purchase frequency, cash advance usage, credit limits, and minimum payment patterns.

## 💡 Key Insights: The 4 Customer Clusters
Using K-means clustering (with K=4 determined via the Elbow Method) and Principal Component Analysis (PCA) for visualization, the customer base naturally grouped into four distinct personas:

*   **Cluster 0: The "Transactors"** 
    *   *Behavior:* High purchase frequency, low standing balances. They pay off their balances regularly and use the card primarily for daily, ongoing purchases rather than carrying debt.
*   **Cluster 1: The "Revolvers"** 
    *   *Behavior:* High balances, heavy reliance on cash advances, and low payoff rates. They typically make only the minimum payments, making them highly profitable through interest but a higher risk for default.
*   **Cluster 2: The "VIPs"** 
    *   *Behavior:* Exceptionally high credit limits, massive purchase volumes, and high full-payment rates. These are wealthy or heavy-usage customers who treat the card as a primary financial tool.
*   **Cluster 3: The "Sleepers"** 
    *   *Behavior:* Very low activity across the board. They have low balances, make few purchases, and rarely interact with the card. 


## 🚀 Actionable Business Recommendations
Based on the identified personas, the business should pivot from a one-size-fits-all marketing strategy to the following tailored approaches:

1.  **For Transactors (Increase Volume):** Do not push interest-based products. Instead, target them with points multipliers, cashback offers, and premium card upgrades to increase their transaction volume and generate higher merchant swipe fees.
2.  **For Revolvers (Manage Risk & Debt):** Cross-sell fixed-rate balance transfer options or personal loans. This helps them manage their debt more sustainably while keeping their interest payments within the company ecosystem. Monitor this segment closely for early signs of default.
3.  **For VIPs (Maintain Extreme Loyalty):** Assign dedicated concierge services. Offer luxury travel rewards, airport lounge access, and exclusive partner discounts to ensure they do not churn to a competitor's premium card.
4.  **For Sleepers (Reactivation):** Run aggressive reactivation campaigns. Send targeted, limited-time promotions (e.g., "Spend $100 this month, get $20 statement credit") or temporarily waive annual fees to encourage top-of-wallet behavior.

## 🛠️ Technical Stack
*   **Data Cleaning & Manipulation:** `pandas`, `numpy`
*   **Machine Learning (Clustering):** `scikit-learn` (K-Means, StandardScaler, PCA, Silhouette Score)
*   **Data Visualization:** `matplotlib`, `seaborn`
