# Retail Customer Intelligence & Business Analytics

### An End-to-End Data Analytics Project Using SQL, Python & Power BI


## 1. Project Overview

This project focuses on transforming over **1 million raw retail transaction records** into actionable customer and business insights using SQL, Python, and Power BI.

The project simulates a real-world analytics engagement for a fictional UK-based e-commerce gifting and home decor retailer, with the objective of understanding customer purchasing behaviour, identifying high-value customers, detecting potential churn, and supporting data-driven retention strategies.

The complete analytical workflow involves importing and cleaning raw transactional data using SQL Server, performing exploratory data analysis and RFM-based customer segmentation using Python, and developing an interactive Power BI dashboard to communicate business performance and customer insights.

Rather than focusing only on sales reporting, the project emphasises understanding **who the customers are, how they behave, how much value they generate, and what actions the business can take to improve retention and revenue.**

## 2. Business Problem

The business generates a large volume of transactional data but lacks a structured understanding of customer value and purchasing behaviour.

Management faces several challenges:

- No systematic identification of high-value and loyal customers.
- Limited visibility into customers who have reduced or stopped purchasing.
- Difficulty understanding customer contribution to overall revenue.
- Lack of structured customer segmentation for targeted marketing.
- Limited visibility into customer retention and purchasing trends across time and geographic markets.

The objective is to convert raw transaction-level data into meaningful customer-level intelligence and provide recommendations that support better business decisions.

## 3. Business Questions

The analysis aims to answer the following questions:

1. Who are the most valuable customers, and how much revenue do they contribute?
2. Which customers purchase frequently and demonstrate consistent engagement?
3. Which previously valuable customers have become inactive?
4. What percentage of the customer base is classified as churned?
5. How does revenue and customer value vary across customer segments?
6. How do customer purchasing patterns change across months, quarters, and years?
7. Which geographic markets contribute most to business revenue?
8. What retention and engagement strategies should be implemented for different customer segments?

## 4. Dataset

**Dataset:** Online Retail II

**Source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains anonymised transactional records from a UK-based, non-store online retailer selling giftware and household products.

### Dataset Details

| Attribute | Description |
|---|---|
| Raw records | 1,067,371 |
| Time period | December 2009 – December 2011 |
| Source files | Two Excel sheets / yearly datasets |
| Data type | Transaction-level retail data |
| Business domain | E-commerce / Retail |
| Unique customers | 5,881 customers in the RFM analysis |

### Dataset Columns

| Column | Description |
|---|---|
| Invoice | Invoice or transaction identifier |
| StockCode | Unique product identifier |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Transaction date and time |
| Price | Unit price of the product |
| Customer ID | Unique customer identifier |
| Country | Customer's country |

### Important Data Characteristics

The raw dataset contains several data-quality challenges:

- Mixed date formats across source files.
- Missing customer identifiers.
- Missing product descriptions.
- Duplicate transaction records.
- Negative and zero quantities, including potential returns and adjustments.
- Data types requiring conversion before analysis.

These issues are addressed as part of the SQL data preparation pipeline.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Data import, cleaning, deduplication and exploratory querying |
| SSMS | SQL development and database management |
| Python | Data analysis and customer segmentation |
| Pandas | Data manipulation and aggregation |
| Jupyter Notebook | Interactive Python analysis |
| Power BI Desktop | Interactive business intelligence dashboards |
| DAX | Business metrics and dashboard calculations |
| Excel | Intermediate data exchange and dashboard input |

## 6. Project Workflow

The project follows a structured end-to-end data analytics workflow.

### Step 1: Business Requirements and Problem Definition

Defined the business problem, analytical objectives, key business questions, customer metrics, and expected outcomes before beginning the technical implementation.

### Step 2: SQL Data Import and Cleaning

Imported both source datasets into SQL Server and combined them into a unified transaction table.

Key operations:

- Created a dedicated SQL database.
- Imported both raw datasets.
- Combined the source tables using `UNION ALL`.
- Converted inconsistent date formats using `TRY_CONVERT()` and `COALESCE()`.
- Converted price values into appropriate decimal data types.
- Identified missing values and invalid records.
- Investigated non-positive transaction quantities.
- Identified exact duplicate transaction records.
- Removed duplicate records using `ROW_NUMBER()` and CTEs.
- Validated row counts and data quality after cleaning.

**Output:** A unified, cleaned transaction table named `RetailCleaned`.

### Step 3: Python Data Preparation and Exploratory Analysis

Loaded the cleaned SQL output into Python using Pandas.

Performed:

