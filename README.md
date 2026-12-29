# Azure Banking Data Platform with Incremental ETL, Delta Lake & AI-Powered Transaction Anomaly Detection

An end-to-end banking data engineering project built using Microsoft Azure, PySpark, Delta Lake, and Power BI. The platform collects, processes, and transforms banking data through a Bronze-Silver-Gold architecture, applies data quality checks, and uses machine learning to identify potentially unusual transactions.

## 1. Project Overview

The objective of this project is to build a scalable, cloud-based banking data platform that brings multiple banking datasets together and converts raw data into analytics-ready information.

Azure Data Factory orchestrates data ingestion, Azure Data Lake Storage Gen2 stores the data, Azure Databricks processes it using PySpark and Delta Lake, and Power BI presents the results. The platform also uses Isolation Forest to flag unusual transaction patterns for further review.

### Key Features

- End-to-end batch data engineering workflow on Microsoft Azure.
- Data ingestion and pipeline orchestration using Azure Data Factory.
- Centralized storage using Azure Data Lake Storage Gen2.
- Bronze, Silver, and Gold data architecture.
- Data transformation and quality validation using PySpark.
- Delta Lake storage and incremental ETL processing.
- Business-ready fact and dimension tables.
- Machine learning-based transaction anomaly detection.
- Interactive Power BI reporting.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure Data Lake Storage Gen2 | Centralized data storage |
| Azure Databricks | Data processing and transformation |
| PySpark | Distributed data processing |
| Delta Lake | Reliable data storage and table management |
| Python | Data generation, validation and machine learning |
| Scikit-learn | Transaction anomaly detection |
| SQL | Data querying and analytics |
| Power BI | Interactive dashboard development and reporting |
| Git and GitHub | Version control and project documentation |

## 3. Project Architecture

The project follows the Medallion Architecture, which organizes data into three processing layers.

**Data Flow:**

```text
Synthetic Banking Data (CSV)
        |
        v
Azure Data Factory
        |
        v
ADLS Gen2 – Landing / Bronze
        |
        v
Azure Databricks + PySpark + Delta Lake
        |
        v
Silver Layer – Cleaned and Validated Data
        |
        v
Gold Layer – Analytics-Ready Tables
        |
        v
Power BI – Banking Analytics and Anomaly Insights
```

![Azure reference architecture](screenshots/01_azure_reference_architecture.jpeg)

*Reference architecture showing how Azure Data Factory, data lake storage, Databricks, Delta Lake, and Power BI can work together. The diagram also includes additional Azure services for illustration; it does not imply that every service shown was deployed in this project.*

### Bronze Layer – Raw Data

- Stores the ingested banking datasets.
- Preserves the source data for further processing.
- Provides the foundation for subsequent transformations.

### Silver Layer – Cleaned and Transformed Data

- Cleans and transforms raw banking data.
- Handles missing, invalid and inconsistent values.
- Applies data validation rules.
- Produces structured and consistent datasets.

### Gold Layer – Business-Ready Data

- Stores analytics-ready banking data.
- Organizes information into fact and dimension tables.
- Provides a structured foundation for reporting and dashboard development.

## 4. Dataset Information

The project uses synthetic banking datasets generated using Python. The datasets represent banking operations and do not contain actual customer banking records.

| Dataset | Records |
|---|---:|
| Customers | 1,000 |
| Accounts | 1,500 |
| Transactions | 5,000 |
| Loans | 500 |
| Branches | 50 |

These datasets represent customer information, account details, financial transactions, loans, and branch information.

## 5. Project Implementation – Step by Step

### Step 1: Azure Environment Setup

- Configure the Azure subscription and resource group.
- Set up the Azure Data Factory, ADLS Gen2 storage account, and Azure Databricks workspace.

### Step 2: Banking Data Generation

- Generate synthetic customer, account, transaction, loan, and branch data using Python.
- Store the generated datasets in CSV format.
- Validate the generated data before processing.

