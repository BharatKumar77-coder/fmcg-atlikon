# FMCG Atlikon Data Engineering Pipeline

This repository implements a Databricks-based data engineering workflow for FMCG business data. It ingests raw CSV files from a child company, processes them through a  bronze-to-silver-to-gold medallion architecture, and merges the resulting monthly fact data into a parent-company gold mart for analytics and reporting.

The pipeline is designed to handle both full-load and incremental processing for dimensions and facts, with explicit data quality rules, Delta Lake storage, and merge-based updates that make it suitable for production-style batch workloads.

## ✨ Key Features

- Bronze, silver, and gold processing layers for customers, products, pricing, and orders
- Full-load and incremental fact ingestion with staging tables and merge logic
- Data cleaning and standardization for customer names, city values, product categories, prices, and dates
- Delta Lake tables with change data feed support for reliable batch pipelines
- Parent-child data consolidation so child-order data is rolled up into monthly gold facts
- SQL-based analytics view for enriched sales reporting over date, customer, product, and price dimensions

## 📦 Tech Stack

- Python
- PySpark / Apache Spark SQL
- Delta Lake
- Databricks notebooks
- SQL
- AWS S3 for raw data storage
- Unity Catalog / Spark catalog-based table management

## ⚙️ Prerequisites & Requirements

Before running this project, ensure the following are available:

- A Databricks workspace with a Spark cluster that supports Delta Lake
- Access to the source data bucket and paths used by the notebooks, such as:
  - customers
  - products
  - gross_price
  - orders
- Appropriate AWS credentials or cluster-level access for the target S3 location
- A catalog/schema setup compatible with the notebook logic, including the `fmcg` catalog and `bronze`, `silver`, and `gold` schemas
- Python 3.8+ if you want to run any of the logic locally outside Databricks

## 🛠️ Installation & Setup

This project is notebook-driven rather than a web application, so there is no separate development server to start. The workflow is launched by running the notebooks in order on a Databricks cluster.

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd fmcg-atlikon
```

### 2. Create a Python environment (optional for local experimentation)

```bash
python -m venv .venv
source .venv/bin/activate
# On Windows: .venv\Scripts\activate
pip install pyspark delta-spark
```

### 3. Configure your Databricks environment

Set the environment variables and notebook paths to match your workspace:

```bash
export S3_BASE_PATH=s3://aws-sportbar-dp
export DATABRICKS_NOTEBOOK_PATH=/Workspace/Users/<your-user>/consolidated_pipeline
```

If your environment differs from the hard-coded paths in the notebooks, update the S3 bucket path and the `%run` workspace path accordingly.

### 4. Upload and run the notebooks

Copy the folders under `notebooks/` into your Databricks workspace and run the scripts in this order:

```bash
# Setup
notebooks/1_setup/setup_catalogs.py
notebooks/1_setup/dim_date_table_creation.py

# Dimensions
notebooks/2_dimension_data_processing/1_customer_data_processing.py
notebooks/2_dimension_data_processing/2_products_data_processing.py
notebooks/2_dimension_data_processing/3_pricing_data_processing.py

# Facts
notebooks/3_fact_data_processing/1_full_load_fact.py
# or for incremental processing
notebooks/3_fact_data_processing/2_incremental_load_fact.py
```

## 🏃 Usage Guide

### Run the full-load fact pipeline

Use the full-load notebook when you want to ingest the entire order history and build or refresh the parent gold fact table.

### Run the incremental fact pipeline

Use the incremental notebook when new order files arrive in the landing directory. It writes the incoming data into a staging table, processes it, and merges the results into the existing gold fact table.

### Example SQL query

Once the pipeline has run, you can query the enriched analytics view:

```sql
SELECT *
FROM fmcg.gold.vw_fact_orders_enriched
LIMIT 20;
```

### Notebook widgets

Several notebooks use Databricks widgets such as `catalog` and `data_source`. These let you switch between target catalogs or data sources without editing the code directly.

## 🗂️ Project Structure

```text
fmcg-atlikon/
├── architecture/
│   └── project_architecture.png
├── datasets/
│   ├── 1_parent_company/
│   └── 2_child_company/
├── notebooks/
│   ├── 1_setup/
│   │   ├── setup_catalogs.py
│   │   ├── utilities.py
│   │   └── dim_date_table_creation.py
│   ├── 2_dimension_data_processing/
│   │   ├── 1_customer_data_processing.py
│   │   ├── 2_products_data_processing.py
│   │   └── 3_pricing_data_processing.py
│   └── 3_fact_data_processing/
│       ├── 1_full_load_fact.py
│       └── 2_incremental_load_fact.py
├── screenshots/
├── sql/
│   ├── denormalise_table_query_fmcg.txt
│   └── add parental_incremental_update to fact_orders in gold.txt
└── README.md
```

## 🤝 Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch for your changes.
3. Keep transformations, business rules, and notebook ordering clearly documented.
4. Submit a pull request with a concise summary of the change and any relevant screenshots or sample outputs.

Please open an issue for bug reports, schema changes, or workflow improvements.


