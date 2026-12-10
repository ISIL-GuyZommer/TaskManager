# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 1. Project Overview

Task Manager: a small application for creating, listing, editing, completing and deleting tasks (title, description, status, priority, due date), with filtering by status and search by title.

- Frontend: React + TypeScript
- Backend: ASP.NET Core Web API
- Database: SQL Server

This is also a learning project for Claude Code. Keep the project small and focused, and introduce Claude Code features (skills, subagents, MCP, hooks) gradually, explaining each one when it is added.

## 2. Technology Stack

- .NET 10 (LTS)
- React with Vite and TypeScript (separate project in `frontend/`)
- SQL Server
- Dapper
- Microsoft.Data.SqlClient
- Stored Procedures
- xUnit
- FluentValidation

## 3. Architecture – Four Layers

The backend is a 4-layer Clean Architecture made of four separate projects under `backend/src/`.

- **TaskManager.Domain**: the core of the system. Entities, enums, business rules and domain exceptions. Pure C#, with no knowledge of databases, HTTP or DTOs.
- **TaskManager.Application**: the business use cases. Services, the interfaces they depend on (e.g. `ITaskService`, `ITaskRepository`), DTOs, validators and mapping. It defines *what* is needed from the outside world but not *how* it is provided.
- **TaskManager.Infrastructure**: the implementations of Application interfaces. Repositories that call SQL Server stored procedures through Dapper, the connection factory, and the `AddInfrastructure()` dependency injection extension.
- **TaskManager.API**: the presentation layer. Controllers and HTTP endpoints, `Program.cs` as the composition root (dependency injection wiring), exception-handling middleware, CORS and Swagger.

## 4. Dependency Rules

Dependencies point inward only:

- Domain depends on nothing.
- Application depends only on Domain.
- Infrastructure depends on Application and Domain.
- API depends on Application and Infrastructure.
- Controllers must use Application interfaces, not Infrastructure implementations. API references Infrastructure only to register services in `Program.cs`.
- No circular dependencies.

Never add a project reference or package that violates these rules.

## 5. Data Access Rules

- Use Dapper with Microsoft.Data.SqlClient.
- Use SQL Server stored procedures for all database operations.
- Do not use Entity Framework Core.
- Do not write inline SQL queries in C# code.
- SQL scripts are maintained under the `database/` folder.
- Stored procedures are named `usp_<Entity>_<Action>`, e.g. `usp_Task_Create`.
- Scripts are numbered (`0001_...sql`) and run manually in SSMS. Never edit a script that has already been applied; add a new numbered script instead.

## 6. Coding Guidelines

- Keep business logic out of controllers.
- Keep database access out of Application and Domain.
- Use DTOs for API input and output; do not expose domain entities from the API.
- Use dependency injection.
- Follow the existing project structure.
- Start with basic unit tests (Domain, and Application with a mocked repository). Add integration tests gradually.

## 7. Claude Code Working Rules

- Work one approved step at a time.
- Do not implement future steps without explicit approval.
- Before making significant changes, explain the plan.
- After changes, run the relevant build and tests when available.
- Do not introduce unnecessary libraries or architectural patterns.
- Do not introduce CQRS or MediatR.
- Do not add automatic formatting hooks. Introduce hooks one at a time and explain each before adding it.

## 8. Development Commands

Only commands that can run today are listed. Add more here as projects and scripts become available.

- Check repository state: `git status`
- Build backend: `dotnet build backend/TaskManager.sln`

To be added once the projects exist: run API, run all tests, run a single test, frontend install/dev/build/test.

## 9. Project Documentation

- `PROJECT_PLAN.md` is the authoritative project roadmap.
- Read `PROJECT_PLAN.md` at the beginning of each new development session.
- Follow its architecture, technology choices, development steps, and learning checkpoints.
- Do not skip steps or introduce future features without explicit approval from the user.
- If there is a conflict between `PROJECT_PLAN.md` and a new instruction from the user, ask for clarification.