- Dataset inspection and structural analysis.
- Data type conversion.
- Missing customer identifier handling.
- Filtering of non-positive quantities for customer analysis.
- Transaction revenue calculation.
- Customer-level aggregation.
- Preparation of analytical variables for RFM analysis.

### Step 4: RFM Analysis

Implemented RFM analysis to evaluate customer purchasing behaviour.

RFM stands for:

**Recency (R):** Number of days since the customer's latest purchase.

**Frequency (F):** Number of distinct invoices or orders placed by the customer.

**Monetary (M):** Total transaction value generated by the customer.

The metrics are calculated at the customer level using Pandas `groupby()` and aggregation functions.

### Step 5: RFM Scoring

Applied quantile-based scoring using `pandas.qcut()` to assign customers scores from 1 to 5 across all three dimensions.

| Metric | Scoring Logic |
|---|---|
| Recency | Lower Recency receives a higher score |
| Frequency | Higher Frequency receives a higher score |
| Monetary | Higher Monetary value receives a higher score |

This transforms different numerical scales into comparable customer behaviour scores.

### Step 6: Customer Segmentation

Developed rule-based segmentation logic using RFM scores to classify customers into six business segments.

| Segment | Description | Business Strategy |
|---|---|---|
| Champions | Recent, frequent and high-spending customers | Loyalty rewards, exclusive offers and referrals |
| Loyal | Customers demonstrating consistent purchasing behaviour | Membership programmes and repeat purchase incentives |
| At Risk | Previously active customers with declining recent engagement | Targeted reactivation campaigns |
| New | Recently acquired customers with limited purchase history | Onboarding and second-purchase incentives |
| Needs Attention | Customers with moderate engagement and low frequency | Personalised engagement campaigns |
| Lost | Customers with weak or inactive purchasing behaviour | Selective win-back campaigns |

### Step 7: Churn Analysis

Implemented a rule-based customer inactivity flag using a 90-day threshold.

A customer is classified as churned if their last purchase occurred more than 90 days before the selected snapshot date.

**Churn Definition:**

`IsChurned = Recency > 90`

This approach helps identify inactive customers and quantify customer retention risk.

### Step 8: Final Analytical Dataset

Merged the customer-level RFM metrics and segmentation results back into the transaction-level dataset.

Additional analytical columns:

- InvoiceMonth
- Revenue
- Recency
- Frequency
- Monetary
- R_Score
- F_Score
- M_Score
- Segment
- IsChurned

The final dataset is exported to Excel for downstream Power BI analysis.

## 7. Key Findings

The analysis identifies substantial differences in customer value and purchasing behaviour across segments.

### Customer Segmentation Results

| Customer Segment | Customers | Customer Share | Revenue Share |
|---|---:|---:|---:|
| Champions | 1,291 | 21.95% | 68.13% |
| Loyal | 1,416 | 24.08% | 15.55% |
| At Risk | 821 | 13.96% | 9.13% |
| New | 442 | 7.52% | 2.26% |
| Needs Attention | 387 | 6.58% | 1.18% |
| Lost | 1,524 | 25.91% | 3.76% |
| **Total** | **5,881** | **100%** | **100%** |

### Key Business Insights

**1. High Revenue Concentration**

Champions represent approximately 22% of customers but contribute approximately 68% of total customer monetary value.

This indicates a significant concentration of revenue among a relatively small group of customers.

**2. Significant Customer Inactivity**

Approximately 50.86% of analysed customers are classified as churned based on the 90-day inactivity threshold.

This highlights the importance of customer retention and reactivation strategies.

**3. Large Lost Customer Segment**

Approximately 26% of customers belong to the Lost segment, but they contribute less than 4% of total customer monetary value.

This suggests that reactivation campaigns should be prioritised based on potential customer value rather than targeting every inactive customer equally.

**4. Opportunity to Develop Loyal Customers**

Loyal customers contribute approximately 15.55% of total monetary value.

Targeted loyalty programmes and repeat purchase incentives could help increase their engagement and spending.

**5. Customer Acquisition and Engagement**

New customers represent an opportunity to improve customer lifetime engagement by encouraging second purchases and building repeat purchasing habits.

## 8. Business Recommendations

Based on the customer segmentation results, the following strategies can be considered:

| Segment | Recommended Action |
|---|---|
| Champions | VIP rewards, referral programmes and exclusive product access |
| Loyal | Loyalty memberships, bundles and repeat purchase incentives |
| At Risk | Personalised offers and customer reactivation campaigns |
| New | Welcome campaigns and second-purchase discounts |
| Needs Attention | Targeted recommendations and engagement incentives |
| Lost | Selective win-back campaigns based on historical customer value |

