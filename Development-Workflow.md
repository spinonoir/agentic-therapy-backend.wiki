# Development Workflow

This document outlines the standard development workflow for this project.

## Git Hooks with pre-commit
This project uses `pre-commit` to ensure code quality before commits.

### Setup
To install the git hooks, run the following commands from the project root:
```bash
uv run pip install pre-commit
uv run pre-commit install
```
After this, the hooks will run automatically on `git commit`.

## Dependency Management with uv
```bash
# Add production dependency
uv add fastapi langchain-anthropic

# Add development dependency
uv add --group dev pytest black isort

# Install all dependencies
uv sync

# Update dependencies
uv update

# Lock dependencies
uv lock
```

## Database Migrations
```bash
# Create new migration
uv run alembic revision --autogenerate -m "Add agent summaries table"

# Run migrations
uv run alembic upgrade head

# Rollback migration
uv run alembic downgrade -1
```

## Running Tests
```bash
# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov=app tests/

# Run specific test file
uv run pytest tests/test_agents.py

# In Docker
docker-compose exec api uv run pytest
```

## Code Standards
- **Formatting**: Black + isort (run `uv run black . && uv run isort .`)
- **Type Hints**: Full type annotation required
- **Testing**: Minimum 80% coverage for new code
- **Documentation**: Docstrings for all public methods
