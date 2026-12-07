# Used Car Price Category Prediction — End-to-End MLOps Workflow

An end-to-end MLOps project that classifies pre-owned vehicles into **budget**, **mid_range**, and **premium** price categories using `set1_used_car_price.csv`.

## Repository Structure

```text
used-car-price-mlops/
├── .github/workflows/
│   └── mlops-ci.yml               # GitHub Actions CI/CD (linting, unit/model tests, KFP compile, Docker build)
├── app/
│   ├── __init__.py
│   └── main.py                    # FastAPI inference service (/health, /predict)
├── data/
│   └── set1_used_car_price.csv    # Input dataset (600 records, 8 columns)
├── models/
│   └── best_model.joblib          # Saved best model pipeline (GradientBoosting)
├── pipeline/
│   ├── kfp_pipeline.py            # Kubeflow Pipelines v2 DAG definition & compiler
│   └── run_local_orchestrator.py  # Local pipeline execution script
├── reports/
│   ├── figures/                   # EDA & confusion matrix plots
│   └── metrics.json               # Model evaluation comparison report
├── src/
│   ├── __init__.py
│   ├── eda.py                     # Exploratory Data Analysis & visualizations
│   ├── preprocess.py              # Cleaning, encoding, scaling & stratified split
│   └── train.py                   # Model training, evaluation & MLflow tracking
├── tests/
│   ├── __init__.py
│   └── test_mlops.py              # Pytest suite for preprocessing, model threshold & API
├── .dockerignore
├── .gitignore
├── Dockerfile
└── requirements.txt
```

## Quickstart

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run EDA & Model Training with MLflow
```bash
python -m src.eda
python -m src.train
mlflow ui
```

### 3. Compile Kubeflow Pipeline (or Run Locally)
```bash
# Compile KFP v2 YAML
python pipeline/kfp_pipeline.py

# Or execute stages locally
python -m pipeline.run_local_orchestrator
```

### 4. Run Tests (CI Validation)
```bash
pytest -v
```

### 5. Build & Run FastAPI Docker Container
```bash
docker build -t used-car-price-api .
docker run -d -p 8000:8000 --name car-api used-car-price-api
```

### 6. Test the Prediction API
```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "vehicle_age_years": 2,
    "kilometers_driven": 22000,
    "engine_cc": 2000,
    "owner_type": "first",
    "fuel_type": "diesel",
    "transmission": "automatic",
    "service_history": "complete"
  }'
```
