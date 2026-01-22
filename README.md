# FastAPI Health Check

Simple FastAPI application with a `/health` endpoint and automated tests.

## Requirements

- Python 3.10+
- pip

## Setup

```bash
pip install -r requirements.txt
**trigger api:** uvicorn app.main:app --reload
**run_test:** run pytest in the root folder
