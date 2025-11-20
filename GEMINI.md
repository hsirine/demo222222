# Project Overview

This is a dbt (data build tool) project designed for data transformation and modeling. It leverages SQL for defining data models and transformations, with PostgreSQL as the underlying data warehouse (inferred from `dbt_profiles/profiles.yml` and the Jenkinsfile's Docker image). The project adheres to dbt's standard directory structure, organizing data models, analyses, tests, seeds, macros, and snapshots. Continuous Integration/Continuous Deployment (CI/CD) is managed through Jenkins.

# Building and Running

The following commands are used for building, running, and testing the dbt project:

*   **`dbt run`**: Executes all data models defined in the project.
*   **`dbt test`**: Runs all tests to ensure data quality and integrity.
*   **`dbt run --select <model_name>`**: Executes a specific dbt model.
*   **`dbt clean`**: Removes compiled artifacts and temporary files from the project.

# Development Conventions

*   **Model Materialization**: Models are configured to be materialized as views by default, as specified in `dbt_project.yml`. This can be overridden to `table` or other materialization strategies within individual model SQL files using `{{ config(materialized='table') }}`.
*   **Testing**: Data quality tests, such as `unique` and `not_null` constraints, are defined within `schema.yml` files for dbt models.
*   **CI/CD**: The project utilizes Jenkins for automated CI/CD pipelines, as configured in the `Jenkinsfile`. A custom Docker image (`mouadh07/dbt-custom:1.9`) is used for dbt execution within the Jenkins environment.
*   **Coding Guidelines**: General coding principles, including understanding context, prioritizing simplicity and readability, adhering to best practices, maintaining documentation, ensuring consistent coding style, and thorough testing, are outlined in `CLAUDE.md`. These guidelines emphasize writing unit tests for components and adapting tests to expected behavior when fixing failures.