### Step 3: Azure Data Lake Storage Gen2 Setup

Organize the storage account into the following containers:

| Container | Purpose |
|---|---|
| `landing` | Incoming banking files |
| `bronze` | Raw ingested data |
| `silver` | Cleaned and transformed data |
| `gold` | Business-ready data |
| `archive` | Archived data |
| `rejected` | Invalid or rejected records |

### Step 4: Azure Data Factory Configuration

- Connect Azure Data Factory to ADLS Gen2 and Azure Databricks.
- Configure the required datasets, linked services, and pipeline activities.
- Create a banking pipeline to automate the ingestion and transformation workflow.

![Successful Azure Data Factory pipeline execution](screenshots/03_adf_pipeline.png)

*The captured pipeline (`PL_banking_project`) uses Get Metadata to identify landing files, ForEach and Copy Data to ingest files into Bronze, and a Databricks Notebook activity to trigger transformations. The green check marks and Succeeded status show that this pipeline run completed successfully.*

### Step 5: Bronze Layer Ingestion

- Load the source banking datasets into the Bronze layer.
- Preserve the original records so they can be processed and validated in later stages.

### Step 6: Silver Layer Transformation

- Read Bronze data using PySpark in Azure Databricks.
- Clean the data, handle missing and inconsistent values, and apply validation rules.
- Store the transformed datasets in Delta format in the Silver layer.

![Azure Databricks notebook execution](screenshots/04_databricks_notebook.png)

*This screenshot shows a Databricks notebook run triggered by Azure Data Factory. The visible notebook cells configure the storage account and data lake containers used by the banking transformation workflow.*

### Step 7: Incremental ETL Processing

- Process newly arriving data instead of repeatedly processing the complete dataset.
- Use Delta Lake to manage processed data.
- Support incremental data processing within the ETL workflow.

### Step 8: Gold Layer Development

Create analytics-ready fact and dimension tables for business intelligence and reporting.

**Fact tables:**

- `fact_transactions`
- `fact_account_balance`

**Dimension tables:**

- `dim_customer`
- `dim_account`
- `dim_branch`
- `dim_loan`
- `dim_date`

### Step 9: Transaction Anomaly Detection

The project uses the Isolation Forest algorithm from Scikit-learn to identify unusual transaction patterns.

Isolation Forest is an unsupervised machine learning algorithm that detects observations that are easier to isolate from the rest of the data.

- Analyze transaction patterns.
- Classify transactions as normal or anomalous.
- Provide potentially suspicious transactions for further investigation.

| Classification | Transactions |
|---|---:|
| Normal transactions | 4,901 |
| Anomalous transactions | 99 |
| Total transactions | 5,000 |
| Anomaly rate | 1.98% |

Anomaly detection identifies unusual activity; it does not confirm fraud.

### Step 10: Power BI Dashboard Development

Connect the analytics-ready banking datasets to Power BI and create a four-page interactive report.

#### Banking Overview

![Banking overview dashboard](screenshots/05_banking_overview.jpeg)

Displays overall banking activity, including transaction counts, total and average transaction amounts, detected anomalies, transaction types, transaction statuses, and branch-wise transaction amounts.

#### Transaction Analysis

Provides detailed insights into transaction amounts, transaction types, transaction statuses, transaction details, and branch-wise transaction volume.

#### Customer and Accounts

Displays customer counts, transacting customers, account balances, account types, and customer transaction activity.

#### Anomaly Detection

![Transaction anomaly detection dashboard](screenshots/08_anomaly_detection.jpeg)

Displays the Isolation Forest model results, compares normal and anomalous transactions, breaks down anomalies by transaction type and amount range, and lists potentially suspicious transactions for review. The model flagged 99 of 5,000 transactions (1.98%).

> Dashboard note: The captured monthly charts group results under `(Blank)`, and the anomaly report displays an incomplete-data warning. These screenshots illustrate the available dashboards and visible KPIs, but do not establish month-by-month trends.

