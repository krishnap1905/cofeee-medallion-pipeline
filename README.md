# Coffee Sales Medallion Pipeline

An end-to-end Bronze / Silver / Gold lakehouse pipeline on Databricks (Free Edition), built with PySpark, Spark SQL and Delta Lake, and orchestrated by a multi-task Databricks Workflows job.

## Architecture

    coffee_sales.csv (Unity Catalog volume)
            |
            v
      bronze_sales            raw data as received + load_ts + source_file
            |
            v
      silver_sales            typed, tidied, de-duplicated
      silver_rejected         rows that failed validation (kept, not deleted)
            |
            v
      gold_sales_by_city
      gold_sales_by_category
      gold_sales_by_segment   business-ready aggregates

## Layers

| Layer  | What it does |
|--------|--------------|
| Bronze | Reads the CSV with every column as a string (no assumptions), adds load timestamp and source file metadata, writes a Delta table. |
| Silver | Casts types, trims and standardises store names, removes duplicate orders, computes revenue, and quarantines rows with a missing quantity. |
| Gold   | Spark SQL aggregations of orders, units and revenue by city, product category and customer segment. |

## Data quality results

The dataset is synthetic (300 orders) with problems planted on purpose, so each layer can be checked against known defects.

| Step | Rows |
|------|------|
| Bronze (as received) | 308 |
| Duplicate orders removed | 8 |
| Rejected (blank quantity) | 12 |
| Clean silver_sales | 288 |

Counts reconcile: 308 = 288 + 12 + 8.

## Notebooks

| Notebook | Purpose |
|----------|---------|
| practice | Creates the schema and volume and generates the sample CSV |
| bronze_coffee | Raw ingestion to Delta |
| silver_coffee | Cleaning, de-duplication, rejected-row handling |
| gold_coffee | Aggregate tables |

A Databricks Workflows job runs bronze -> silver -> gold, with each task depending on the one before it.

## How to run

1. Run `practice` once to create `workspace.practice_coffee` and the sample file.
2. Run the three notebooks in order, or create a job with three dependent notebook tasks.
3. Query the `gold_coffee` tables in `workspace.practice_coffee`.

All writes use overwrite / CREATE OR REPLACE, so re-running the pipeline gives the same result.

## Skills demonstrated

Medallion architecture, PySpark, Spark SQL, Delta Lake, data quality handling (nulls, duplicates, quarantine table), Databricks Workflows, Unity Catalog volumes.
