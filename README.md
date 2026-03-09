# MLflow Quickstart (Docker + Scikit-learn)

This repository contains:
- An MLflow tracking server setup via Docker Compose.
- A sample Python training script that logs parameters, metrics, and a model to MLflow.

## Project Layout

- `logistic_regression.py`: Example training run that logs to MLflow (`RandomForestRegressor`).
- `docker-compose/docker-compose.yml`: MLflow server and bucket bootstrap container.
- `docker-compose/.env_example`: Environment template for MLflow, Postgres, and MinIO connectivity.

## Prerequisites

Before starting, ensure you have:
- Docker and Docker Compose
- Python 3.9+ (for running the example script)
- A running PostgreSQL instance accessible from Docker at `host.docker.internal:5432`
- A running MinIO instance accessible from Docker at `host.docker.internal:9000`

This Compose file does **not** start Postgres or MinIO; it expects both services to already exist.

## 1) Configure Environment

```bash
cd docker-compose
cp .env_example .env
```

Adjust values in `.env` if your Postgres/MinIO host, ports, or credentials differ.

## 2) Start MLflow Server

From `docker-compose/`:

```bash
docker compose up -d
```

Verify server health:

```bash
curl http://localhost:5000/health
```

If healthy, open the UI at:

`http://localhost:5000`

## 3) Run the Example Training Script

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install mlflow scikit-learn
```

## Projects
### Logistic Regression
```
python logistic_regression.py
```

The script logs to:
- Tracking URI: `http://localhost:5000/`
- Experiment: `MLflow Quickstart`
- Registered model name: `sk-learn-random-forest-reg-model`

## 4) Stop Services

From `docker-compose/`:

```bash
docker compose down
```

## Troubleshooting

- `Connection refused` from script:
  - Confirm MLflow is running on `localhost:5000`.
- Bucket or artifact errors:
  - Confirm MinIO is running and credentials in `.env` match.
- Backend store errors:
  - Confirm PostgreSQL is reachable and `MLFLOW_BACKEND_STORE_URI` is valid.