The objective is to allocate marketing resources more effectively, protect high-value customers, improve repeat purchases, and reduce customer inactivity.

## 9. Power BI Dashboard

The final stage of the project involves developing a multi-page interactive Power BI report.

### Page 1: Home

- Project overview and navigation.
- Business objective.
- RFM terminology and metric definitions.
- Churn definition and analytical glossary.

### Page 2: Business Overview

Provides an executive-level view of retail performance.

Key components:

- Total customers.
- Total revenue.
- Customer churn percentage.
- Average customer value.
- Revenue and customer trend analysis.
- Customer segment distribution.
- Monthly, quarterly and yearly performance.
- Country-level analysis.
- Revenue and customer view toggles.

Interactive filters include month, quarter, year, country, customer segment and churn status.

### Page 3: RFM Analysis

Focuses on detailed customer segmentation and behaviour.

Key components:

- Customer count by segment.
- Revenue contribution by segment.
- Average RFM scores.
- Average customer value by segment.
- Customer churn analysis.
- Segment performance comparison.

The dashboard is designed to help management understand customer value, identify retention risks, and support targeted business decisions.

## 10. Repository Structure

```text
retail-customer-intelligence-analytics/
│
├── README.md
│
├── 01_sql/
│   ├── SQLQueries.sql
│   └── SQL_Analysis_Queries.sql
│
├── 02_python/
│   └── RFM_Analysis.ipynb
│
├── 03_powerbi/
│   └── Retail_Customer_Analytics.pbix
│
├── 04_dataset/
│   ├── dataset_source.txt
│   └── data_dictionary.md
│
└── 05_documentation/
    └── Business_Requirements_Document.md
```

## 11. How to Reproduce the Project

### Prerequisites

- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).
- Python 3.x.
- Jupyter Notebook or Google Colab.
- Required Python libraries: Pandas, NumPy and OpenPyXL.
- Power BI Desktop.

### Execution Steps

**Step 1: Download the Dataset**

Download Online Retail II from the UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/502/online+retail+ii

**Step 2: SQL Data Preparation**

- Import both source datasets into SQL Server.
- Execute the SQL scripts in the `01_sql` folder.
- Create the combined transaction table.
- Perform data cleaning and deduplication.
- Generate the final `RetailCleaned` table.

**Step 3: Python Analysis**

- Export the cleaned SQL table to CSV.
- Open the notebook in `02_python`.
- Upload the cleaned dataset.
- Execute the notebook cells sequentially.
- Generate RFM metrics and customer segments.
- Export the final analytical dataset to Excel.

**Step 4: Power BI Dashboard**

- Open the Power BI file from `03_powerbi`.
- Update the data source path if necessary.
- Refresh the dataset.
- Explore the interactive dashboard pages.

## 12. Core Concepts Demonstrated

### SQL
- DDL and DML operations.
- Data type conversion.
- NULL handling.
- UNION and UNION ALL.
- GROUP BY and HAVING.
- Aggregate functions.
- CTEs.
- Window functions.
- ROW_NUMBER and PARTITION BY.
- Data deduplication.
- Data quality validation.

### Python
- Pandas DataFrames.
- Data cleaning and filtering.
- Missing value handling.
- Datetime manipulation.
- GroupBy and aggregation.
- Lambda functions.
- Quantile-based binning.
- Customer scoring.
- Rule-based segmentation.
- DataFrame merging.
- Excel export.

### Business Analytics
- Customer segmentation.
- RFM analysis.
- Customer churn identification.
- Customer value analysis.
- Revenue concentration.
- Customer retention strategies.
- Business KPI development.
- Data-driven decision-making.

## 13. Important Methodological Notes

- The 90-day inactivity threshold is a business assumption used for rule-based churn identification, not a machine learning churn prediction model.
- RFM scores are relative quantile-based scores calculated across the analysed customer population.
- Monetary value is calculated using transaction quantity multiplied by unit price.
- Non-positive quantities are excluded from the customer RFM analysis.
- Missing customer identifiers are excluded from customer-level segmentation.
- The customer-level RFM metrics represent behaviour relative to the selected snapshot date.

## 14. Acknowledgements and Data Attribution

Dataset: Online Retail II

Original contributor: Daqing Chen

Source: UCI Machine Learning Repository

License: Creative Commons Attribution 4.0 International (CC BY 4.0).

This project is an independent educational and portfolio project.

Any fictional business branding or company name used in the project is for analytical storytelling and does not imply affiliation with or endorsement by any real-world company.

---

**Project Focus:** Turning raw retail transaction data into actionable customer intelligence through SQL, Python, and Business Intelligence.

