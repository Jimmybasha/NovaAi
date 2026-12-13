# NOVA — Project Instructions

## 1. Project Overview

NOVA is a personal AI agent workspace built as a learning project.

The goal is to build a small, modular AI-powered application that can:
- Chat with a locally hosted AI model.
- Manage simple tasks.
- Execute basic tools such as a calculator and task-management tool.
- Summarize text documents.
- Display basic activity and task information.

The project must prioritize simplicity, maintainability, learning, and zero-cost development.

## 2. Technology Stack

### Backend
- C#
- ASP.NET Core Web API
- .NET 10
- Clean Architecture

### Frontend
- React
- TypeScript
- Vite

### Database
- PostgreSQL
- Entity Framework Core

### AI
- Ollama for running local language models.
- No paid AI APIs or external AI subscriptions.

### Testing and DevOps
- xUnit
- Integration testing
- Playwright (introduced gradually)
- GitHub Actions
- Docker and Docker Compose

## 3. Architecture Rules

The backend follows Clean Architecture with four projects:

- **NOVA.Domain:** Business entities and domain rules. Must not depend on other projects.
- **NOVA.Application:** Use cases and application interfaces. May depend on Domain.
- **NOVA.Infrastructure:** Implementations of external concerns such as database access and AI providers. May depend on Application and Domain.
- **NOVA.Api:** HTTP endpoints and application composition root. May depend on Application and Infrastructure.

Dependencies must point inward toward Domain and Application.

Do not introduce unnecessary abstractions, layers, or design patterns.

## 4. Coding Standards

- Write clean, readable, maintainable C# and TypeScript.
- Use meaningful names.
- Follow established conventions for each technology.
- Keep classes and methods focused on one responsibility.
- Avoid duplicated logic.
- Avoid unnecessary comments that merely repeat the code.
- Handle errors explicitly.
- Never commit secrets, passwords, API keys, or connection strings containing real credentials.

## 5. Development Workflow

- Work in small, focused steps.
- Explain architectural decisions and important code changes.
- Never implement multiple unrelated features in one step.
- Do not skip ahead to future development phases.
- Build and test after meaningful changes.
- Fix existing failures before introducing new features.
- Prefer small, meaningful Git commits.
- Do not modify unrelated files.

## 6. Testing Requirements

- Write unit tests for important business logic.
- Add integration tests for API and infrastructure behavior.
- Introduce end-to-end tests with Playwright gradually.
- Never claim tests pass without actually running them.
- Do not remove or weaken tests simply to make a build pass.

## 7. Cost Constraints

- Keep development and operation free wherever possible.
- Prefer local tools and open-source solutions.
- Use Ollama instead of paid AI APIs.
- Never introduce a paid subscription, API, or service without discussing it first.
- Stop and ask before using anything that requires billing information or paid usage.

## 8. Working Agreement

NOVA is also a learning project.

When making changes:
1. Explain what we are changing and why.
2. Explain important new concepts.
3. Make one focused change at a time.
4. Provide exact commands and file paths.
5. Wait for confirmation and test results before proceeding.

Do not dump large amounts of unexplained code.

The developer must understand the project, not just receive working code.