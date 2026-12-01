<p align="center">
  <img src="assets/banner.png" alt="Crypto ETL Pipeline" width="100%">
</p>

# Crypto ETL Pipeline

A small Python ETL pipeline that pulls the top 100 cryptocurrencies from the CoinGecko API, cleans and enriches them with pandas, and appends them to a PostgreSQL fact table, with an optional Airflow DAG to run it daily.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Why it exists

CoinGecko's `/coins/markets` endpoint only returns a point-in-time snapshot. This pipeline turns those snapshots into a queryable price history: each run appends one row per coin to `fact_coin_price`, so you can trend prices and volatility over time with plain SQL. It is also a compact, readable example of the extract, transform, load pattern with each stage in its own script.

## Features

- Extracts the top 100 coins by market cap from the public CoinGecko API (no API key needed)
- HTTP timeout plus automatic retries with backoff on 429 and 5xx responses
- Validates that the expected columns are present in the API response
- Rounds price fields, parses timestamps, and flags coins whose 24h move exceeds 10% (`is_volatile_24h`)
- Appends to PostgreSQL through SQLAlchemy, with credentials read from environment variables
- Idempotent DDL (`CREATE TABLE IF NOT EXISTS`) plus an index for per-coin time-series queries
- Airflow DAG that runs `extract >> transform >> load` daily with 2 retries

## Architecture

```mermaid
flowchart LR
    A[CoinGecko API<br/>/coins/markets] --> B[extract.py<br/>top 100 coins to CSV]
    B --> C[transform.py<br/>round prices, flag is_volatile_24h]
    C --> D[load.py<br/>SQLAlchemy append]
    D --> E[(PostgreSQL<br/>fact_coin_price)]
    F[Airflow DAG<br/>daily] -.orchestrates.-> B & C & D
```

| Stage | File | What it does |
|-------|------|--------------|
| Extract | `extract.py` | Calls `/coins/markets` (USD, ordered by market cap, 24h and 7d change), keeps 9 columns, writes `top_coins.csv`. |
| Transform | `transform.py` | Parses `last_updated`, renames the 7d column to `price_change_percentage_7d`, rounds price and percent fields to 2 decimals, derives `is_volatile_24h` (abs 24h change > 10%), writes `top_coins_transformed.csv`. |
| Load | `load.py` | Appends `top_coins_transformed.csv` to `fact_coin_price` with `pandas.to_sql`. |

Stages hand off through CSV files in the current working directory.

## Tech stack

Python, pandas, requests, SQLAlchemy, psycopg2, python-dotenv, PostgreSQL, Apache Airflow (optional, not in `requirements.txt`).

## Setup and run

Tested with Python 3.11. The pinned `pandas==2.2.2` has no wheels for Python 3.13 or newer, so use 3.9 to 3.12.

```bash
git clone https://github.com/nitesht2/crypto-etl-pipeline.git
cd crypto-etl-pipeline

python3.11 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Extract and transform need no credentials:

```bash
python extract.py     # writes top_coins.csv (100 rows)
python transform.py   # writes top_coins_transformed.csv
```

Load and the sanity check need a running PostgreSQL database. Copy the template and fill in your own values (`.env` is git-ignored):

```bash
cp .env.example .env
psql -d crypto_db -f sql/schema.sql   # create the table once

python load.py        # appends to fact_coin_price
python test_query.py  # prints the 5 most recent rows
```

If a required variable is missing, `db.py` exits with a message naming it.

### Configuration

| Variable | Required | Default |
|----------|----------|---------|
| `DB_USER` | yes | |
| `DB_PASS` | yes | |
| `DB_NAME` | yes | |
| `DB_HOST` | no | `localhost` |
| `DB_PORT` | no | `5432` |

### Scheduling with Airflow

[`dags/crypto_etl_dag.py`](dags/crypto_etl_dag.py) defines the `crypto_etl` DAG (`@daily`, `catchup=False`, 2 retries, 5 minute delay). It imports `extract`, `transform`, `load` and `db` from the repo root, so copying only the DAG file is not enough: put the repo root on the scheduler's `PYTHONPATH` (or copy those modules next to the DAG). The `schedule=` argument needs Airflow 2.4 or newer. Intermediate CSVs are written to the worker's working directory.

## Data model

`fact_coin_price`, one row per coin per run (see [`sql/schema.sql`](sql/schema.sql)):

| Column | Type | Description |
|--------|------|-------------|
| `id` | text | CoinGecko coin id (e.g. `bitcoin`) |
| `symbol` | text | ticker (e.g. `btc`) |
| `name` | text | display name |
| `current_price` | numeric | price in USD |
| `market_cap` | bigint | market capitalization |
| `total_volume` | bigint | 24h trading volume |
| `price_change_percentage_24h` | numeric | % price change, 24h |
| `price_change_percentage_7d` | numeric | % price change, 7d |
| `is_volatile_24h` | boolean | true when abs 24h change > 10% |
| `last_updated` | timestamptz | source timestamp from the API |
| `loaded_at` | timestamptz | when the row was written (defaults to `now()`) |

Example queries:

```sql
-- Most volatile coins in the latest run
SELECT name, price_change_percentage_24h
FROM fact_coin_price
WHERE last_updated = (SELECT MAX(last_updated) FROM fact_coin_price)
  AND is_volatile_24h
ORDER BY ABS(price_change_percentage_24h) DESC
LIMIT 10;

-- Bitcoin's price over time
SELECT last_updated, current_price
FROM fact_coin_price
WHERE id = 'bitcoin'
ORDER BY last_updated;
```

## Project structure

```
crypto-etl-pipeline/
├── extract.py                  # CoinGecko API to top_coins.csv
├── transform.py                # clean and derive to top_coins_transformed.csv
├── load.py                     # append to PostgreSQL fact_coin_price
├── db.py                       # SQLAlchemy engine from env vars
├── test_query.py               # print the 5 most recent warehouse rows
├── dags/crypto_etl_dag.py      # Airflow DAG: extract >> transform >> load
├── sql/schema.sql              # fact_coin_price DDL and index
├── top_coins*.csv              # sample outputs from a May 2025 run
├── .env.example                # credential template
└── requirements.txt
```

## License

MIT, see [LICENSE](LICENSE).