[View all project screenshots](screenshots/)

## 6. Project Results

The analytics dataset provides the following key metrics:

| Metric | Result |
|---|---:|
| Total transactions | 5,000 |
| Total transaction amount (all statuses) | ₹247,288,616.32 |
| Average transaction amount | ₹49,457.72 |
| Total customers | 1,000 |
| Transacting customers | 766 |
| Total accounts | 1,500 |
| Average account balance | ₹244,882.45 |
| Detected anomalies | 99 |
| Anomaly rate | 1.98% |

## 7. Project Folder Structure

```text
azure-banking-data-platform/
├── BankingAnalytics_PBIP/
│   ├── BankingAnalytics.Report/
│   ├── BankingAnalytics.SemanticModel/
│   ├── data/
│   ├── BankingAnalytics.pbip
│   ├── README.md
│   └── measures.dax
├── adf/
│   └── pipelines/
├── data/
│   ├── generated/
│   ├── sample/
│   └── power bi data/
├── notebooks/
├── screenshots/
│   ├── 01_azure_reference_architecture.jpeg
│   ├── 02_azure_resources.png
│   ├── 03_adf_pipeline.png
│   ├── 04_databricks_notebook.png
│   ├── 05_banking_overview.jpeg
│   ├── 06_transaction_analysis.jpeg
│   ├── 07_customer_account_analysis.jpeg
│   └── 08_anomaly_detection.jpeg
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
├── sql/
├── tests/
├── .gitignore
└── README.md
```

## 8. How to Run the Project

### Prerequisites

- Azure subscription with access to Azure Data Factory, ADLS Gen2, and Azure Databricks.
- Python 3.x and required Python libraries.
- Power BI Desktop.
- Git.

### Execution Workflow

**1. Clone the repository**

```bash
git clone https://github.com/tanvic21/azure-banking-data-platform.git
cd azure-banking-data-platform
```

**2. Install Python dependencies**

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

Create and configure ADLS Gen2, Azure Data Factory, and Azure Databricks. Update storage paths, linked services, compute settings, and credentials for your environment.

**6. Prepare the data processing workflow**

Configure the Bronze ingestion, Silver transformation, and Gold transformation logic in the Azure environment. Make the generated input files available in the landing container.

**7. Run the Azure Data Factory pipeline**

Execute the configured banking pipeline after setting up the required linked services and notebook dependencies. The captured Azure workspace shows the pipeline as `PL_banking_project`; the name can vary by deployment.

**8. Run anomaly detection**

Execute the Isolation Forest implementation using the prepared transaction dataset.

**9. Open the Power BI project**

Open `BankingAnalytics_PBIP/BankingAnalytics.pbip` in Power BI Desktop and configure the data connections if necessary.

**10. Explore the dashboard**

Navigate through the four report pages to analyze banking performance, transactions, customers, accounts, and detected anomalies.

> Azure resources, permissions, storage paths and compute must be configured for the environment where the project runs. Do not commit passwords, storage account keys, tokens or other secrets to GitHub.

## 9. Learning Outcomes

- Cloud-based data engineering using Microsoft Azure.
- Azure Data Factory pipeline orchestration.
- ETL and incremental data processing.
- Medallion Architecture and Delta Lake.
- Data cleaning, transformation and validation using PySpark.
- Fact and dimension data modelling.
- Machine learning-based anomaly detection.
- Business intelligence and dashboard development.
- Version control using Git and GitHub.

## 10. Future Enhancements

- Implement automated pipeline scheduling.
- Expand incremental processing using change data capture (CDC).
- Add advanced data quality monitoring.
- Improve anomaly detection through further model evaluation.
- Add automated monitoring and alerts.
- Extend the platform to handle larger banking datasets.


**Project:** Azure Banking Data Platform with Incremental ETL, Delta Lake & AI-Powered Transaction Anomaly Detection

**Domain:** Data Engineering | Cloud Computing | Banking Analytics | Machine Learning
