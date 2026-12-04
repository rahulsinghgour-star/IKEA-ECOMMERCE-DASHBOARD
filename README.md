# IKEA eCommerce Customer Analytics Dashboard

**Author:** [Rahul Singh Gour](https://www.linkedin.com/in/rahulsinghgour?utm_source=share_via&utm_content=profile&utm_medium=member_android)  
**GitHub:** [github.com/rahulsinghgour-star](https://github.com/rahulsinghgour-star)

![IKEA Customer Analytics dashboard home page](./assets/IKEA%20Home%20Page.png)

An end-to-end data analyst practice project that uses **SQL, Python, Pandas, Excel and Power BI** to explore eCommerce transactions and understand customer behavior through RFM segmentation.

## Table of Contents

- [Project Overview](#project-overview)
- [Dashboard Preview](#dashboard-preview)
- [Business Questions](#business-questions)
- [Key Metrics and Findings](#key-metrics-and-findings)
- [RFM Customer Segmentation](#rfm-customer-segmentation)
- [Dashboard Features](#dashboard-features)
- [Tools and Technologies](#tools-and-technologies)
- [Project Workflow](#project-workflow)
- [Repository Structure](#repository-structure)
- [How to Run the Project](#how-to-run-the-project)
- [Skills Demonstrated](#skills-demonstrated)
- [Credits and References](#credits-and-references)
- [Project Summary](#project-summary)

## Project Overview

This project converts raw online retail transaction records into a cleaned, customer-level analytical dataset and an interactive Power BI dashboard.

The complete workflow moves data through the following stages:

**Raw CSV data → SQL cleaning → Clean CSV → Python RFM analysis → Excel output → Power BI dashboard**

The resulting report provides a business view of sales performance and a customer view based on purchase recency, purchase frequency and monetary value.

## Dashboard Preview

### Home Page

![IKEA Customer Analytics home page](./assets/IKEA%20Home%20Page.png)

The home page introduces the project and provides navigation to the Business Overview and RFM Analysis pages.

### Business Overview

![IKEA eCommerce business overview dashboard](./screenshots/business-overview.png)

The overview page presents overall business performance, revenue trends and country or product-level performance.

### RFM Analysis

![IKEA RFM customer segmentation dashboard](./screenshots/rfm-analysis.png)

The RFM page analyzes customer segments, customer value, purchase behavior and churn status.

### Dashboard Files

- [Interactive Power BI report](./dashboard/IKEA%20ECOMMERCE%20DASHBOARD.pbix)
- [Dashboard PDF export](./dashboard/IKEA%20ECOMMERCE%20DASHBOARD.pdf)
- [Power BI theme](./dashboard/IKEA%20Project%20Theme.json)

## Business Questions

The dashboard is structured around questions such as:

- How do sales and revenue change over time?
- Which countries generate the strongest customer activity?
- Which products contribute most to transactions?
- What is the average value generated per customer?
- How are customers distributed across RFM segments?
- Which customers are Champions, Loyal, At Risk, New, Lost or in the Needs Attention segment?
- Which customers meet the project definition of churned based on recency?

## Key Metrics and Findings

The final enriched dataset contains one row per qualifying transaction with transaction, revenue and customer RFM fields.

| Area | Analytical Output | Business Interpretation |
|---|---|---|
| Revenue | Transaction quantity multiplied by unit price | Identifies sales value and supports country, product and monthly revenue analysis |
| Customer value | Monetary RFM value aggregated for each customer | Helps distinguish high-value customers from lower-value customers |
| Customer activity | Unique invoice count used as purchase frequency | Shows how often a customer transacts |
| Recency | Days between the latest purchase and the project snapshot date | Identifies recently active and potentially inactive customers |
| Churn indicator | Recency greater than 90 days | Highlights customers requiring re-engagement analysis |

### Verified Project Observations

- The enriched dataset contains 779,495 qualifying transaction rows and 5,881 unique customers.
- Lost is the largest customer segment in the dataset, with 1,524 customers; Loyal has 1,416 and Champions has 1,291.
- The `IsChurned` flag identifies 2,991 unique customers as inactive for more than 90 days relative to the project snapshot.
- United Kingdom is the largest country in the transaction revenue analysis, with approximately 14.39 million in revenue.
- November 2010 is the highest-revenue month in the enriched data, with approximately 1.17 million.
- The dataset distinguishes customers using RFM scores and assigns each customer to a named segment.
- RFM results are merged back onto the transaction data, allowing customer segments to be used alongside revenue and product records in Power BI.
- The notebook adds a churn flag to identify customers whose recency is greater than 90 days.
- The dashboard separates high-level business performance from customer-level RFM analysis through different report pages.

## RFM Customer Segmentation

RFM segmentation groups customers based on three behavioral measures:

| Metric | Meaning | Project Calculation |
|---|---|---|
| **Recency** | How recently a customer made a purchase | Snapshot date minus the customer's latest invoice date |
| **Frequency** | How often a customer purchases | Number of unique invoices for the customer |
| **Monetary** | How much value a customer generates | Sum of quantity multiplied by unit price |

The project uses a snapshot date of **10 December 2011**. A maximum snapshot date close to the end of the dataset provides a consistent reference point for recency.

### Scoring Methodology

- Recency is divided into five quintile groups and labeled in reverse order because recent customers receive higher scores.
- Frequency is ranked before quintile scoring to handle repeated values.
- Monetary value is divided into five quintile groups.
- R_Score, F_Score and M_Score are then combined with rule-based business logic.

### Customer Segments

| Segment | Purpose |
|---|---|
| **Champions** | Recent, frequent customers with high monetary value |
| **Loyal** | Customers with strong recency and purchase frequency |
| **At Risk** | Less recent customers who previously purchase frequently |
| **New** | Recent customers with lower purchase frequency |
| **Needs Attention** | Customers with medium recency and lower frequency |
| **Lost** | Customers that do not meet the previous segment conditions |

Segmentation helps separate customers for targeted retention, re-engagement and loyalty strategies instead of treating all customers as one group.

## Dashboard Features

### Home Page

- Project branding and navigation
- Links or buttons for the Business Overview and RFM Analysis pages
- A concise glossary for Churned, Recency, Frequency, Monetary and Customer Value

### Business Overview

- Executive summary KPIs
- Revenue and transaction analysis
- Monthly sales trend
- Country-level performance
- Product-level contribution
- Filters or slicers for exploring the report
- Navigation back to the home page or RFM section

### RFM Analysis

- Customer segment distribution
- R, F and M score information
- Customer-level monetary value
- Recency and frequency measures
- Churn status
- Filters for analyzing customer groups

The exact visual arrangement is shown in the screenshots above.

## Tools and Technologies

| Tool | Use in the Project |
|---|---|
| **SQL** | Cleaning and preparing the source transaction data |
| **Python** | Loading and transforming the cleaned dataset |
| **Pandas** | RFM calculations, grouping, scoring and merging |
| **Jupyter Notebook** | Documented segmentation workflow |
| **Excel** | Exporting the enriched analytical data |
| **Power BI** | Building the interactive dashboard and report navigation |
| **CSV** | Source and cleaned data storage |

## Project Workflow

### 1. Source Data

The project uses the two-part **Online Retail II** CSV dataset:

- `online_retail_II page 1.csv`
- `online_retail_II page 2.csv`

### 2. SQL Data Preparation

The raw records were cleaned and standardized using SQL, then exported as `RetailCleaned.csv`.

The SQL cleaning script and its `RetailCleaned.csv` output are not included in this repository. The cleaned CSV is ignored because it is a generated intermediate file. The committed `EcommerceDashboardData.xlsx` is the enriched dataset used by the dashboard.

### 3. Python RFM Analysis

The Jupyter notebook:

1. Loads `RetailCleaned.csv`.
2. Assigns clear column names.
3. Converts invoice dates to datetime values.
4. Filters customers with valid customer IDs and positive quantities.
5. Calculates Recency, Frequency and Monetary values.
6. Assigns R, F and M quintile scores.
7. Maps customers to named segments.
8. Creates an `IsChurned` field for recency greater than 90 days.
9. Adds monthly invoice and revenue fields.
10. Exports the enriched transaction-level dataset to Excel.

### 4. Excel Export

The notebook creates `EcommerceDashboardData.xlsx`, containing the original retained transaction fields plus:

- Invoice month
- Revenue
- Recency
- Frequency
- Monetary
- R, F and M scores
- Customer segment
- Churn indicator

### 5. Power BI Reporting

Power BI uses the enriched Excel data to build the interactive report. The report includes a home page, business overview and RFM customer analysis.

## Repository Structure

```text
IKEA project/
|-- README.md
|-- requirements.txt
|-- data/
|   |-- raw/
|   |   |-- online_retail_II page 1.csv
|   |   `-- online_retail_II page 2.csv
|   `-- processed/
|       `-- EcommerceDashboardData.xlsx
|-- notebooks/
|   `-- IKEA RFM Segmentation.ipynb
|-- dashboard/
|   |-- IKEA ECOMMERCE DASHBOARD.pbix
|   |-- IKEA ECOMMERCE DASHBOARD.pdf
|   `-- IKEA Project Theme.json
|-- screenshots/
|   |-- business-overview.png
|   `-- rfm-analysis.png
`-- assets/
    |-- IKEA Logo.png
    |-- IKEA Home Page.png
    |-- IKEA Overview Page.png
    `-- IKEA RFM.png
```

## How to Run the Project

### 1. Clone the Repository

```powershell
git clone https://github.com/rahulsinghgour-star/IKEA-ECOMMERCE-DASHBOARD.git
cd IKEA-ECOMMERCE-DASHBOARD
```

### 2. Create a Virtual Environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 4. Run the Notebook

```powershell
jupyter notebook notebooks/"IKEA RFM Segmentation.ipynb"
```

Run the notebook cells in order. It expects `data/processed/RetailCleaned.csv`, a headerless CSV with these nine columns in order: `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer_ID`, `Country`, and `SourceSheet`. This generated input is not included in the repository, and the SQL cleaning script that creates it is not included either. Prepare that file separately before running the notebook; otherwise, use the committed `data/processed/EcommerceDashboardData.xlsx` to explore the dashboard data.

### 5. Open the Power BI Report

1. Install Power BI Desktop.
2. Open `dashboard/IKEA ECOMMERCE DASHBOARD.pbix`.
3. Check the Excel data source path.
4. Update the source to `data/processed/EcommerceDashboardData.xlsx` if required.
5. Refresh the report.

The PDF in the `dashboard` folder can be used as a static preview without Power BI Desktop.

## Skills Demonstrated

- Data cleaning and preparation
- SQL-based transformation
- Python and Pandas data analysis
- RFM customer segmentation
- Customer churn flagging
- Revenue and transaction calculations
- Jupyter Notebook documentation
- Excel data export
- Power BI dashboard design
- Filter and navigation design
- Business insight communication
- Analytical data storytelling

## Credits and References

- This project was created as a **practice and learning project**.
- The dashboard tutorial and learning guidance were provided by **Mansi G** on YouTube.
- The source data is the **Online Retail II** dataset.
- The project implementation and documentation were adapted for this portfolio.
- **Author:** [Rahul Singh Gour](https://www.linkedin.com/in/rahulsinghgour?utm_source=share_via&utm_content=profile&utm_medium=member_android)
- **Portfolio:** [GitHub - rahulsinghgour-star](https://github.com/rahulsinghgour-star)

## Project Summary

Built an IKEA eCommerce analytics project using SQL, Python, Pandas, Excel and Power BI. Cleaned online retail transactions, created RFM customer scores and segments, produced a transaction-level Excel dataset and developed an interactive three-page dashboard for sales performance and customer behavior analysis.
