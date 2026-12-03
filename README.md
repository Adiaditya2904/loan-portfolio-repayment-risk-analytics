# Loan Portfolio & Repayment Risk Analytics

**An End-to-End Banking Data Engineering & Analytics Project using Databricks and PySpark**

## 📌 Project Overview

This project focuses on building an end-to-end data engineering and analytics solution for a retail banking loan portfolio.

The objective is to process customer, loan, repayment, and collection data to identify repayment patterns, monitor overdue EMIs, analyze loan portfolio performance, and generate meaningful business insights.

The project uses **Databricks, PySpark, Delta Lake, and Medallion Architecture** to build a structured data pipeline, with Databricks AI/BI Dashboard for reporting and visualization.

## 🎯 Business Objectives

- Analyze the bank's overall loan portfolio.
- Identify overdue EMIs and repayment risks.
- Monitor loan performance across different branches.
- Analyze repayment and collection efficiency.
- Identify data quality issues and handle invalid records.
- Generate business-ready analytics for decision-making.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| Python | Data processing |
| PySpark | Data transformation and analysis |
| Delta Lake | Data storage |
| Lakeflow Spark Declarative Pipelines | Pipeline development |
| Databricks Workflows | Workflow orchestration |
| SQL | Data querying and validation |
| AI/BI Dashboard | Data visualization |
| GitHub | Project version control |

## 📁 Repository Structure

```text
loan-portfolio-repayment-risk-analytics/
│
├── Transformations/
│   └── gold_analytics.py
│
├── Architecture.jpeg
├── Overdue Risk & Collections.jpeg
├── Pipeline.jpeg
├── Portfolio overview.jpeg
├── Repayment Performance.jpeg
├── Workflow.jpeg
│
├── customers.csv
├── loans.csv
├── repayments.csv
├── collections.csv
│
└── README.md
```

**Folder and file descriptions:**

- `Transformations/` – Contains Python transformation scripts for analytics.
- `gold_analytics.py` – Gold-layer analytics implementation.
- `customers.csv` – Customer information.
- `loans.csv` – Loan account details.
- `repayments.csv` – Monthly EMI repayment records.
- `collections.csv` – Collection follow-up records.
- `Architecture.jpeg` – Project architecture diagram.
- `Pipeline.jpeg` – Data pipeline visualization.
- `Workflow.jpeg` – Workflow orchestration diagram.
- `Portfolio overview.jpeg` – Portfolio dashboard.
- `Repayment Performance.jpeg` – Repayment performance dashboard.
- `Overdue Risk & Collections.jpeg` – Overdue and collection dashboard.
- `README.md` – Project documentation.

## 📊 Dataset Description

The project uses four synthetic CSV datasets.

| Dataset | Description |
|---|---|
| customers.csv | Customer information |
| loans.csv | Loan account details |
| repayments.csv | Monthly EMI repayment records |
| collections.csv | Collection follow-up records |

**Note:** The datasets are synthetic and do not contain real customer information.

## 🏗️ Project Architecture

The project follows the **Medallion Architecture**, consisting of three layers.

### 1. Bronze Layer – Raw Data Ingestion

- Ingested all four CSV files.
- Preserved original source data.
- Added ingestion timestamps and source file metadata.
- Stored raw data in Delta format.

### 2. Silver Layer – Data Cleaning & Validation

- Removed unwanted spaces and standardized text values.
- Converted columns into appropriate data types.
- Handled missing and invalid values.
- Identified duplicate records.
- Applied data quality validation rules.
- Separated valid and rejected records with rejection reasons.

### 3. Gold Layer – Business Analytics

Created four analytical tables:

| Gold Table | Purpose |
|---|---|
| gold_portfolio_summary | Loan portfolio analysis by month, branch, and loan type |
| gold_repayment_performance | EMI repayment and collection efficiency |
| gold_overdue_aging | Overdue amounts and aging analysis |
| gold_collection_performance | Collection agent performance and contact outcomes |

## 🔄 Project Workflow

The project follows an end-to-end data engineering workflow to convert raw banking data into meaningful business insights.

```text
       Source CSV Files
              |
              v
       Bronze Layer
       (Raw Ingestion)
              |
              v
       Silver Layer
    (Cleaning & Validation)
              |
        +-----+-----+
        |           |
        v           v
   Valid Data   Rejected Data
        |
        v
       Gold Layer
    (Business Analytics)
        |
        v
 Lakeflow Spark Declarative
       Pipelines
        |
        v
 Databricks Workflows
   (Orchestration)
        |
        v
 Databricks AI/BI
      Dashboard
        |
        v
 Business Insights
```

### Workflow Explanation

1. **Data Ingestion:** Load customer, loan, repayment, and collection CSV files into Databricks.

2. **Bronze Layer:** Store the original raw data in Delta tables.

3. **Silver Layer:** Perform data cleaning, standardization, duplicate identification, and validation. Separate valid and rejected records.

4. **Gold Layer:** Create aggregated analytics tables for portfolio performance, repayment analysis, overdue aging, and collection performance.

5. **Pipeline Development:** Use Lakeflow Spark Declarative Pipelines to manage dependencies and execute Bronze, Silver, and Gold transformations.

6. **Workflow Orchestration:** Use Databricks Workflows to execute the pipeline and perform validation checks.

7. **Dashboard Development:** Connect Gold analytics tables to Databricks AI/BI Dashboard to visualize important banking metrics.

8. **Business Insights:** Analyze repayment behavior, overdue amounts, branch performance, and collection efficiency.

## 📈 Dashboard & Project Visualizations

### Project Architecture
![Architecture](Architecture.jpeg)

### Pipeline
![Pipeline](Pipeline.jpeg)

### Workflow
![Workflow](Workflow.jpeg)

### Portfolio Overview
![Portfolio Overview](Portfolio%20overview.jpeg)

### Repayment Performance
![Repayment Performance](Repayment%20Performance.jpeg)

### Overdue Risk & Collections
![Overdue Risk & Collections](Overdue%20Risk%20%26%20Collections.jpeg)

## 💡 Key Business Questions

1. How many loans have been disbursed, and what is the total disbursed amount?
2. Which loan types contribute most to the overall portfolio?
3. How many loans are active, closed, or defaulted?
4. What percentage of EMIs are paid on time?
5. Which branches have the highest overdue amounts?
6. What is the collection efficiency across branches?
7. Which collection agents perform best?
8. How are overdue loans distributed across aging buckets?

## 🎓 Key Learning Outcomes

- Hands-on experience with Databricks and PySpark.
- Understanding of Medallion Architecture.
- Building data pipelines using Lakeflow Spark Declarative Pipelines.
- Data cleaning and validation techniques.
- Working with Delta Lake tables.
- Data transformation and aggregation.
- Workflow orchestration using Databricks Workflows.
- Creating business-focused analytics and dashboards.

## 🚀 Future Enhancements

- Implement automated pipeline monitoring.
- Add advanced loan default prediction using Machine Learning.
- Integrate real-time repayment data.
- Develop advanced risk analysis and reporting.

## 👨‍💻 Author

**Aditya**

GitHub: [@Adiaditya2904](https://github.com/Adiaditya2904)

**Project:** Loan Portfolio & Repayment Risk Analytics

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
