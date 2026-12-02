# Vocura AI Backend

FastAPI backend service for Vocura AI.

## Setup

```bash
cd backend
cp .env.example .env
uv sync
```

## Run Development Server

```bash
uv run uvicorn app.main:app --reload --port 8000
```

Interactive API docs will be available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## Run Tests

```bash
uv run pytest
```
