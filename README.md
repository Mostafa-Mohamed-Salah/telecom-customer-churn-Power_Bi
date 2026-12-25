# Telecom Customer Churn Analysis & Retention Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-blueviolet?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

An end-to-end Business Intelligence project analyzing **7,043 telecom customers** and **$21.37M in total revenue** to diagnose the root causes behind a **26.5% churn rate** ($3.68M in cumulative lost revenue). The findings are delivered through an interactive **4-page Power BI dashboard** designed with a custom WE Telecom Egypt dark-purple visual theme.

---

## Dashboard Snapshots

### Landing Page
![Landing Page](images/landing-page.jpeg)

### 1. Executive Overview
![Executive Overview](images/overview.jpg)

### 2. Customer Intelligence
![Customer Intelligence](images/customer-intelligence.jpg)

### 3. Churn Analysis
![Churn Analysis](images/churn-analysis.jpg)

### 4. Support & Usage Performance
![Support & Usage Performance](images/support-usage-performance.jpg)

---

## Project Objectives
* **Quantify Revenue at Risk:** Track subscriber health, ARPU, and cumulative revenue loss caused by churn.
* **Identify Churn Drivers:** Uncover which contracts, internet services, payment methods, and promotional offers correlate with the highest attrition.
* **Audit Data Quality:** Validate extreme values and outliers using statistical methods (IQR & Z-score) to distinguish true behavioral segments from data errors.
* **Deliver Actionable Recommendations:** Translate insights into targeted retention strategies for high-risk cohorts.

---

## Dashboard Architecture (4 Interactive Pages)

1. **Executive Overview**
   * High-level KPIs: **7.04K** Subscribers | **$21.37M** Total Revenue | **26.5%** Churn Rate | **$64.76** ARPU.
   * Tracks *Monthly Revenue vs. Churn Trend* across tenure bands, *Revenue Breakdown by Service Type*, *Contract Mix*, and *Internet Service Distribution*.

2. **Customer Intelligence**
   * Profile metrics: **46.51** Avg Age | **16.21%** Senior Citizens | **45.75%** Referred Customers | **30.0%** Dependents.
   * Explores *Gender Balance*, *Tenure Loyalty Segments*, *Payment & Billing Preferences*, and *Referral Impact on Acquisition*.

3. **Churn Analysis**
   * Loss KPIs: **1,869 (~2K)** Churned Customers | **26.5%** Churn Rate | **$3.68M** Lost Revenue | **$74.44** Avg Monthly Charge (Churned).
   * Deep-dives into *Churn Rate by Contract Type*, *Tech Support & Online Security Impact*, *Offer Type Performance*, and an *Internet × Payment Method Risk Matrix Heatmap*.

4. **Support & Usage Performance**
   * Usage KPIs: **20.52 GB** Avg Monthly Download | **67.4%** Unlimited Data Users | **29.02%** Premium Tech Support | **$22.96** Avg Long Distance Charges.
   * Analyzes *Entertainment Streaming vs. Data Usage*, *Value-Added Services (VAS) Adoption Rates*, *Extra Data Charges*, and *Tech Support vs. Refunds Impact*.

---

## Key Findings & Insights

| Churn Driver | Highest Risk Segment | Churn Rate | Benchmark / Comparison |
| :--- | :--- | :---: | :--- |
| **Contract Type** | Month-to-month | **42.7%** | vs. **2.8%** on Two-year contracts |
| **Service × Payment** | Fiber Optic + Electronic Check | **53.2%** | vs. **15.2%** on Credit Card (auto) |
| **Promotional Offer** | Offer E | **52.9%** | vs. **6.7%** on Offer A |
| **Tech Support & Security** | No Tech Support / No Security | **~49.0%** | Significantly reduced with bundled support |
| **Tenure (First Year)** | 0–12 Months | **47.4%** | **55.5%** of all churners left in year one |

* **Leavers Pay More:** Churned customers had an average monthly charge of **$74.44** compared to **$61.27** for retained customers (**+21.5%** higher).
* **Revenue Core vs. Risk:** **Fiber Optic** generates the largest revenue share (**$12.4M**) and highest data consumption/extra charges (**26.4K**), making it both the growth engine and the primary churn hotspot.
* **Cross-Sell Gap:** Entertainment add-ons lead adoption (`Streaming Movies`: **38.79%**, `Streaming TV`: **38.44%**), while protection services lag behind (`Tech Support`: **29.02%**, `Online Security`: **28.67%**).

---

## Data Quality & Outlier Validation
A statistical audit (`IQR` and `Z-score > 3`) was conducted on `telecom_cleaned.csv` (7,043 rows × 34 columns):
* **No IQR Outliers** in core fields: `Tenure`, `Monthly Charges`, `Total Charges`, `Age`, and `Avg Monthly Long Distance Charges`.
* **Valid Behavioral Extremes Retained:**
  * `Total Revenue` (21 IQR outliers): Loyal, long-tenure customers (~71.8 months avg) mostly on 2-year contracts with only **4.8% churn**.
  * `Avg Monthly GB Download` (362 IQR outliers): Heavy data users (75.2 GB/mo avg; **85.4%** on Unlimited Data).
  * `Total Extra Data Charges` (728 IQR outliers): **100%** of these users are outside Unlimited Data plans and exhibit a higher churn rate (**32.8%** vs. **25.8%**).
  * `Total Refunds` & `Number of Referrals`: Zero-inflated / loyalty-driven distributions kept intact to preserve true business KPIs.

---

## Strategic Recommendations
1. **Migrate Month-to-Month Contracts:** Offer targeted incentives to convert flexible monthly users (55% of base) into 1-year or 2-year plans.
2. **Promote Auto-Pay Adoption:** Encourage Electronic Check users to switch to automatic Bank Transfer or Credit Card billing to cut friction.
3. **Bundle First-Year Tech Support:** Protect new subscribers (0–12 months) by bundling `Tech Support` and `Online Security` early in their lifecycle.
4. **Audit Offer E & Fiber Experience:** Review the pricing, onboarding, and service quality for Offer E and Fiber Optic customers.

---

## Tools & Technologies
* **Microsoft Power BI Desktop:** Interactive dashboard design, data modeling, and visual storytelling.
* **DAX:** Custom KPI measures, churn rates, and dynamic segmentation.
* **Python (Pandas, NumPy):** Exploratory Data Analysis (EDA), skewness, and IQR/Z-score outlier validation.
* **Microsoft Excel:** Initial data inspection and tabular verification.

---

## Repository Structure
```text
├── data/
│   └── telecom_cleaned.csv       # Cleaned dataset (7,043 customers, 34 columns)
├── dashboard/
│   └── churn_analysis.pbip       # Power BI Project file
├── images/
│   ├── landing-page.jpeg
│   ├── overview.jpg
│   ├── customer-intelligence.jpg
│   ├── churn-analysis.jpg
│   └── support-usage-performance.jpg
├── README.md                     # Project documentation
└── LICENSE                       # MIT License
```

---

## License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.