# Activity Tracker – Backend

Backend service for the **Activity Tracker** application.
Built with **FastAPI**, **PostgreSQL**, and **SQLAlchemy**, using **uv** for fast and deterministic dependency management.

---

## Tech Stack

-   **Python 3.11+**
-   **FastAPI**
-   **SQLAlchemy**
-   **Alembic** (migrations)
-   **PostgreSQL**
-   **uv** (dependency & environment management)
-   **JWT authentication**

---

## Project Structure

```
backend/
├── app/
│ ├── init.py
│ ├── main.py # FastAPI entry point
│ ├── api/ # API routes
│ ├── core/ # Config, security, settings
│ ├── models/ # SQLAlchemy models
│ ├── schemas/ # Pydantic schemas
│ ├── services/ # Business logic
│ └── db/ # DB session & base
├── alembic/
│ ├── versions/
│ └── env.py
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
```

---

## Prerequisites

-   Python 3.11+
-   PostgreSQL
-   `uv` installed

Install `uv`:

```bash
pip install uv
# or
brew install uv
```

---

## Setup Instructions

1. Clone the repository

```bash
    git clone <repo-url>
    cd backend
```

2. Install dependencies

```bash
    uv sync
```

This creates and manages the virtual environment automatically

3. Environment variables
   Create a `.env` file (not committed):

```bash
    DATABASE_URL=postgresql+psycopg2://user:password@localhost:5432/activity_tracker
    SECRET_KEY=super-secret-key
    ALGORITHM=HS256
    ACCESS_TOKEN_EXPIRE_MINUTES=30
```

4. Run database migrations

```bash
    uv run alembic upgarde load
```

5. Start the development server

```bash
uv run uvicorn app.main:app --reload
```

API will be available at:

```
    http://localhost:8000
```

Swagger docs will be available at:

```
    http://localhost:8000/docs
```

---

## Common Commands

Run tests:

```
    uv run pytest
```

Create Migrations:

```
    uv run alembic revision --autogenerate -m "migration message"
```

Apply Migrations:

```
    uv run alembic upgrade head
```

---

## Development Principles

-   Backend-driven validation

-   One log per activity per day (idempotent writes)

-   Service layer contains business logic

-   Frontend is a thin client
