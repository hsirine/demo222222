# Project Overview

This is a dbt (data build tool) project named 'demo'. Its purpose is to transform data within a data warehouse using SQL-based models.

## Technologies

*   **dbt (data build tool):** Used for data transformation and modeling.
*   **SQL:** The primary language for defining data models.
*   **PostgreSQL:** The database type configured for the 'dev' target in `dbt_profiles/profiles.yml`.

## Architecture

The project adheres to the standard dbt project structure, including:
*   `models/`: Contains SQL files that define data transformations.
*   `analyses/`: For ad-hoc SQL queries.
*   `tests/`: For data quality tests.
*   `seeds/`: For CSV files that dbt can load into the data warehouse.
*   `macros/`: For reusable SQL snippets.
*   `snapshots/`: For slowly changing dimension tables.

Models are configured in `dbt_project.yml` and `schema.yml`, allowing for materialization strategies and data tests.

# Building and Running

The following commands are used to interact with the dbt project:

*   **`dbt run`**: Executes all models defined in the project, creating or updating tables/views in the data warehouse.
*   **`dbt test`**: Runs tests defined in `schema.yml` against the models to ensure data quality and integrity.

# Development Conventions

*   **Model Materialization:** Models can be materialized as `view` (default for `models/example/` in `dbt_project.yml`) or `table` (as overridden in `models/example/my_first_dbt_model.sql`).
*   **Data Testing:** Data tests, such as `unique` and `not_null`, are defined in `schema.yml` to enforce data quality constraints on model columns.
*   **Project Naming:** Project names follow a convention of lowercase characters and underscores.
