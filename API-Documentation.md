# API Documentation

This page provides a summary of the available API endpoints. For a detailed, interactive experience, please visit the Swagger UI or ReDoc documentation.

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

## Core Endpoints

### Session Management
```http
POST /sessions                    # Create new session
POST /sessions/{id}/messages     # Send message, trigger agents
GET /sessions/{id}/state         # Current session state
GET /sessions/{id}/summary       # Session summaries
```

### Profile & Biography
```http
GET /profile                     # Current biographical snapshot
GET /profile/versions           # Biography change history
PATCH /profile                  # Update biographical information
```

### KPI Tracking
```http
GET /kpis                       # Available KPIs for user
POST /kpis/events              # Manual KPI entry
GET /kpis/trends               # KPI analytics over time
```

## Development Endpoints
```http
GET /health                    # Health check for the API and database
GET /debug/agents              # Agent execution history
GET /debug/compare/{agent}     # Multi-model comparison results
GET /debug/env                 # Environment configuration status
```
