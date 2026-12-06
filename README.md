# Titanic Survival Prediction API

A containerized machine learning service: a Random Forest trained on the Titanic passenger data, served through a **FastAPI** REST API and packaged with **Docker**. Training and serving run in separate containers, so the notebook environment never ships to production.

TripleTen AI/ML Engineering program, Sprint 11: Docker and Containerization.

## Quick start

**Build and run from source**

```bash
cd serving
docker build -t titanic-survival-api .
docker run -p 8000:8000 titanic-survival-api
```

**Or pull the published image** from [Docker Hub](https://hub.docker.com/r/lesteryau88/titanic-survival-api):

```bash
docker pull lesteryau88/titanic-survival-api:latest
docker run -p 8000:8000 lesteryau88/titanic-survival-api:latest
```

The published image is `v1.0`, built before the fixes described below; build from source to get them.

Then open **http://localhost:8000/docs** for interactive Swagger documentation.

## Example

```bash
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{"Pclass": 1, "Sex": "female", "Age": 30.0, "SibSp": 0, "Parch": 0, "Fare": 50.0, "Embarked": "S"}'
```

```json
{
  "survived": 1,
  "survival_probability": 0.915,
  "prediction_confidence": "High",
  "passenger_profile": {
    "class": "Class 1",
    "gender": "female",
    "age_group": "Adult",
    "family_size": 1,
    "traveling_alone": true,
    "fare_level": "High",
    "embarkation_port": "Southampton"
  }
}
```

## API endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/` | Health check: API status and whether the model loaded |
| POST | `/predict` | Predict survival for one passenger |
| POST | `/predict-batch` | Predict survival for a list of passengers |
| GET | `/model-info` | Model type, training date, accuracy, features |

### Input

| Field | Type | Allowed values |
|---|---|---|
| `Pclass` | int | 1, 2 or 3 |
| `Sex` | str | `male`, `female` |
| `Age` | float | 0–100 |
| `SibSp` | int | ≥ 0 (siblings/spouses aboard) |
| `Parch` | int | ≥ 0 (parents/children aboard) |
| `Fare` | float | ≥ 0 |
| `Embarked` | str | `S` (Southampton), `C` (Cherbourg), `Q` (Queenstown) |

Invalid values return a `422` error that names the bad field.

## Model

- **Algorithm:** Random Forest (100 trees, max depth 10), stratified 80/20 split, `random_state=42`
- **Test accuracy: 81.6%** on 179 held-out passengers
- **Features:** class, sex, age, siblings/spouses, parents/children, fare, port, plus engineered features: family size, traveling alone, title (Mr/Mrs/Miss/Master/Other, extracted from names), age group and fare quartile

![Feature importance](serving/models/feature_importance.png)

## Project structure

```
├── training/
│   ├── Dockerfile              Jupyter training environment (jupyter/base-notebook)
│   ├── requirements.txt
│   ├── train_model.py          Feature engineering, training, evaluation, artifact export
│   ├── run_training.ipynb      Notebook that runs train_model.py (with outputs)
│   └── data/titanic.csv        891 passengers (Kaggle Titanic training set)
└── serving/
    ├── Dockerfile              Slim production image (python:3.11-slim + uvicorn)
    ├── requirements.txt        Pinned API dependencies
    ├── app.py                  FastAPI service
    └── models/                 Trained model, label encoders, metadata, plots
```

**Retrain the model** in the training container:

```bash
cd training
docker build -t titanic-training .
docker run -p 8888:8888 -v "$(pwd):/home/jovyan/work" titanic-training
# open Jupyter, run train_model.py, then copy models/ into serving/models/
```

**Run the API without Docker:**

```bash
cd serving
pip install -r requirements.txt
python app.py
```

## Fixes after the original submission

Testing the API before publishing turned up two bugs, now fixed:

- **Train/serve skew in the `Title` feature.** Training extracts titles from passenger names, but the API has no name, so it inferred the title and labelled every male passenger "Mr". Boys were titled "Master" in training, a strong survival signal. A 4-year-old boy in 2nd class was predicted **not** to survive (43%); with the corrected title he is predicted to survive (85%).
- **Health check always failing.** The `HEALTHCHECK` called `curl`, which isn't installed in `python:3.11-slim`, so Docker marked the container unhealthy even when the API was fine. It now uses Python's standard library.

Input validation was also added, so invalid values like `Pclass: 5` or `Embarked: "X"` are rejected instead of being silently mapped to a default category.

## Next steps

- Bundle preprocessing into a scikit-learn `Pipeline` so training and serving share one code path (the root cause of the title bug)
- Add pytest tests for the API with FastAPI's `TestClient`
- Add a GitHub Actions workflow that builds the image and pushes it to Docker Hub on each release
