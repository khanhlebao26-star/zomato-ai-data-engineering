# Zomato AI Data Engineering — End-to-End Project

**A batch data pipeline that transforms Zomato-style food delivery data into analytics and AI-powered review experiences.**

![Architecture](docs/architecture.png)

> Raw CSV files and credentials are excluded from Git. See the data and configuration sections before running the project.

## Contents

- [Overview](#overview)
- [What the project builds](#what-the-project-builds)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Data files](#data-files)
- [How the pipeline works](#how-the-pipeline-works)
- [AI applications](#ai-applications)
- [Setup and running](#setup-and-running)
- [Configuration](#configuration)
- [Current limitations](#current-limitations)

## Overview

This project demonstrates a batch data engineering workflow for food delivery data. Local CSV files are uploaded to Amazon S3, loaded into Snowflake, transformed with dbt, and orchestrated with Apache Airflow.

The project also includes three AI applications powered by the Gemini API:

- Review enrichment that classifies review sentiment and topic.
- A retrieval-augmented review chat application.
- A text-to-SQL application for asking questions about warehouse data.

The AI scripts use the OpenAI-compatible Python client configured to call Google's Gemini API.

## What the project builds

| Layer          | Technology                         | Purpose                                                          |
| -------------- | ---------------------------------- | ---------------------------------------------------------------- |
| Source data    | CSV files                          | Restaurant, user, food, menu, order, order item, and review data |
| Object storage | Amazon S3                          | Stores CSV files under `raw/<table>/` prefixes                   |
| Raw warehouse  | Snowflake `ZOMATO.RAW`             | Loads CSV data using Snowflake stages and `COPY INTO`            |
| Staging        | dbt and Snowflake `ZOMATO.STAGING` | Cleans, casts, and standardizes source data                      |
| Marts          | dbt and Snowflake `ZOMATO.MARTS`   | Builds dimensions, facts, and business reporting models          |
| Orchestration  | Apache Airflow                     | Runs raw loading, dbt transformations, and review enrichment     |
| AI             | Gemini API and Streamlit           | Enriches reviews and provides review chat and text-to-SQL apps   |

## Technology stack

- Python
- pandas and NumPy
- Amazon S3
- Snowflake
- dbt with `dbt-snowflake`
- Apache Airflow 3 with Docker Compose
- Streamlit
- Google Gemini API through the OpenAI-compatible API client

## Repository structure

```text
.
├── ai/
│   ├── enrich_reviews.py          # Gemini-powered review classification
│   ├── rag_chat.py                # Chat with reviews using embeddings and retrieval
│   ├── text_to_sql.py             # Natural language questions translated to SQL
│   └── review_embeddings.parquet  # Local embedding cache
├── airflow/
│   ├── dags/
│   │   └── zomato_batch.py        # Daily batch DAG
│   ├── dbt_profiles/
│   │   └── profiles.yml           # dbt Snowflake connection profile
│   ├── Dockerfile
│   └── docker-compose.yaml
├── data/                          # Local CSV data; excluded from Git
├── docs/
│   └── architecture.png
├── snowflake/
│   ├── 01_setup.sql
│   ├── 02_storage_integration.sql
│   ├── 03_stage_and_formats.sql
│   ├── 04.raw_table.sql
│   └── 05_copy_into.sql
├── zomato/
│   ├── macros/
│   ├── models/
│   │   ├── staging/
│   │   └── marts/
│   └── dbt_project.yml
├── .gitignore
└── README.md
```

## Data files

The CSV files are stored locally under `data/` and are not committed to Git because of their size.

Expected local files:

```text
data/
├── food.csv
├── menu.csv
├── order_items.csv
├── orders.csv
├── restaurant.csv
├── reviews.csv
└── users.csv
```

Obtain the dataset separately and place the files under `data/` using these filenames. The repository does not currently include a public dataset download link.

Upload each CSV to its corresponding S3 prefix:

| Local file        | S3 prefix used by the load scripts |
| ----------------- | ---------------------------------- |
| `restaurant.csv`  | `raw/restaurants/`                 |
| `users.csv`       | `raw/users/`                       |
| `food.csv`        | `raw/food/`                        |
| `menu.csv`        | `raw/menu/`                        |
| `orders.csv`      | `raw/orders/`                      |
| `order_items.csv` | `raw/order_items/`                 |
| `reviews.csv`     | `raw/reviews/`                     |

The S3 folder for restaurants is named `restaurants/`, even though the local CSV filename is `restaurant.csv`.

## How the pipeline works

### 1. Prepare and upload source data

Place the seven CSV files in `data/`, create an S3 bucket, and upload each file to its matching `raw/<table>/` prefix.

### 2. Configure Snowflake access to S3

Run `snowflake/01_setup.sql` and `snowflake/02_storage_integration.sql` in Snowflake. The storage integration requires an AWS IAM role and an S3 bucket. Replace the SQL placeholders with values from your own AWS and Snowflake accounts.

The repository does not currently contain a separate `aws/iam/` directory, so the AWS IAM role and policy must be configured in your AWS account.

### 3. Create the stage and raw tables

Run the Snowflake scripts in order:

1. `snowflake/03_stage_and_formats.sql`
2. `snowflake/04.raw_table.sql`
3. `snowflake/05_copy_into.sql`

The copy script loads CSV files from the S3 stage into `ZOMATO.RAW`.

### 4. Transform data with dbt

The dbt project contains staging models and mart models.

The staging models clean and standardize the raw sources. The mart models build dimensions, facts, and reporting models for questions such as:

- Daily city revenue, GMV, average order value, and cancellation rate.
- Restaurant performance.
- Delivery service levels by city and order hour.
- Review insights.

From PowerShell, run dbt from the project directory:

```powershell
cd .\zomato
dbt debug --profiles-dir ..\airflow\dbt_profiles
dbt build --exclude tag:ai --profiles-dir ..\airflow\dbt_profiles
cd ..
```

The dbt profile reads Snowflake credentials from environment variables. The project uses the `DBT_ROLE` role and `ZOMATO_WH` warehouse as configured in `airflow/dbt_profiles/profiles.yml`.

### 5. Orchestrate the batch workflow with Airflow

The DAG in `airflow/dags/zomato_batch.py` runs these tasks in order:

```text
reload_raw
    → dbt_build_core
    → enrich_reviews
    → dbt_build_ai
```

To start Airflow:

```powershell
cd .\airflow
docker compose build
docker compose up -d
```

Open [http://localhost:8080](http://localhost:8080). The local Compose configuration creates an `admin` account with an `admin` password; change these before using Airflow outside a local development environment.

### 6. Run the AI applications

The AI scripts require Snowflake connection settings and a Gemini API key. Install the Python packages used by the scripts in your Python environment, then run from the `ai/` directory so its local `.env` can be loaded:

```powershell
cd ..\ai
python .\enrich_reviews.py
streamlit run .\rag_chat.py
streamlit run .\text_to_sql.py
```

`enrich_reviews.py` writes sentiment, topic, key issue, model, and timestamp fields to `ZOMATO.AI.REVIEW_ENRICHED`.

`rag_chat.py` retrieves similar reviews and generates answers grounded in the retrieved review text.

`text_to_sql.py` generates Snowflake `SELECT` queries from natural-language questions and applies a basic SQL keyword guard before running a query.

## Configuration

Do not commit `.env` files, API keys, Snowflake passwords, or other credentials.

The standalone AI scripts read these settings from `ai/.env`:

```text
GEMINI_API_KEY=
SNOWFLAKE_ACCOUNT=
SNOWFLAKE_USER=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_WAREHOUSE=
SNOWFLAKE_DATABASE=ZOMATO
SNOWFLAKE_SCHEMA=MARTS
```

The Airflow Compose project reads settings from `airflow/.env`. The Airflow configuration and AI scripts currently use different environment variable names for the model API key: Compose passes `OPENAI_API_KEY`, while the Python scripts read `GEMINI_API_KEY`. The review enrichment script also expects Snowflake warehouse, database, and schema environment variables that are not currently forwarded by the Compose file. Align these variables before running the AI enrichment task through Airflow.

The Airflow and AI `.env` files are local configuration files. Create them on your machine; never commit them.

## Current limitations

- The large CSV dataset is excluded from Git, and this repository does not currently provide a public download link.
- The AWS IAM role and policy needed for the Snowflake storage integration are not stored in this repository.
- The Airflow Compose environment needs to pass the Gemini and Snowflake settings expected by the AI enrichment script before the complete AI-enabled DAG can run as configured.
- The AI text-to-SQL guard is a basic keyword check, not a complete SQL security layer.
- AI output and review classifications should be treated as exploratory results and reviewed before business use.
