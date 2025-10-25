# Age of Empires 2 Project

## 1. Overview

The Age of Empires 2 (aoe2) project dashboard provides a comprehensive summary view of player and match statistics from the video game 'Age of Empires 2 DE'.  Data is automatically pulled and refreshed weekly in a PowerBI report, enabling in-depth analysis and data slicing/dicing.  The dashboard aims to answer questions such as:

* Who are the top performing players currently?
* What civilization should I counter-pick to maximize my chances of beating my opponent?
* How has my favorite civilization performed over time?

## 2. Features

* Automated weekly data extraction, loading, and transformation.
* Pipeline incorporates numerous tests to ensure high data quality.
* User-friendly dashboards for data and insights visualization.

## 3. Project Structure

### High level view

<img width="542" height="226" alt="aoe1" src="https://github.com/user-attachments/assets/140fd1a5-dfbf-4dfb-b933-bbc3ea95e2e5" />

### Pipeline DAG - project all

<img width="589" height="263" alt="aoe2" src="https://github.com/user-attachments/assets/5524e114-b742-4ad5-a7d9-041be736161c" />

### Pipeline DAG - dbt models

<img width="659" height="312" alt="aoe3" src="https://github.com/user-attachments/assets/0ec2dead-e82c-4323-b58d-465bcd635e4e" />

### Dimensional Model

<img width="554" height="351" alt="aoe4" src="https://github.com/user-attachments/assets/3f3ddc0a-ce87-4aad-921b-76211b241584" />

## 4. Dashboard Example

### Leaderboard

<img width="995" height="564" alt="aoe5" src="https://github.com/user-attachments/assets/ea2497cb-ed5e-4eb9-8031-f4c04be63c5f" />

### Counter-Civ picker

<img width="997" height="564" alt="aoe6" src="https://github.com/user-attachments/assets/d4558fc1-5619-4193-b599-4085de3e0e0e" />


### Civ Performance over time

<img width="993" height="562" alt="aoe7" src="https://github.com/user-attachments/assets/d158145b-dd4a-491a-a8df-40fe08d154d0" />


## 5. Tools

* **a) Python (Data Extract & Load)**
    * Custom-built modules (API data extraction)
    * Pydantic (schema validation)
    * Pytest (unit testing)
    * Logging & API retries (error handling)
* **b) Apache Airflow (Data Orchestration)**
    * Astronomer Cosmos library (via Docker container)
* **c) Snowflake (Data Warehouse)**
* **d) dbt core (Data Transformation)**
    * User-defined Macros
    * Seeds
    * User-defined Generic and Custom tests
    * `dbt_external_tables` package
    * SQL & Python models
    * Incremental modeling (performance optimization)
* **e) Git/Github Actions (Version Control)**
    * CI/CD pipeline (linting, testing, replication)
    * Slim CI (optimization)
    * Dev & Prod environments (software development)
* **f) PowerBI (Data Visualization)**
* **g) Other**
    * AWS S3 buckets (data storage)
    * Medallion architecture (logical data modeling)
    * Star Schema (dimensional data modeling)
    * `.env` & `config.yaml` files (Configuration as Code)
    * `README.md` files & Dbt docs (documentation)
    * `requirements.txt` (package management)

## 6. Project Methodology & Technical Details

### Data Extraction and Load

The data pipeline uses the ELT framework, extracting and loading data "as-is" from APIs into an AWS S3 bucket.  Data is sourced from two APIs:

1. **Aoestats.io API (`https://aoestats.io`)**
   This API provides historical player and match data.  Two endpoints are used: one for dataset metadata (JSON) and another for direct download of match and player data (Parquet).  Custom Python functions generate API endpoint strings, query the API, validate schemas using Pydantic, and load data into S3.

2. **Relic-link API (now WorldsEdge)**
   This unofficial community API provides the latest leaderboard data (JSON).  Due to a 100-row request limit, data is retrieved in chunks.  Each chunk is validated and loaded as a separate JSON file into S3 to avoid exceeding Snowflake's Variant column limit on ingestion to Snowflake External Tables.

Each API endpoint has dedicated Python scripts following a consistent template:

* a. Import functions from helper modules (`utils`, `filter`, `loader`).
* b. Ingest parameters from the configuration file.
* c. Establish an AWS S3 connection.
* d. Submit GET requests to retrieve data.
* e. Validate data against the expected schema (Pydantic).
* f. Load data into the S3 bucket.

