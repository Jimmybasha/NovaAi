# NOVA — Architecture Documentation

## 1. Overview

NOVA is a modular AI agent workspace built using Clean Architecture.

The system consists of a React frontend, an ASP.NET Core backend, a PostgreSQL database, and a locally hosted AI model through Ollama.

The architecture should remain simple and extensible. New features must fit into the existing structure rather than introducing unnecessary complexity.

## 2. High-Level System Architecture

```text
┌──────────────────────────────┐
│       React Frontend         │
│       TypeScript + Vite      │
└──────────────┬───────────────┘
               │ HTTP / JSON
               ▼
┌──────────────────────────────┐
│          NOVA.Api            │
│     ASP.NET Core Web API     │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│       NOVA.Application       │
│       Use Cases / Ports      │
└──────────────┬───────────────┘
               ▼
┌──────────────────────────────┐
│         NOVA.Domain          │
│      Entities / Rules        │
└──────────────────────────────┘

        NOVA.Infrastructure
        ├── PostgreSQL / EF Core
        └── Ollama Integration
```

Infrastructure implements interfaces defined by the inner layers. The API composition root wires those implementations into the application.

## 3. Backend Project Responsibilities

### NOVA.Domain

The innermost layer.

Contains:
- Core business entities.
- Value objects when needed.
- Domain rules and invariants.
- Domain-specific logic.

Rules:
- No dependency on other NOVA projects.
- No dependency on ASP.NET Core.
- No dependency on Entity Framework Core.
- No dependency on Ollama or external services.

### NOVA.Application

Contains the application's use cases and contracts.

Examples:
- Send chat message.
- Create task.
- Complete task.
- Summarize document.
- Execute an available tool.

Responsibilities:
- Coordinate business operations.
- Define interfaces for external dependencies.
- Validate application-level input.
- Return application results.

Depends on:
- NOVA.Domain.

### NOVA.Infrastructure

Contains implementations of external dependencies.

Examples:
- PostgreSQL persistence.
- Entity Framework Core configurations.
- Ollama client implementation.
- External service integrations when needed.

Depends on:
- NOVA.Application.
- NOVA.Domain.

Infrastructure implements contracts defined by the Application layer.

### NOVA.Api

The application's entry point.

Responsibilities:
- Expose HTTP endpoints.
- Handle HTTP requests and responses.
- Configure dependency injection.
- Configure middleware.
- Register infrastructure implementations.

Depends on:
- NOVA.Application.
- NOVA.Infrastructure.

## 4. Dependency Rules

The intended project references are:

```text
NOVA.Domain
    └── No project references

NOVA.Application
    └── NOVA.Domain

NOVA.Infrastructure
    ├── NOVA.Application
    └── NOVA.Domain

NOVA.Api
    ├── NOVA.Application
    └── NOVA.Infrastructure
```

Dependencies must not point from inner layers toward outer layers.

The Domain layer must remain independent of implementation details.

## 5. Frontend Architecture

The frontend will use:

- React.
- TypeScript.
- Vite.

It will communicate with NOVA.Api through HTTP APIs using JSON.

Frontend code must remain separate from backend business logic.

The frontend structure will be documented when it is introduced.

## 6. Data Persistence

PostgreSQL will be the primary relational database.

Entity Framework Core will provide database access through Infrastructure.

Database entities and persistence configurations must not leak into the Domain layer unnecessarily.

## 7. AI Integration

Ollama will provide locally hosted language models.

The Application layer will define the contract required for AI interactions.

Infrastructure will implement that contract using Ollama.

This keeps AI-provider-specific implementation details outside the business logic and allows another provider to be introduced later without rewriting the application's use cases.

## 8. Testing Strategy

- Unit tests: Domain rules and Application use cases.
- Integration tests: API, persistence, and infrastructure integrations.
- End-to-end tests: Important frontend-to-backend user workflows using Playwright.

Tests should be introduced alongside the features they verify.

## 9. Deployment and Automation

- Docker and Docker Compose for local infrastructure and application services.
- GitHub Actions for automated build and test workflows.
- Secrets must be managed outside source control.

## 10. Architecture Principles

1. Keep the architecture simple.
2. Follow dependency inversion.
3. Keep business rules independent of external technologies.
4. Prefer explicit interfaces at real boundaries.
5. Avoid unnecessary abstractions.
6. Test important behavior.
7. Introduce complexity only when a real requirement justifies it.