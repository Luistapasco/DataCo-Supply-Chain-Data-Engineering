# DataCo Supply Chain – End-to-End Data Engineering Project

## Project Overview

This project implements an end-to-end data engineering solution using the DataCo Smart Supply Chain dataset from Kaggle.

The goal is to simulate a real-world supply chain analytics scenario, transforming raw operational data into structured, validated, and business-ready information using Databricks.

The project follows the Medallion Architecture (Bronze, Silver, and Gold) and applies data ingestion, transformation, data quality validation, analytical modeling, and workflow orchestration.

## Business Scenario

LogiTrack Global is a fictional company operating in commercial distribution and international logistics.

The company needs to improve its ability to analyze orders, sales, customer segments, and shipping performance.

This project addresses that need by building a structured data pipeline and generating analytical insights to support business decisions.

## Architecture

The solution follows the Medallion Architecture:

- **Bronze:** Raw data ingestion and Delta table creation.
- **Silver:** Data cleaning, standardization, transformation, and quality checks.
- **Gold:** Business-oriented aggregated tables for analytical reporting.

## Technologies

- Databricks
- Python
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Databricks Workflows
- Kaggle Dataset

## Project Structure

| Notebook | Description |
|---|---|
| 00_business_case | Business context and project objectives |
| 01_data_ingestion | Source data ingestion |
| 02_bronze_layer | Raw data processing |
| 03_silver_layer | Data cleaning and transformation |
| 04_gold_layer | Analytical data modeling |
| 05_business_analysis | Business questions and insights |
| 06_data_validation | Data quality and pipeline validation |

## Data Processing Results

- 180,519 order records processed in the Silver layer.
- 46 columns retained after transformation.
- 4 analytical tables created in the Gold layer.
- 6 tasks configured in Databricks Workflows.

### Gold Tables

- `gold_logistics_performance`
- `gold_regional_performance`
- `gold_sales_trends`
- `gold_customer_profitability`

## Key Business Insights

- First Class shipping showed a 100% late delivery rate in the analyzed data.
- Second Class showed a 79.93% late delivery rate.
- Western Europe generated approximately 589K in sales.
- September 2017 recorded the highest monthly sales.
- August 2017 recorded the highest monthly benefit.

These findings demonstrate how data engineering pipelines can transform operational data into actionable business insights.

## Workflow Orchestration

A Databricks Workflow was configured with six sequential tasks:

`data_ingestion → bronze_layer → silver_layer → gold_layer → business_analysis → data_validation`

All six tasks completed successfully in the project execution.

## Project Purpose

This project demonstrates practical knowledge of data engineering concepts, including data ingestion, distributed transformations, layered data architecture, data quality, analytical modeling, and workflow orchestration.

**Dataset:** DataCo Smart Supply Chain – Kaggle.

**Disclaimer:** LogiTrack Global is a fictional business scenario created for educational and practical purposes.
