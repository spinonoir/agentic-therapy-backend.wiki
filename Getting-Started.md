# Getting Started

This guide will walk you through setting up the project for local development.

## Prerequisites
- Docker & Docker Compose
- Python 3.11+ with [uv](https://github.com/astral-sh/uv) package manager
- PostgreSQL 15+ with pgvector extension
- Redis 7+

## Environment Setup

1. **Clone and enter the repository**
```bash
git clone git@github.com:spinonoir/agentic-therapy-backend.git
cd agentic-therapy-backend
```

2. **Install uv** (if not already installed)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

3. **Create environment file**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Start with Docker Compose**
```bash
# Start all services (PostgreSQL, Redis, API)
docker-compose up -d

# View logs
docker-compose logs -f api
```

5. **Alternative: Local development setup**
```bash
# Install dependencies with uv
uv sync

# Run database migrations
uv run alembic upgrade head

# Start the development server
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## Verify Installation
```bash
# Check API health
curl http://localhost:8000/health

# Create a test session
curl -X POST http://localhost:8000/sessions \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test-user"}'
```
