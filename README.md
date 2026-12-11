# DataCo Smart Supply Chain | End-to-End Data Engineering

<p align="center">
  <strong>Building an end-to-end data engineering pipeline with Databricks and Medallion Architecture.</strong>
</p>

## Project Overview

This project demonstrates the design and implementation of an end-to-end data engineering solution using the **DataCo Smart Supply Chain** dataset from Kaggle.

The objective was to transform raw supply chain data into structured, validated, and business-ready information through a data pipeline developed in Databricks.

The project simulates a fictional company, **LogiTrack Global**, seeking to improve its visibility into logistics performance, sales trends, regional operations, and customer profitability.

## Architecture – Medallion Architecture

The solution follows the Medallion Architecture, organizing data into three layers:

![Medallion Architecture](docs/medallion_architecture.png)

- **Bronze:** Raw data ingestion and Delta table storage.
- **Silver:** Data cleaning, standardization, transformation, and validation.
- **Gold:** Aggregated business tables prepared for analytical consumption.

The data is managed through **Unity Catalog**, under the `supply_chain` catalog.

## Technologies

| Technology | Application |
|---|---|
| Databricks | Data engineering platform |
| Python | Data processing |
| PySpark | Distributed transformations |
| SQL | Data querying and analysis |
| Delta Lake | Data storage |
| Unity Catalog | Data governance and organization |
| Databricks Workflows | Pipeline orchestration |
| Kaggle | Dataset source |

## Data Pipeline

The project includes seven notebooks covering the complete workflow:

| Notebook | Description |
|---|---|
| `00_business_case` | Business context and objectives |
| `01_data_ingestion` | Source data ingestion |
| `02_bronze_layer` | Raw data processing |
| `03_silver_layer` | Data cleaning and transformation |
| `04_gold_layer` | Analytical data modeling |
| `05_business_analysis` | Business analysis and insights |
| `06_data_validation` | Data quality validation |

## Data Processing Results

- **180,519** order records processed in the Silver layer.
- **46 columns** retained after transformation.
- **4 Gold analytical tables** created.
- **6 Databricks Workflow tasks** configured and executed successfully.

### Gold Analytical Tables

| Table | Purpose |
|---|---|
| `gold_logistics_performance` | Shipping performance and delivery delays |
| `gold_regional_performance` | Regional sales and logistics performance |
| `gold_sales_trends` | Monthly sales and benefit trends |
| `gold_customer_profitability` | Customer segment and product category profitability |

## Business Insights

The analysis generated several findings:

- First Class shipping showed a **100% late delivery rate**.
- Second Class shipping showed a **79.93% late delivery rate**.
- Standard Class showed a **39.87% late delivery rate**, while accounting for the highest absolute number of late orders.
- Western Europe generated approximately **589K in sales**.
- September 2017 recorded the highest monthly sales.
- August 2017 recorded the highest monthly benefit.

These findings illustrate how structured data processing can support logistics and commercial decision-making.

## Project Evidence

### Unity Catalog

![Unity Catalog](docs/unity_catalog_overview.png)

### Gold Layer

![Gold Tables](docs/dataco_gold_email_redacted.png)

### Business Analysis

![Gold Analysis](docs/analisis_de_datos_gold.png)

![Additional Gold Analysis](docs/analisis_de_datos_gold_2.png)

### Data Quality

![Data Validation](docs/data_validation_gold.png)

### Workflow Orchestration

The pipeline was orchestrated using Databricks Workflows, with six sequential tasks.

![Databricks Pipeline](docs/dataco_job_pipeline.png)

### Successful Execution

![Successful Workflow Execution](docs/job_ejecucion_exitosa.png)

## Repository Structure

```text
DataCo-Supply-Chain-Data-Engineering/
│
├── 05_Proyecto_Final/
│   ├── 00_business_case
│   ├── 01_data_ingestion
│   ├── 02_bronze_layer
│   ├── 03_silver_layer
│   ├── 04_gold_layer
│   ├── 05_business_analysis
│   └── 06_data_validation
│
├── docs/
│   ├── README.md
│   ├── medallion_architecture.png
│   ├── unity_catalog_overview.png
│   ├── dataco_gold_email_redacted.png
│   ├── analisis_de_datos_gold.png
│   ├── analisis_de_datos_gold_2.png
│   ├── data_validation_gold.png
│   ├── dataco_job_pipeline.png
│   └── job_ejecucion_exitosa.png
│
└── README.md
```

## Project Purpose

This project demonstrates practical application of data engineering concepts, from data ingestion and transformation to data quality, analytical modeling, and workflow orchestration.

**Dataset:** DataCo Smart Supply Chain – Kaggle.

**Business scenario:** LogiTrack Global is a fictional company created for educational and practical purposes.
