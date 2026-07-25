# 📊 Bank Customer Churn & Retention Analytics | Power BI Case Study

## 📌 Executive Summary & Business Context
Customer retention is a cornerstone of retail banking profitability. According to widely cited industry benchmarks, acquiring a new customer can cost up to 5 times more than retaining an existing one. 

This Power BI case study evaluates a dataset of **10,000 banking clients** to diagnose the core drivers behind customer attrition (churn), measure portfolio capital loss, and deliver actionable, data-backed retention strategies for leadership.

---

## 🖼️ Dashboard Preview & Visual Proof

### Page 1: Executive Overview
<img width="1300" height="712" alt="page1_executive_overview" src="https://github.com/user-attachments/assets/ead52c3c-f58e-49c2-a7cc-8f9cf006cb8d" />


### Page 2: Demographics & Activity Segmentation
<img width="1301" height="708" alt="page2_demographics_segmentation" src="https://github.com/user-attachments/assets/27d10ba4-5acc-4f5a-bd00-651c942a0ac8" />


### Page 3: Financial Risk & Portfolio Behavior
<img width="1303" height="702" alt="page3_financial_risk_behavior" src="https://github.com/user-attachments/assets/f0f00dc1-7c33-46c9-99d8-a2158dfbca6a" />


---

## 🛠️ Data Architecture & Technical Approach
* **Dataset:** 10,000 Bank Customer Records (Kaggle Repository).
* **Data Structure:** Single denormalized analytical table with custom Power Query data transformations, engineered conditional columns, and explicit DAX measures.
* **ETL & Data Transformation (Power Query):**
  * Cleaned raw fields and engineered conditional demographic bins (`Age Groups`, `Credit Ratings`, `Balance Categories`).
* **Data Modeling & Calculation Engine (DAX):**
  * Built accurate, group-level analytical measures (`Total Customers`, `Churn Rate`, `Retention Rate`, `Avg Balance`, `Churned Capital`).
  * Converted raw boolean flags into explicit business attributes (`Credit Card Status`, `Activity Status`).

---

## 🔑 Key Findings & Business Insights

### 1. Severe Product Over-Saturation (3–4 Products)
* **Data Validation Note:** In-depth verification confirms that **100% of customers holding 4 products** (60/60) and **~82.7% of customers holding 3 products** have churned.
* **Business Takeaway:** Aggressive cross-selling without proper onboarding creates severe friction, driving multi-product customers away immediately.

### 2. High-Risk Demographics (Ages 50–59 & Germany)
* Customers in the **50–59 age bracket** show the highest churn rate (~50%), whereas younger customers (`<30`) demonstrate strong brand loyalty.
* Geographically, clients based in **Germany** churn at double the rate of clients in France or Spain.

### 3. Capital Leakage & Inactivity Factor
* Inactive members (`Inactive`) churn at nearly **2x the rate** of active members.
* High-balance accounts leaving the bank account for significant financial drain (`Churned Capital`), disproving the myth that churn is isolated to low- or zero-balance accounts.

### 4. Statistically Insignificant Driver: Credit Card Ownership (Null Hypothesis)
* **Data Insight:** Clients with a credit card churn at **20.8%**, compared to **20.2%** for those without one.
* **Strategic Takeaway:** Holding a credit card has **virtually zero impact** on retention. The bank should avoid allocating marketing budgets to credit card promotions as a primary retention lever.

---

## 💡 Strategic Business Recommendations

1. **Overhaul Cross-Selling & Product Bundling:**
   * Re-evaluate the feature set and fee structure for clients holding 3+ financial products. Transition from aggressive sales quotas to customer satisfaction and adoption metrics.
2. **Targeted High-Value Retention (50+ Age Bracket):**
   * Develop tailored wealth management services, high-yield deposit options, and dedicated support for older, high-net-worth account holders.
3. **Automated Re-activation Workflows:**
   * Implement automated engagement campaigns (cashback incentives, personalized perks) for accounts flagging over 90 days of inactivity.

---

## ⚠️ Limitations & Next Steps

### Limitations
* **Static Snapshot:** The dataset represents a point-in-time historical snapshot without longitudinal date dimensions (no time-series churn trends over specific months/years).
* **Unobserved Variables:** Customer satisfaction (CSAT) scores, transaction history frequency, and customer support ticket logs were not available in this dataset.

### Next Steps
* **Predictive Analytics Integration:** Build a Machine Learning pipeline (Logistic Regression / XGBoost in Python) to calculate individual customer **Churn Probability Scores** and write them back to Power BI.
* **A/B Testing Framework:** Design a pilot retention offer campaign targeting the 50–59 age bracket to measure retention lift.

---

## 📁 Repository Structure

```text
bank-customer-churn-powerbi/
│
├── Data/
│   └── Churn_Modelling.csv         # Raw Dataset from Kaggle
│
├── Dashboards/
│   └── Bank_Churn_Analysis.pbix    # Power BI Source File
│
├── Screenshots/
│   ├── page1_executive_overview.png
│   ├── page2_demographics_segmentation.png
│   └── page3_financial_risk_behavior.png
│
└── README.md                       # Business Case Study & Documentation# bank-customer-churn-powerbi
