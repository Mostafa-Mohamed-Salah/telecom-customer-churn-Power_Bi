# Telecom Customer Churn Analysis & Retention Dashboard

Interactive **4-page Power BI dashboard** analyzing **7,043 telecom customers** (**$21.37M** total revenue) to diagnose a **26.5% churn rate** (**$3.68M** cumulative lost revenue), paired with Python outlier validation (IQR & Z-score) and actionable retention strategies.

**Author:** Mostafa Mohamed Salah  
**Tools:** Microsoft Power BI • DAX • Python (Pandas, NumPy) • Excel

---

## Executive KPIs & Dataset Overview
- **Dataset:** `telecom_cleaned.csv` (7,043 customers, 34 columns)
- **Total Revenue:** $21.37M
- **Churn Rate:** 26.5% (~1,869 churned customers)
- **Cumulative Lost Revenue:** $3.68M
- **Average Monthly Charges (ARPU):** $64.76 overall vs. $74.44 among churned customers

---

## Key Churn Drivers
- **Contract Type:** Month-to-month contracts hit **42.7%** churn (vs. **11.3%** for one-year and **2.8%** for two-year).
- **High-Risk Combination:** **Fiber Optic + Electronic Check** reaches **53.2%** churn.
- **Promotional Offers:** **Offer E** records **52.9%** churn (vs. **6.7%** for Offer A).
- **Support & Security Gap:** Missing Tech Support / Online Security drives churn up to **~49%**.
- **First-Year Exposure:** Over half of churners exit within their first 12 months.

---

## Data Quality & Outlier Validation
- Audited numeric columns using **IQR** and **Z-score (> 3)** in Python (`Pandas`, `NumPy`).
- **True Business Extremes Retained:** High-LTV loyal customers (tenure near 72 months, low churn), heavy GB downloaders (mostly Unlimited Data), and non-unlimited users incurring extra data charges (higher churn) were kept rather than deleted to avoid distorting revenue and retention diagnostics.
- **Zero-Inflated Fields:** `Total Refunds` and `Total Extra Data Charges` were interpreted with behavioral flags rather than relying on IQR alone.

---

## Dashboard Architecture (4 Pages + Cover)

### 1. Executive Overview
- High-level KPIs, monthly revenue vs. churn trend, revenue by service type (Fiber Optic leads at ~$12.4M), contract mix (55.02% month-to-month), and subscriber counts.
![Executive Overview](./images/overview.jpg)

### 2. Customer Intelligence
- Age, gender balance, senior citizen share, referrals, tenure loyalty segments, payment preferences, and acquisition impact.
![Customer Intelligence](./images/customer-intelligence.jpg)

### 3. Churn Analysis
- Churned volume, lost revenue, churn by contract/offer/support/security, and the Internet Service × Payment Method risk heatmap.
![Churn Analysis](./images/churn-analysis.jpg)

### 4. Support & Usage Performance
- Monthly GB usage, Unlimited Data share, streaming vs. non-streaming consumption, VAS adoption gaps, and support impact on refunds.
![Support & Usage Performance](./images/support-usage-performance.jpg)

### Landing Page (Optional Cover)
![Landing Page](./images/landing-page.jpeg)

---

## Actionable Recommendations
1. **First-Year Onboarding:** Target 0–12 month cohorts with structured check-ins and migration paths to annual contracts.
2. **Payment & Billing Friction:** Incentivize switching Fiber Optic + Electronic Check users to auto-pay (`Bank transfer` / `Credit card`).
3. **Offer & VAS Bundling:** Audit **Offer E** terms and cross-sell Tech Support / Online Security to streaming-heavy segments.

---

## Repository Structure
```text
telecom-customer-churn-powerbi/
├── README.md
├── LICENSE
├── telecom_cleaned.csv
├── Telecom Report.pbix
└── images/
    ├── landing-page.jpeg
    ├── overview.jpg
    ├── customer-intelligence.jpg
    ├── churn-analysis.jpg
    └── support-usage-performance.jpg
