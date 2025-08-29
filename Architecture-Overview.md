# Architecture Overview

This page details the technology stack and the core architectural concepts of the project.

## Technology Stack
- **Backend**: Python 3.11+, FastAPI + Uvicorn
- **Agent Orchestration**: LangGraph (state machine + DAG execution)
- **Database**: PostgreSQL with pgvector for embeddings
- **Cache/Sessions**: Redis
- **LLM Providers**: Anthropic Claude (primary), OpenAI GPT, Google Gemini
- **Observability**: LangSmith + structured logging
- **Deployment**: Docker + Alembic migrations
- **Dependency Management**: uv

## Conversation Phases
1. **Loading Phase** (Fast Models - Claude 3.5 Haiku)
   - Active listening and reflection
   - Minimal analysis, multi-turn by design
   - Configurable switching thresholds

2. **Deep Phase** (Smart Models - Claude 3.5 Sonnet/Opus)
   - Comprehensive analysis and synthesis
   - Specialist agent orchestration
   - KPI auto-detection and micro-plan generation
