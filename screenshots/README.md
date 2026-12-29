# Azure Banking Data Platform – Project Screenshots

This folder explains the banking data engineering project through screenshots of its architecture, Azure setup, data processing pipeline and Power BI dashboard.

**Project workflow:** Synthetic banking data → Azure Data Factory → Azure Data Lake Storage Gen2 → Azure Databricks (Bronze, Silver and Gold) → Power BI.

For more details, see the [main project README](../README.md).

## 1. Azure Reference Architecture

![Azure reference architecture](01_azure_reference_architecture.jpeg)

This reference diagram illustrates how Azure services can work together in a data engineering platform. In this banking project, Azure Data Factory orchestrates ingestion, Azure Data Lake Storage Gen2 stores banking data, and Databricks with PySpark and Delta Lake processes it across three layers:

- **Bronze:** Stores raw banking data.
- **Silver:** Cleans, validates and transforms the data.
- **Gold:** Prepares business-ready fact and dimension tables for reporting.

Power BI presents the processed banking data through interactive dashboards. The supplied Microsoft Azure reference diagram also shows additional database, monitoring, governance and recovery services; the screenshot is illustrative, not evidence that all those services were deployed in this project.

## 2. Azure Resource Group and Services

![Azure resource group showing the project resources](02_azure_resources.png)

This screenshot shows the Azure resource group created for the project and its three core cloud resources: Azure Data Factory for pipeline orchestration, an Azure Storage account for storing data, and an Azure Databricks workspace for processing data.

All three listed resources are located in the Korea Central region.

## 3. Azure Data Factory Pipeline

![Successful Azure Data Factory pipeline run](03_adf_pipeline.png)

This screenshot shows the successful execution of the banking data pipeline (`PL_banking_project` in the captured Azure workspace).

- **Get Metadata:** Identifies incoming files in the landing area.
- **ForEach and Copy Data:** Iterates over the incoming files and copies them from landing to Bronze.
- **Databricks Notebook:** Triggers the banking data transformation notebook after ingestion.

The green check marks and **Succeeded** pipeline status indicate that this captured run completed successfully.

## 4. Azure Databricks Notebook Execution

![Databricks transformation notebook run](04_databricks_notebook.png)

This screenshot shows the Databricks notebook run triggered by Azure Data Factory. The visible cells list secret metadata and configure the storage account and container names.

The containers support incoming data (`landing`), raw data (`bronze`), cleaned data (`silver`), analytics-ready data (`gold`), archived data (`archive`) and rejected records (`rejected`). The project uses PySpark and Delta Lake to transform banking datasets for downstream analytics.

## 5. Power BI – Banking Overview

![Banking overview dashboard](05_banking_overview.jpeg)

This dashboard gives an overall view of banking activity through transaction KPIs, transaction types, transaction statuses and branch-wise transaction amounts.

| KPI | Displayed value |
| --- | ---: |
| Total transactions | 5,000 |
| Total transaction amount (all statuses) | ₹24,72,88,616.32 |
| Average transaction amount | ₹49,457.72 |
| Total anomalies | 99 |

This page helps users understand the volume and value of banking transactions at a glance.

## 6. Power BI – Transaction Analysis

![Transaction analysis dashboard](06_transaction_analysis.jpeg)

This page provides a more detailed view of banking transactions. It compares transaction amounts across withdrawal, deposit, transfer, UPI and ATM categories, displays transaction statuses and amount distributions, and ranks branches by transaction volume.

The transaction details table and filters allow users to examine individual records by date, type, status and account ID.

## 7. Power BI – Customer and Account Analysis

![Customer and account analysis dashboard](07_customer_account_analysis.jpeg)

This dashboard focuses on banking customers, account types, account balances and customer transaction activity.

| KPI | Displayed value |
| --- | ---: |
| Total customers | 1,000 |
| Transacting customers | 766 |
| Total accounts | 1,500 |
| Average account balance | ₹2,44,882.45 |

It also compares Savings, Current, Salary and Fixed Deposit accounts and highlights customers with higher transaction amounts.

## 8. Power BI – Transaction Anomaly Detection

![Isolation Forest anomaly detection dashboard](08_anomaly_detection.jpeg)

This dashboard presents the results of the Isolation Forest machine learning model, which identifies transactions with unusual patterns.

| KPI | Displayed value |
| --- | ---: |
| Transactions analyzed | 5,000 |
| Normal transactions | 4,901 |
| Anomalous transactions | 99 |
| Anomaly rate | 1.98% |

The page compares normal and anomalous transactions, breaks anomalies down by transaction type and amount range, and lists potentially suspicious transactions for further review. These anomalies are **not confirmed fraud**.

> **Dashboard note:** The captured monthly charts currently group results under `(Blank)`, and the anomaly report shows an incomplete-data warning. These screenshots demonstrate the available dashboard pages and visible KPIs, but do not establish month-by-month trends.
