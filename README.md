# Azure Banking Data Platform with Incremental ETL, Delta Lake & AI-Powered Transaction Anomaly Detection

An end-to-end banking data engineering project built using Microsoft Azure, PySpark, Delta Lake, and Power BI. The platform processes banking data through a Bronze-Silver-Gold architecture, performs data validation and transformations, and identifies potentially suspicious transactions using machine learning.

## 1. Project Overview

The objective of this project is to build a scalable cloud-based banking data platform that can ingest, process, transform, and analyze banking data.

The solution brings together multiple banking datasets, applies data quality checks and structured transformations, and creates analytics-ready Gold tables for reporting.

It also uses the Isolation Forest algorithm to identify unusual transaction patterns and provides an interactive Power BI dashboard for monitoring banking operations.

### Key Features

- End-to-end Azure data engineering workflow.
- Data ingestion using Azure Data Factory.
- Centralized storage using Azure Data Lake Storage Gen2.
- Bronze, Silver, and Gold data architecture.
- Data transformation using Azure Databricks and PySpark.
- Delta Lake storage format.
- Incremental ETL processing.
- Data validation and quality checks.
- Transaction anomaly detection using Isolation Forest.
- Analytics-ready Gold tables.
- Interactive Power BI dashboard.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure Data Lake Storage Gen2 | Centralized data storage |
| Azure Databricks | Data processing and transformation |
| PySpark | Large-scale data processing |
| Delta Lake | Reliable storage and table management |
| Python | Data generation, validation and ML |
| Scikit-learn | Transaction anomaly detection |
| SQL | Data querying and analytics |
| Power BI | Interactive dashboards and reporting |
| Git & GitHub | Version control and project documentation |

## 3. Project Architecture

The project follows the Medallion Architecture, consisting of three processing layers.

**Data Flow:**

`Banking Data → Azure Data Factory → ADLS Gen2 → Bronze → Silver → Gold → Power BI`

### Bronze Layer – Raw Data

- Stores the ingested banking datasets.
- Preserves the original data for further processing.
- Acts as the initial landing point for the data engineering workflow.

### Silver Layer – Cleaned and Transformed Data

- Performs data cleaning and transformation.
- Handles missing and invalid values.
- Applies data validation rules.
- Prepares structured and consistent datasets for analytics.

### Gold Layer – Business-Ready Data

- Stores aggregated and analytics-ready data.
- Organizes information into fact and dimension tables.
- Supports business reporting and dashboard development.

## 4. Dataset Information

The project uses generated banking datasets containing the following records:

| Dataset | Records |
|---|---:|
| Customers | 1,000 |
| Accounts | 1,500 |
| Transactions | 5,000 |
| Loans | 500 |
| Branches | 50 |

These datasets represent banking activities such as customer information, account details, transactions, loans, and branch information.

## 5. Project Implementation – Step by Step

### Step 1: Azure Environment Setup

- Set up the Azure environment and subscription access.
- Configure the required resource group.
- Prepare the environment for Azure data engineering services.

### Step 2: Banking Data Generation

- Generate synthetic banking datasets using Python.
- Create customer, account, transaction, loan, and branch records.
- Store the generated datasets in CSV format.

### Step 3: Azure Data Lake Storage Gen2 Setup

Create the storage account and organize the data into containers:

- `landing` – incoming banking data.
- `bronze` – raw ingested data.
- `silver` – cleaned and transformed data.
- `gold` – business-ready data.
- `archive` – archived data.
- `rejected` – invalid or rejected records.

### Step 4: Azure Data Factory Configuration

- Configure the connection between Azure Data Factory and ADLS Gen2.
- Configure the Databricks compute connection.
- Create the pipeline named `PL_Banking_Data_Processing`.
- Use the pipeline to orchestrate the banking data processing workflow.

### Step 5: Bronze Layer Ingestion

- Ingest the banking datasets into the Bronze layer.
- Preserve the source data for subsequent processing.
- Use PySpark to read and process the ingested datasets.

### Step 6: Silver Layer Transformation

- Read the raw data from the Bronze layer.
- Perform data cleaning and validation.
- Handle missing and inconsistent values.
- Apply transformation logic.
- Store the processed data in Delta format in the Silver layer.

### Step 7: Incremental ETL Processing

- Process newly arriving data instead of repeatedly processing the complete dataset.
- Use Delta Lake to manage the processed data.
- Support incremental data processing as part of the ETL workflow.

### Step 8: Gold Layer Development

Create business-ready fact and dimension tables.

**Fact tables:**
- `fact_transactions`
- `fact_account_balance`

**Dimension tables:**
- `dim_customer`
- `dim_account`
- `dim_branch`
- `dim_loan`
- `dim_date`

These tables provide a structured foundation for business intelligence and reporting.

### Step 9: Transaction Anomaly Detection

- Use Python and Scikit-learn to implement the Isolation Forest algorithm.
- Analyze transaction patterns.
- Identify potentially unusual transactions.
- Classify transactions as normal or anomalous.

