# Bank Customer Churn Analysis

> **Which customers are likely to leave, and what retention action fits each segment?**

An end-to-end data analysis project on 10,000 bank customers: data cleaning, feature creation, churn analysis in Python (Google Colab), and an interactive Power BI dashboard with segment-wise retention recommendations.

---

## Dashboard Preview

| Cover | Overview | Churn Drivers | Segments & Actions |
|---|---|---|---|
| ![Cover](Cover.png) | ![Overview_Dash](Overview_Dash.png) | ![Churn rate_Dash](Churn_rate_Dash.png) | ![Segment_Dash](Segment_Dash.png) |


---

## Business Problem

About **20% of customers leave the bank**, and the bank cannot tell who is at risk or what to do about it. This project finds the main drivers of churn, groups customers into segments, and recommends a retention action for each segment.

Full requirements are in the [BRD for Churn Analysis](BRD%20for%20Churn%20Analysis.pdf).

## Objectives

1. Find the main factors that drive churn.
2. Identify and segment high-risk customers.
3. Recommend a retention action for each segment.

## Dataset

- **File:** `Churn_Modelling.csv`
- **Size:** 10,000 customers, 14 columns
- **Target:** `Exited` (1 = left, 0 = stayed)
- **Quality:** no missing values and no duplicate rows

## Tools

- **Python:** Pandas, NumPy, Matplotlib
- **Google Colab:** notebook environment
- **Power BI:** 4-page dashboard (DAX measures, slicers, navigation)

## Approach

1. **Data cleaning:** checked shape, types, missing values, duplicates and outliers. Dropped `RowNumber` and `Surname`; kept `CustomerId` as an identifier only.
2. **Column creation:** created `Age_Group`, `Balance_Status`, `Balance_Band`, `Product_Group`, `Credit_Score_Band`, `Tenure_Group`, `Salary_Band`, `Churn_Label`, `Active_Label` and `Customer_Segment`.
3. **Analysis:** churn rate by each variable, segment profile, and value at risk (balance held by churned customers).
4. **Visualization:** charts in Colab, then a Power BI dashboard.
5. **Recommendations:** a retention action for each segment.

## Key Findings

**Overall churn rate: 20.37%** (2,037 of 10,000 customers). Balance held by churned customers: **185.59M**, about 24% of the total balance.

| Factor | Finding |
|---|---|
| **Age** | Churn peaks at **51-60 (56.21%)**, then falls at 60+ (24.78%). Ages 18-30 churn at only 7.52%. |
| **Number of products** | **3-4 products: 85.89%**, 1 product: 27.71%, **2 products: 7.58%** (lowest). |
| **Activity** | Inactive members churn at **26.85%** vs 14.27% for active members. |
| **Geography** | **Germany: 32.44%**, about double France (16.15%) and Spain (16.67%). |
| **Gender** | Female **25.07%** vs male 16.46%. |
| **Balance** | Customers with a balance churn at 24.08% vs 13.82% with zero balance. No German customer has a zero balance, so this gap is partly a Germany effect. |
| **No clear effect** | Credit score, tenure and salary bands all sit near the overall average. |

## Customer Segments and Retention Actions

Segments are rule-based and applied in priority order, so each customer lands in exactly one segment.

| Priority | Segment | Rule | Customers | Churn rate | Balance at risk | Retention action |
|---|---|---|---|---|---|---|
| 1 | **B: Senior inactive** | Age 45+ and inactive | 922 | 64.32% | 53.1M | Personal call from a relationship manager, loyalty offer, re-engagement push |
| 2 | **C: Germany with balance** | Germany with balance above 0 | 2,073 | 22.29% | 55.5M | Review German pricing and savings rates against competitors, balance-linked reward |
| 3 | **A: Multi-product** | 3-4 products | 326 | 85.89% | 24.5M | Investigate why they leave (fees, service), assign a dedicated contact |
| 4 | **E: Young inactive** | Under 45 and inactive | 2,867 | 11.58% | 25.4M | Low-cost automated campaigns: app notifications, cashback, second-product offer |
| 5 | **D: Senior active** | Age 45+ and active | 956 | 19.25% | 13.2M | Light-touch loyalty: milestone rewards, retirement product nudges |
| 6 | **F: Everyone else** | None of the above | 2,856 | 6.51% | 13.9M | No special action |

Segments **C** and **B** together hold the most churned balance, so they come first in the priority order.

## Limitations

- **Single snapshot:** there are no dates, so trends and early-warning signals cannot be studied.
- **No cost data:** offer cost and customer lifetime value are not available, so retention ROI is not calculated.
- **Small group:** the 3-4 product group has only 326 customers, and its very high churn rate should be treated as something to investigate, not a proven cause.
- **Association, not causation:** the analysis shows which groups churn more, not why.
- **Germany:** no German customer has a zero balance. The reason is unknown (it could be a bank policy or a quirk of the dataset).

## Project Structure

```
├── README.md
├── BRD.md
├── data/
│   └── Churn_Modelling.csv
├── notebook/
│   └── churn_analysis.ipynb
├── dashboard/
│   └── churn_dashboard.pbix
└── images/
    ├── Cover.png
    ├── Overview_Dash.png
    ├── Churn_rate_Dash.png
    └── Segment_Dash.png
```

## How to Use

1. Open the notebook in Google Colab and upload `Churn_Modelling.csv`.
2. Run the cells in order to reproduce the cleaning, columns and analysis.
3. Open the `.pbix` file in Power BI Desktop to explore the dashboard.

## Use of AI

I used an AI assistant (Claude) as a helper to fix errors in my code and to understand banking and churn concepts. The analysis, dashboard, findings and recommendations are my own work.

## Author

**Hrutik Hiwase**
