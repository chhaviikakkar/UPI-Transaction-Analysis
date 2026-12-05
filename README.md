
# UPI Transaction Analysis

An end-to-end data analytics project exploring India's UPI payment ecosystem using **Microsoft SQL Server**. Built on 100,000 simulated transactions across 2024–2025, this project demonstrates data warehousing, advanced SQL analysis, business intelligence, and data-driven decision-making.

## Live Project

**[View Interactive Dashboard](https://chhaviikakkar.github.io/UPI-Transaction-Analysis/)**

![UPI Transaction Analysis Dashboard](images/dashboard.png)

The interactive dashboard includes 14 visualisations covering transaction performance, PSP reliability, customer behaviour, merchant performance, and payment trends.

**Dashboard features:**
- Year, PSP, and transaction-type filters.
- Interactive charts with cross-filtering.
- PSP reliability bubble chart.
- Radar charts for performance comparison.
- Peak transaction hour heatmap.
- Transaction success and failure KPIs.

---

## Project Overview

The project simulates a real-world UPI ecosystem involving customers, banks, bank accounts, Payment Service Providers (PSPs), merchants, and transactions.

A **Bronze–Silver–Gold data warehouse architecture** was developed in SQL Server to transform raw transactional data into structured analytical datasets.

SQL was used to solve 15 business problems, identify performance trends, and generate actionable insights. Python was then used to prepare the dashboard dataset, which powers an interactive web-based dashboard.

## Project Highlights

- Designed a **three-layer data warehouse** using SQL Server.
- Analysed **100,000 simulated UPI transactions** across 2024 and 2025.
- Created and analysed **8 relational datasets** representing the UPI ecosystem.
- Solved **15 business problems** using SQL.
- Built an interactive dashboard featuring **14 visualisations**.
- Applied advanced SQL techniques, including CTEs, window functions, joins, stored procedures, ranking, and aggregations.
- Translated analytical findings into business recommendations.

## Business Objectives

The analysis focuses on answering key business questions:

- What is the overall transaction success and failure rate?
- Which PSPs demonstrate better transaction reliability?
- What are the major reasons behind payment failures?
- How do transaction volumes change over time?
- Which customer segments contribute the highest transaction value?
- Which merchant categories generate the most revenue?
- Which cities contribute the highest merchant transaction value?
- Which PSP is most preferred for merchant payments?

## Dataset Design

The simulated dataset consists of eight relational datasets:

| Dataset | Description |
|---|---|
| Users | Customer demographics and registration details |
| Locations | Standardised city and state mapping |
| Banks | Banking institution information |
| Bank Accounts | Relationships between users and banks |
| PSP | UPI application providers |
| Merchants | Merchant information and categories |
| Failure Reasons | Classification of transaction failures |
| Transactions | Core UPI payment records |

The data was generated and validated using Microsoft Excel, ensuring consistent primary and foreign keys, valid entity relationships, correct P2P and P2M transaction logic, and appropriate failure reason mapping.

## Data Warehouse Architecture

The project follows a layered data warehouse architecture:

```text
UPI Database
│
├── Bronze Layer
│   └── Raw CSV ingestion tables
│
├── Silver Layer
│   └── Data cleaning and transformation
│       ├── Data quality checks
│       ├── Standardisation
│       └── Relationship validation
│
└── Gold Layer
    └── Analytical views
        ├── KPI calculations
        ├── Performance summaries
        └── Business insights
```

The Gold layer serves as the foundation for analytical queries. A flattened, one-row-per-transaction export was prepared using Python (pandas) to power the interactive dashboard.

**SQL concepts demonstrated:**

- INNER JOIN and LEFT JOIN
- Common Table Expressions (CTEs)
- Window Functions (`RANK`, `LAG`, etc.)
- Aggregate Functions (`SUM`, `COUNT`, `AVG`)
- CASE Statements
- GROUP BY and HAVING
- Date Functions
- Ranking and Customer Segmentation
- Stored Procedures
- Business KPI Calculations
- Data Quality Validation

## Key Business Findings

### 1. Transaction Performance

- Achieved an overall **89.94% transaction success rate**.
- **7.08% of transactions failed** (7,076 transactions), while 2.98% remained pending.
- Monthly transaction volume remained relatively stable across 2024 and 2025, averaging approximately 4,000–4,500 transactions.
- **May 2024** recorded the highest monthly volume with 4,468 transactions.
- **February 2025** recorded the lowest monthly volume with 3,791 transactions.
- Average transaction response time was approximately **1.16 seconds**.

### 2. PSP Performance

- **BHIM** processed the highest number of successful transactions.
- **Google Pay** was the most preferred PSP for Person-to-Merchant (P2M) payments.
- **WhatsApp Pay** recorded the fastest average response time.
- PSP failure rates ranged from **6.71% to 7.33%**, indicating relatively similar reliability across providers.

### 3. Customer Behaviour

- Middle-aged adults performed the highest number of UPI transactions.
- Customer segmentation identified:
  - Low Value: 3,783 customers
  - Medium Value: 1,080 customers
  - High Value: 137 customers
- High Value customers represented only **2.74% of the customer base** but contributed approximately **9.6% of successful transaction value**.

### 4. Merchant Performance

- Food & Beverage, Grocery, and Electronics were the highest revenue-generating merchant categories.
- **Royal Sweets** ranked as the top merchant by revenue.
- **Jamshedpur, Mumbai, and Kanpur** recorded the highest merchant transaction values.

### 5. Transaction Reliability

- The leading transaction failure reasons were:
  - UPI Service Unavailable
  - Account Blocked
  - Transaction Declined by Bank
- Approximately **95% of failed transactions occurred on mobile devices**, reflecting the dominant role of mobile-based UPI payments.

## Business Recommendations

Based on the analytical findings, the following actions could improve payment reliability and business performance:

1. **Prioritise service availability:** Investigate UPI Service Unavailable failures by PSP and transaction time to identify operational bottlenecks.
2. **Establish PSP performance monitoring:** Track failure rates against a baseline and investigate significant deviations rather than overemphasising small differences between providers.
3. **Improve failure communication:** Provide clearer error messages and retry guidance for account-related and bank-declined transactions.
4. **Protect high-value merchant segments:** Prioritise payment reliability for Food & Beverage, Grocery, and Electronics merchants in leading transaction cities.
5. **Expand customer engagement:** Focus on increasing transaction activity among Low and Medium Value customers instead of relying primarily on a small high-value segment.

## Data Quality Checks

The project includes validation checks for:

- Primary key uniqueness
- Referential integrity
- Transaction type consistency
- Failure reason mapping
- Null value handling
- Response time categorisation

## Project Limitations

- The dataset is simulated and may not reflect real-world UPI behaviour, including festival-driven demand and actual transaction peaks.
- PSP failure rate differences are relatively small, so provider rankings should be interpreted cautiously.
- Some users do not have linked bank account records, limiting the coverage of bank-level analysis.
- The dashboard represents a static snapshot and does not automatically refresh when the source data changes.


## Future Enhancements

- Publish an additional Tableau Public dashboard.
- Introduce fraud detection and customer churn analysis.
- Develop predictive models for transaction trends and customer segmentation.
- Incorporate real-world transaction data where available.
- Automate dashboard data refreshes.


