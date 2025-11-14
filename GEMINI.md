# Project Overview

This is a dbt (data build tool) project designed for data transformation. It utilizes dbt to define and manage data models, which are primarily written in SQL. The project integrates with a PostgreSQL database for data processing and storage, as indicated by the `dbt_profiles/profiles.yml` configuration and the Docker image used in the `Jenkinsfile`. The project's architecture involves dbt models transforming raw data into structured, analysis-ready datasets. A Jenkins pipeline is configured for continuous integration and continuous deployment (CI/CD), automating the execution of dbt commands.

# Building and Running

The project can be built and run using the dbt CLI commands.

*   **Run all dbt models:**
    ```bash
    dbt run
    ```
*   **Run a specific dbt model:**
    ```bash
    dbt run --select <model_name>
    ```
    (Replace `<model_name>` with the actual name of the dbt model, e.g., `my_first_dbt_model`).
*   **Run dbt tests:**
    ```bash
    dbt test
    ```

Automated runs are managed through a Jenkins pipeline, which can execute all models or specific models based on parameters.

# Development Conventions

The project adheres to the following development conventions:

*   **dbt Best Practices:** Models are organized within the `models/` directory, and `schema.yml` files are used for model documentation and data tests (e.g., `unique`, `not_null`).
*   **CI/CD:** A Jenkins pipeline (`Jenkinsfile`) is in place to automate the build, test, and deployment processes for dbt models.
*   **Code Quality:**
    *   Emphasis on simplicity, readability, and maintainability.
    *   Adherence to software engineering best practices, including modularity and security.
    *   Functions and modules are focused and concise.
    *   Documentation is maintained for new functions, modules, and significant changes.
    *   Consistent coding style with existing project code.
*   **Version Control:**
    *   Build artifacts, dependency directories, cache, and tooling metadata directories are excluded via `.gitignore`.
    *   `.gitignore` is updated when new tools or dependencies are added.
*   **Testing:**
    *   Unit tests are written for components, and higher-level tests are implemented where appropriate.
    *   When fixing broken tests, the preference is to adapt tests to expected behavior rather than modifying code to pass tests.
