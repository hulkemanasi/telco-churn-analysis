# Real-World Dataset Analysis: Telco Customer Churn (Task 3)

Data Analyst Internship – Yuva Intern | Manasi Laxmikant Hulke

Analysis of the IBM Telco Customer Churn dataset (7,043 customers, 21 columns) to find out which customers leave and why.

## Contents
- `telco_churn_analysis.ipynb` – full analysis with outputs
- `data/Telco-Customer-Churn.csv` – original dataset (source: IBM/telco-customer-churn-on-icp4d)
- `outputs/` – cleaned data, churn-rate tables and 7 charts

## Workflow
1. Dataset selection and business context
2. Exploration: structure, data types, missing values, duplicates, distributions
3. Cleaning: fixed TotalCharges type, handled 11 blanks, unified inconsistent categories, IQR outlier check, feature engineering
4. EDA: churn rates by segment, correlations, chi-square and t-tests
5. Visualisations: bar charts, line chart, histograms, box plot, scatter plot, heatmap
6. Insights and recommendations

## Key findings
- Overall churn: **26.5%**, costing about **30.5%** of monthly revenue
- Month-to-month contracts churn at **42.7%** vs **2.8%** for two-year contracts
- First-year customers churn at **47.4%**
- Fiber-optic (41.9%) and electronic-check (45.3%) customers churn most
- High-risk segment (month-to-month + fiber + tenure ≤ 12 months): **70.2%** churn

## Run
```bash
pip install -r requirements.txt
jupyter notebook telco_churn_analysis.ipynb
```