**Model results:**

| Classification | Transactions |
|---|---:|
| Normal Transactions | 4,901 |
| Anomalous Transactions | 99 |
| Total Transactions | 5,000 |
| Anomaly Rate | 1.98% |

### Step 10: Power BI Dashboard Development

Connect the analytics-ready banking datasets to Power BI and develop a four-page interactive report.

**Dashboard pages:**

1. **Banking Overview** – Overall banking performance and key metrics.
2. **Transaction Analysis** – Transaction trends and transaction-level insights.
3. **Customer and Accounts** – Customer and account-related analytics.
4. **Anomaly Detection** – Monitoring of normal and potentially suspicious transactions.

## 6. Project Results

The completed analytics dataset provides the following key metrics:

| Metric | Result |
|---|---:|
| Total Transactions | 5,000 |
| Total Transaction Amount | ₹247,288,616.32 |
| Average Transaction Amount | ₹49,457.72 |
| Total Customers | 1,000 |
| Transacting Customers | 766 |
| Total Accounts | 1,500 |
| Average Account Balance | ₹244,882.45 |
| Detected Anomalies | 99 |
| Anomaly Rate | 1.98% |

## 7. Project Folder Structure

```text
Azure_Banking_Project_Structure/
│
├── BankingAnalytics_PBIP/
│   ├── BankingAnalytics.Report/
│   ├── BankingAnalytics.SemanticModel/
│   ├── data/
│   ├── BankingAnalytics.pbip
│   ├── README.md
│   └── measures.dax
│
├── adf/
│   └── pipelines/
│
├── data/
│   ├── generated/
│   ├── sample/
│   └── power bi data/
│
├── docs/
│   └── screenshots/
│
├── notebooks/
│
├── scripts/
│   ├── generate_banking_data.py
│   ├── validate_banking_data.py
│   ├── 02_bronze_ingestion.py
│   ├── 03_test_delta.py
│   ├── 04_test_azure.py
│   ├── 05_silver_transformation.py
│   ├── 06_gold_transformation.py
│   ├── 06_inspect_silver_schema.py
│   └── 07_validate_gold.py
│
├── sql/
├── tests/
├── .gitignore
└── README.md
```

## 8. How to Run the Project

### Prerequisites

- Azure subscription with access to the required services.
- Azure Data Factory.
- Azure Data Lake Storage Gen2.
- Azure Databricks workspace.
- Python 3.x.
- Required Python libraries.
- Power BI Desktop.
- Git.

### Execution Workflow

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/azure-banking-data-platform.git
cd azure-banking-data-platform
```

**2. Install Python dependencies**

Install the required libraries in your Python environment. For example:

```bash
pip install pandas numpy scikit-learn pyspark delta-spark
```

**3. Generate banking datasets**

```bash
python scripts/generate_banking_data.py
```

**4. Validate the generated data**

```bash
python scripts/validate_banking_data.py
```

**5. Configure Azure resources**

Create and configure ADLS Gen2, Azure Data Factory, and Azure Databricks. Set up the required connections and storage paths.

**6. Run the data processing workflow**

Execute the Bronze ingestion, Silver transformation, and Gold transformation logic using the configured Azure environment.

**7. Run the Azure Data Factory pipeline**

Execute `PL_Banking_Data_Processing` after configuring the required linked services and pipeline dependencies.

**8. Run the anomaly detection process**

Execute the Isolation Forest implementation using the prepared transaction dataset.

**9. Open the Power BI project**

Open `BankingAnalytics_PBIP/BankingAnalytics.pbip` using Power BI Desktop and configure the data connections if required.

**10. Explore the dashboard**

Navigate through the four report pages to analyze banking performance, customers, transactions, and anomalies.

*Note: Azure resource names, storage paths, linked services, and credentials must be configured for the environment in which the project is executed. Do not upload passwords, access keys, tokens, or other secrets to GitHub.*

## 9. Learning Outcomes

Through this project, the following concepts were applied:

- Cloud-based data engineering.
- Azure data services and pipeline orchestration.
- ETL and incremental data processing.
- Medallion architecture.
- PySpark transformations.
- Delta Lake.
- Data quality and validation.
- Fact and dimension modelling.
- Machine learning-based anomaly detection.
- Business intelligence and data visualization.
- Git and GitHub version control.

## 10. Future Enhancements

- Implement automated pipeline scheduling.
- Expand incremental processing with change data capture.
- Add more advanced data quality monitoring.
- Improve anomaly detection through additional model evaluation.
- Add automated monitoring and alerting.
- Extend the platform to process larger banking datasets.

## 11. Contributors

This project was collaboratively developed by:

- **[Your Name]** – [GitHub Profile]
- **[Friend's Name]** – [GitHub Profile]

Both contributors collaborated on the development and implementation of the project.

---

**Project:** Azure Banking Data Platform with Incremental ETL, Delta Lake & AI-Powered Transaction Anomaly Detection

**Domain:** Data Engineering | Cloud Computing | Banking Analytics | Machine Learning
