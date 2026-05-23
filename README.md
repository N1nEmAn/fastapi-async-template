# FastAPI Starter Template

A minimal FastAPI project template with authentication, database integration, and Docker support.

## Quick Start

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Features

- JWT authentication
- SQLAlchemy ORM with async support
- Alembic migrations
- Docker + docker-compose
- Pre-configured CORS
- Health check endpoint

## Project Structure

```
app/
├── main.py          # FastAPI application entry
├── auth/            # Authentication module
├── models/          # SQLAlchemy models
├── schemas/         # Pydantic schemas
└── config.py        # Configuration
```

## Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/db
SECRET_KEY=your-secret-key
```

## License

MIT
