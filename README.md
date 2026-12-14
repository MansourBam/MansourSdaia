# MansourSdaia
# Awlawiya — Ticket Priority Service

A lightweight FastAPI service that predicts support ticket priority (`normal` or `high`) using a versioned linear model (`synthetic-lr-v1`), developed as part of the **Software Engineering Practices for AI Systems** workshop.

Training-program refernce: https://github.com/SDAIAAcademy

## Overview
The service separates HTTP contract validation, domain scoring logic, model loading, and environment-based configuration:
- **`app/main.py`**: FastAPI routes (`/health`, `/ready`, `/v1/predict`) and strict Pydantic request validation (`ConfigDict(extra="forbid", strict=True)`).
- **`app/domain.py`**: Core `Ticket` and `Prediction` models and threshold decision logic (`score >= 0.5` → `high`).
- **`app/model_adapter.py`**: Loads and validates the JSON model artifact (`model/priority.json`).
- **`app/settings.py`**: Resolves `MODEL_PATH` from environment variables with a local default fallback.

## API Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Liveness probe (`{"status": "alive"}`). |
| `GET` | `/ready` | Readiness probe; returns `200` with `model_version` or `503` if the model failed to load. |
| `POST` | `/v1/predict` | Returns predicted `priority`, `score`, and `model_version` for a ticket payload. |

## Observed API Result

**Request (`POST /v1/predict`):**
```json
{
  "hours_open": 2,
  "followups": 0,
  "service_interrupted": false
}
