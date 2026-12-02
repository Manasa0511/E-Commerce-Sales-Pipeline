# E-Commerce Sales Data Engineering Pipeline
An end-to-end data engineering project that ingests daily e-commerce order files, cleans and validates them, and produces business-ready sales analytics and dashboards using Medallion Architecture (Bronze → Silver → Gold) on Databricks.

<img width="603" height="694" alt="Architecture" src="https://github.com/user-attachments/assets/b9c7cbf8-274b-43ab-899c-8a86dfd8edae" />

## Table of Contents

### 1. Project Overview

### 2. Tech Stack

### 3. Repository Structure

### 4. Source Data

### 5. Pipeline Layers

### 6. Data Quality Rules

### 7. Pipeline Execution

### 8. Dashboards

### 9. How to Run

### 10. Key Learnings

### 11. Future Improvements

### 12. Author

## Project Overview
Daily order-export CSV files land in a Unity Catalog volume. The pipeline:

Ingests them incrementally with Auto Loader and keeps the raw data untouched (Bronze)

Cleans, types and validates the records, sending invalid rows to a rejected table with reasons (Silver)

Aggregates orders into business metrics by city, category, product, payment mode and order status (Gold)

Visualizes the results in dashboards for sales, products, payments and the order lifecycle

The pipeline is built with Lakeflow Spark Declarative Pipelines (SDP) using Python/PySpark.
