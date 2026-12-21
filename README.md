# AI-Powered E-Commerce & Analytics Platform (`AAD_project`)

Full-stack e-commerce and business analytics platform built as a 2-person university project, combining an **Angular** frontend, a **Spring Boot 4 (Java 21)** REST API with JWT/RBAC security and OpenAPI documentation, a **FastAPI + LangGraph + Ollama (Llama 3)** Text2SQL analytics agent microservice, and **MySQL 8.0** orchestrated with **Docker Compose**.

## Architecture & Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Angular (SPA, served on port `4200` via Docker) |
| **Core Backend** | Spring Boot 4.0.5, Java 21, Spring Data JPA, Spring Security (JWT + RBAC), Swagger/OpenAPI (`8080`) |
| **AI Microservice** | Python FastAPI, LangGraph, LangChain + Ollama (`llama3`), Pydantic (`8000`) with guardrails agent |
| **Database** | MySQL 8.0 (`aad1`, initialized from `database/init.sql`, port `3306`) |
| **DevOps / Tooling** | Docker Compose, Maven Wrapper (`mvnw`), `Makefile` |

## Key Features

- **Role-Based Access Control (RBAC):** Supports `INDIVIDUAL`, `CORPORATE`, and `ADMIN` roles with JWT authentication (`Spring Security` + `jjwt`).
- **E-Commerce & Operations:** Product catalog, categories, orders, checkout, shipments, reviews, stores, and customer profiles.
- **Role-Specific Analytics Dashboards:** Dedicated analytics endpoints for individual, corporate, and admin users.
- **AI Analytics Assistant (Text2SQL):** FastAPI endpoint (`/api/chat/ask`) powered by LangGraph + Ollama (`llama3`), featuring a `guardrails_agent` that blocks raw SQL requests, cross-user private data access, and system-internal queries.
- **API Documentation:** Interactive REST API documentation via Swagger/OpenAPI (`OpenApiConfig.java`).

## Project Structure

```text
.
├── backend/
│   ├── analytics-backend/   # Spring Boot 4 (Java 21) REST API & JWT security
│   └── ai-agent/            # FastAPI + LangGraph + Ollama (Llama 3) Text2SQL service
├── database/
│   └── init.sql             # MySQL initial schema & seed script
├── frontend/                # Angular web application
├── docker-compose.yml       # MySQL, backend, and frontend services
└── Makefile                 # Convenience commands for Docker Compose
```

## Getting Started

### Prerequisites
- Docker & Docker Compose
- *(Optional, for AI assistant)* Python 3.12+ and [Ollama](https://ollama.com/) with `llama3` pulled (`ollama pull llama3`)

### Run with Docker Compose / Make

```bash
# Optional: configure the AI agent microservice
cp backend/ai-agent/.env.example backend/ai-agent/.env

# Start MySQL, backend, and frontend
make up

# Rebuild and restart all services
make rebuild

# Check service status / follow logs
make ps
make logs

# Stop all services
make down
```

### Endpoints (Local)
- **Frontend:** `http://localhost:4200`
- **Backend API:** `http://localhost:8080`
- **AI Agent API:** `http://localhost:8000/api/chat/ask` *(started separately via `uvicorn main:app --host 0.0.0.0 --port 8000`)*

## Contributors
- **Halil Emre Ünal** (`@halilemreunal1`) — Frontend architecture, service integrations, REST API design & Swagger/OpenAPI documentation
- **Teammate** (`Vildjentaar`) — AI agent microservice (`backend/ai-agent`) and backend contributions
