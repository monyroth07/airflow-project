# Airflow CoinCap ELT Project

An Apache Airflow project that extracts exchange data from the CoinCap API, writes it to CSV, validates the data, and optionally renders a Quarto dashboard.

## Features

- Daily `coincap_elt` DAG
- CoinCap exchange API data extraction
- CSV storage under `data/`
- Data completeness validation with `cuallee` and Polars
- Branching pipeline behavior for valid and invalid data
- Quarto dashboard rendering
- Local PostgreSQL metadata database
- Docker Compose development environment
- Automated DAG and code quality checks

## Architecture

The pipeline performs these steps:

1. `fetch_coincap_exchanges` calls `https://api.coincap.io/v2/exchanges`.
2. The response is written to `data/coincap_exchanges.csv`.
3. `check_data_quality` checks whether the `name` column is complete.
4. If validation passes, `generate_dashboard` runs Quarto from `visualization/dashboard.qmd`.
5. If validation fails, `stop_pipeline` ends the branch without rendering the dashboard.

The Docker environment includes:

- Apache Airflow 2.9.2 with `LocalExecutor`
- PostgreSQL 16 for the Airflow metadata database
- Airflow webserver on port `8080`
- Airflow scheduler
- Polars, Cuallee, Plotly, DuckDB, and Quarto

## Project Structure

```text
dags/                         Airflow DAG definitions
data/                         Extracted CSV data
tests/dags/                   DAG validity tests
containers/airflow/           Airflow image and Python dependencies
visualization/                Quarto dashboard source
logs/                         Airflow logs
plugins/                      Airflow plugins
terraform/                    Optional cloud infrastructure configuration
.github/workflows/            GitHub Actions CI configuration
docker-compose.yml            Local Airflow services
Makefile                      Setup, testing, and infrastructure commands
```

## Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose
- `make` on Linux/macOS or WSL
- Terraform only for infrastructure commands

## Quick Start

### With Docker Compose

Initialize Airflow and start the services:

```bash
docker compose up airflow-init
docker compose up --build -d
```

Open the Airflow UI:

<http://localhost:8080>

Default credentials:

```text
Username: airflow
Password: airflow
```

Enable the `coincap_elt` DAG in the UI, then trigger it manually or wait for the daily schedule.

### With Make

On Linux, macOS, or WSL:

```bash
make up
```

Stop the environment and remove containers, volumes, and images:

```bash
make down
```

Restart the environment:

```bash
make restart
```

Open a shell in the webserver container:

```bash
make sh
```

## Configuration

The following local defaults are defined in `docker-compose.yml`:

| Setting | Value |
| --- | --- |
| PostgreSQL database | `airflow` |
| PostgreSQL user/password | `airflow` / `airflow` |
| PostgreSQL port | `5432` |
| Airflow webserver port | `8080` |
| Airflow default user/password | `airflow` / `airflow` |
| CoinCap API | `https://api.coincap.io/v2/exchanges` |

The default generated CSV is:

```text
data/coincap_exchanges.csv
```

This file is mounted in the container at `/opt/airflow/data/coincap_exchanges.csv`.

## Data Quality

The completeness check validates that every value in the `name` column is present.

- Passing status: the dashboard branch runs.
- Failing status: the pipeline stops through `stop_pipeline`.

## Dashboard

The dashboard task renders:

```text
visualization/dashboard.qmd
```

The file must exist before the dashboard branch can run successfully. Quarto is installed automatically in the Airflow container image.

## Testing and Code Quality

Run the complete CI target inside Docker:

```bash
make ci
```

Individual targets:

```bash
make pytest    # Run pytest DAG validity tests
make format    # Format Python files with Black
make isort     # Sort Python imports
make type      # Run mypy
make lint      # Run flake8 on DAG files
```

The current pytest check verifies that:

- The Airflow DAG bag loads without import errors.
- Exactly one DAG is discovered.

Run a test command directly without Make:

```bash
docker exec webserver pytest -p no:warnings -v /opt/airflow/tests
```

## GitHub Actions

The CI workflow runs on pull requests. It spins up the Docker environment with `make up` and executes `make ci`, including formatting, import sorting, type checking, linting, and pytest.

## Optional Infrastructure

Terraform commands are available through the Makefile:

```bash
make tf-init
make infra-up
make infra-config
make infra-down
```

Use these commands only after configuring Terraform files and credentials under `terraform/`.

## Troubleshooting

### Permission errors

Set directory permissions with:

```bash
make perms
```

### Port 8080 is already in use

Stop the process or container using port `8080`, or change the `8080:8080` mapping in `docker-compose.yml`.

### The DAG has import errors

Inspect scheduler logs:

```bash
docker compose logs airflow-scheduler
```

Or open `/opt/airflow/logs` in the local `logs/` directory.

### The dashboard task fails

Confirm that `visualization/dashboard.qmd` exists and that the Quarto executable is available inside the container:

```bash
docker exec webserver quarto --version
```