Unit tests using `pytest` ensure function correctness. Airflow DAGs orchestrate script execution. An `all_project_dag.py` script runs all individual DAGs, including a `dbt_dag.py` for transformation steps.

### Data Transformation

Data transformation occurs in dbt on Snowflake, using the Medallion architecture (bronze -> silver -> gold). The gold layer uses a star schema optimized for visualization tools like PowerBI.  Each schema has a corresponding `_schema.yml` file for documentation.  Further details are available in `Medallion_README.md` under the dbt `models` folder.

### Workflow Environment

Development and production environments are separated using distinct S3 buckets (`dev`, `prod`) and Snowflake databases (`aoe_dev`, `aoe_prod`).  Dbt profiles switch between targets.  Production data is synced from development.

### Github Workflows

CI workflows (`ci.yaml`) on pull requests run linting (Black), `pytest`, and Slim CI for dbt. CD workflows (`cd.yaml`) on merge to main sync S3 data to `prod` and run Slim CI on production tables (`aoe_prod` db in Snowflake).

### Reducing Compute Costs

Date-driven directory structures in S3 enable delta loading in Snowflake, processing only new data. The dbt models on `dbt run` only process the date/date-range specified from the `load_master` control table.  Dbt's incremental models and Slim CI further minimize compute costs.

## 7. Future Direction

* Enhanced dbt testing (unit tests, improved thresholds).
* Data quality dashboards for dbt/Airflow runs.
* Improved Airflow failure notifications.
* Incorporating additional AOE data (civilization strengths/weaknesses, logos).
* Infrastructure as Code (IaC) for Snowflake/AWS.
* Migrating processing to AWS (managed Airflow, EC2).
* Utilizing RelicLink API for live data.

## 8. Miscellaneous

### Project Structure

```bash
├── Dockerfile
├── .env
├── README.md
├── requirements.txt
├── .github
│   └── workflows
│       ├── ci.yaml
│       └── cd.yaml
├── dags
│   ├── all_project_dag.py
│   ├── dbt_dag.py
│   ├── elt_metadata_dag.py
│   ├── elt_relic_api_dag.py
│   ├── elt_stat_matches_dag.py
│   ├── elt_stat_players_dag.py
│   └── set_load_master_dag.py
├── src
│   ├── __init__.py
│   ├── config.yaml
│   ├── elt_metadata.py
│   ├── elt_relic_api.py
│   ├── elt_stat_matches.py
│   ├── elt_stat_players.py
│   ├── project_tests.py
│   ├── set_load_master.py
│   ├── utils.py
│   ├── extract
│   │   ├── __init__.py
│   │   ├── filter.py
│   │   └── models.py
│   ├── load
│   │   ├── __init__.py
│   │   └── loader.py
│   └── transform
│       └── dbt_aoe
│           ├── dbt_project.yml
│           ├── package-lock.yml
│           ├── packages.yml
│           ├── profiles.yml.template
│           ├── analyses
│           ├── dbt_packages
│           │   └── dbt_external_tables
│           ├── macros
│           │   ├── deduplicate_by_key.sql
│           │   ├── filter_load.sql
│           │   └── generate_schema_name.sql
│           ├── models
│           │   ├── Medallion_README.md
│           │   ├── bronze
│           │   │   ├── bronze_schema.yml
│           │   │   ├── dim_date_br.py
│           │   │   ├── ext_table_schema.yml
│           │   │   ├── leaderboards_br.sql
│           │   │   ├── matches_br.sql
│           │   │   ├── players_br.sql
│           │   │   ├── statgroup_br.sql
│           │   │   ├── v_matches_raw.sql
│           │   │   ├── v_players_raw.sql
│           │   │   └── v_relic_raw.sql
│           │   ├── gold
│           │   │   ├── dim_civ.sql
│           │   │   ├── dim_date.sql
│           │   │   ├── dim_match.sql
│           │   │   ├── dim_player.sql
│           │   │   ├── fact_player_matches.sql
│           │   │   └── gold_schema.yml
│           │   └── silver
│           │       ├── matches_sr.sql
│           │       ├── player_leaderboard_stats_sr.sql
│           │       ├── player_match_sr.sql
│           │       └── silver_schema.yml
│           ├── seeds
│           │   ├── country_list.csv
│           │   └── seeds.yml
│           ├── snapshots
│           └── tests
│               ├── assert_countrys_mapped.sql
│               └── generic
│                   ├── test_recent_ldts.sql
│                   └── test_within_threshold.sql
```
