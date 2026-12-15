# End-to-End dbt Project: Netflix (MovieLens) Analytics on Snowflake
 
An end-to-end **ELT** project that uses **dbt Core** on **Snowflake** to turn raw MovieLens movie-rating data into a tested, documented analytics model. It covers the main dbt features: layered data modelling, materializations (including **incremental** models), **snapshots (SCD Type 2)**, **packages**, **generic and singular tests**, **macros**, **analyses** and **auto-generated documentation with lineage**.
 
> 📄 The full step-by-step walkthrough, with screenshots of every step, is in the Word document in this repository.
 
---
 
## Architecture
 
```mermaid
flowchart LR
    A[MovieLens CSV files] -->|snowsql PUT| B[Snowflake internal stage<br/>MOVIELENS.RAW.NETFLIX]
    B -->|COPY INTO| C[RAW layer<br/>raw_* tables]
    C -->|dbt| D[Staging models<br/>src_*]
    D -->|dbt| E[Dimension & fact models<br/>dim_* / fct_*]
    D -->|dbt snapshot| F[Snapshots<br/>SCD Type 2]
    E --> G[BI tools / analyses]
```
 
**Why ELT with dbt?** The raw data is loaded into the warehouse first. All transformation then happens inside Snowflake as version-controlled, modular SQL, with testing, documentation and lineage built in.
 
**Loading note:** the reference architecture uses Amazon S3 and an external stage. In this build the CSV files were uploaded to a Snowflake **internal stage** with **SnowSQL `PUT`**, because the Snowsight UI upload is limited to 250 MB per file and `genome-scores.csv` alone is about 320 MB.
 
---
 
## Data Source
 
[MovieLens](https://grouplens.org/datasets/movielens/) data loaded into `MOVIELENS.RAW`:
 
| Raw table | Content |
|---|---|
| `raw_movies` | Movie titles and genres |
| `raw_ratings` | User ratings, with timestamps |
| `raw_tags` | User-applied tags, with timestamps |
| `raw_genome_scores` | Movie–tag relevance scores |
| `raw_genome_tags` | Tag dictionary |
| `raw_links` | IMDb / TMDb IDs |
 
---
 
## dbt Project Structure
 
```
netflix/
├── models/
│   ├── staging/
│   │   ├── src_movies.sql
│   │   ├── src_ratings.sql
│   │   ├── src_tags.sql
│   │   ├── src_genome_scores.sql
│   │   ├── src_genome_tags.sql
│   │   └── src_links.sql
│   ├── dim/
│   │   ├── dim_movies.sql
│   │   ├── dim_users.sql
│   │   └── dim_genome_tags.sql
│   ├── fact/
│   │   ├── fct_ratings.sql          # incremental model
│   │   └── fct_genome_scores.sql
│   └── schema.yml                   # descriptions + generic tests
├── snapshots/
│   └── snap_tags.sql                # SCD Type 2 on user tags
├── tests/
│   └── relevance_score_test.sql     # singular test
├── macros/
│   └── no_null_in_columns.sql       # reusable test macro
├── analyses/
│   └── movie_analysis.sql
└── packages.yml                     # dbt_utils
```
 
---
 
## Features Implemented
 
### 1. Layered modelling
- **Staging (`src_*`)**: one model per raw table, which renames columns to a consistent `snake_case` (for example `movieid → movie_id`).
- **Dimensions and facts**: models reference each other with `{{ ref() }}`, which builds the dependency graph automatically. For example, `dim_genome_tags` standardises tag names with `INITCAP(TRIM(tag))`.
 
### 2. Incremental model
`fct_ratings` processes only new ratings on each run:
 
```sql
{{ config(materialized = 'incremental', on_schema_change = 'fail') }}
 
select user_id, movie_id, rating, rating_timestamp
from {{ ref('src_ratings') }}
where rating is not null
{% if is_incremental() %}
  and rating_timestamp > (select max(rating_timestamp) from {{ this }})
{% endif %}
```
 
### 3. Snapshot (SCD Type 2)
`snap_tags` tracks changes to user tags with the `timestamp` strategy, keyed on a surrogate key from `dbt_utils.generate_surrogate_key`, and with `invalidate_hard_deletes = True`.
 
To verify it, I updated a tag in the source and ran `dbt snapshot` again. The snapshot then held both versions: the old row closed with `dbt_valid_to`, and the new row current.
 
### 4. Packages
```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.0
```
Installed with `dbt deps`.
 
### 5. Testing
- **Generic tests** in `schema.yml`: `not_null` on key columns, and a `relationships` test (`fct_ratings.movie_id → dim_movies.movie_id`).
- **Singular test**: `relevance_score_test.sql` fails if any genome relevance score is `<= 0`.
- **Custom macro test**: `no_null_in_columns(model)` loops over every column of a model and returns any row that contains a NULL.
 
```sql
{% macro no_null_in_columns(model) %}
    SELECT * FROM {{ model }} WHERE
    {% for col in dbt_utils.get_filtered_columns_in_relation(model) %}
        {{ col }} IS NULL OR
    {% endfor %}
    FALSE
{% endmacro %}
```
 
**Result:** `dbt test` → `PASS=13 WARN=0 ERROR=0 SKIP=0 TOTAL=13`
 
### 6. Documentation and lineage
```bash
dbt docs generate
dbt docs serve
```
This builds a local documentation site with model and column descriptions, plus the full lineage graph from sources to final models.
 
### 7. Analyses
`analyses/movie_analysis.sql` returns the top 20 movies by average rating, counting only movies with more than 100 ratings. `dbt compile` turns it into plain SQL that can be run directly in Snowflake.
 
---
 
## Getting Started
 
```bash
# 1. Create and activate a virtual environment
virtualenv venv
venv\Scripts\activate            # Windows
 
# 2. Install dbt for Snowflake
pip install dbt-snowflake==1.9.0
 
# 3. Create the profile folder and initialise the project
mkdir %userprofile%\.dbt
dbt init netflix                 # enter your Snowflake connection details when prompted
 
# 4. Install packages, build and test
cd netflix
dbt deps
dbt run
dbt snapshot
dbt test
dbt docs generate && dbt docs serve
```
 
> Connection details are stored in `~/.dbt/profiles.yml`, outside the repository. Never commit that file.
 
---
 
## Tech Stack
**dbt Core 1.9** (`dbt-snowflake`) · **Snowflake** · **SnowSQL** · **dbt_utils** · **Jinja** · **SQL** · **Python virtualenv** · **VS Code**
 
