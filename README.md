# 📊 Telco Customer Churn Analysis

A data analytics project exploring customer churn patterns for a telecommunications company, featuring an interactive Power BI dashboard built on the IBM Telco Customer Churn dataset.

---

## 📁 Project Structure

```
├── Telco-Customer-Churn.xlsx       # Source dataset (7,043 records, 21 features)
├── CustomerChurnDashboard.pbix     # Power BI dashboard file
└── README.md
```

---

## 📌 Project Overview

This project analyzes customer churn behavior to identify key drivers of attrition and support retention strategies. The Power BI dashboard spans two pages:

**Page 1 – Customer Overview**
- Monthly Charges vs. Tenure scatter plot (churn highlighted)
- Churn distribution by gender (Male & Female donut charts)
- Customer count by Online Security status and churn

**Page 2 – Customer Retention & Churn Analysis**
- KPI cards: Total Customers, Churn Customers, Churn Rate, Avg Tenure, Retention Rate
- Churn by Contract Type (bar chart)
- Tenure vs. Churn Trend (line chart)
- Churn by Payment Method (bar chart)
- Interactive slicers: Contract, Internet Service, Payment Method, Senior Citizen

---

## 📂 Dataset

**Source:** [IBM Sample Data – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

| Property | Value |
|---|---|
| File | `Telco-Customer-Churn.xlsx` |
| Rows | 7,043 customers |
| Columns | 21 features |
| Target Variable | `Churn` (Yes / No) |

### Feature Descriptions

| Column | Type | Description |
|---|---|---|
| `customerID` | String | Unique customer identifier |
| `gender` | Categorical | Male / Female |
| `SeniorCitizen` | Binary | 1 if senior citizen, 0 otherwise |
| `Partner` | Categorical | Whether the customer has a partner |
| `Dependents` | Categorical | Whether the customer has dependents |
| `tenure` | Numeric | Months with the company |
| `PhoneService` | Categorical | Phone service subscription |
| `MultipleLines` | Categorical | Multiple phone lines |
| `InternetService` | Categorical | DSL / Fiber optic / No |
| `OnlineSecurity` | Categorical | Online security add-on |
| `OnlineBackup` | Categorical | Online backup add-on |
| `DeviceProtection` | Categorical | Device protection add-on |
| `TechSupport` | Categorical | Tech support add-on |
| `StreamingTV` | Categorical | TV streaming service |
| `StreamingMovies` | Categorical | Movie streaming service |
| `Contract` | Categorical | Month-to-month / One year / Two year |
| `PaperlessBilling` | Categorical | Paperless billing enrollment |
| `PaymentMethod` | Categorical | Electronic check / Mailed check / Bank transfer / Credit card |
| `MonthlyCharges` | Numeric | Monthly billing amount (USD) |
| `TotalCharges` | Numeric | Total billed to date (USD) |
| `Churn` | Categorical | **Target** — Yes / No |

---

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| **Churn Rate** | **26.58%** |
| Retention Rate | 73.42% |
| Average Tenure | 32.42 months |
| Male Churn Rate | ~26.2% |
| Female Churn Rate | ~26.96% |

---

## 🔍 Key Insights

- **Contract type is the strongest churn predictor** — month-to-month customers churn far more than those on 1- or 2-year contracts.
- **Tenure matters** — churn drops sharply after the first few months; long-tenured customers are much more loyal.
- **Online Security reduces churn** — customers without security add-ons churn at a significantly higher rate.
- **Electronic check users churn most** — this payment method has the highest churn count across all payment types.
- **Churn is gender-neutral** — male (26.2%) and female (26.96%) churn rates are nearly identical.

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard creation and interactive visuals |
| Microsoft Excel | Data storage and light preprocessing |
| Python / pandas | Exploratory data analysis (optional) |

---

## 🚀 Getting Started

1. Clone or download this repository.
2. Open `Telco-Customer-Churn.xlsx` to explore the raw data.
3. Open the `.pbix` file in **Power BI Desktop** (free download from [powerbi.microsoft.com](https://powerbi.microsoft.com)).
4. Use the slicers on Page 2 (Contract, Internet Service, Payment Method, Senior Citizen) to filter the dashboard interactively.

---

## 📜 License

This project uses the publicly available IBM Telco Customer Churn dataset. Free to use for educational and non-commercial purposes.
