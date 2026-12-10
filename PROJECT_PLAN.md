# Task Manager – Claude Code Learning Project (Final Plan v3)

## Context
A small Task Manager (React + ASP.NET Core Web API + SQL Server) built mainly to learn Claude Code (Plan Mode, CLAUDE.md, Skills, Subagents, MCP, Hooks). Backend uses a 4-layer Clean Architecture with stored-procedure data access. No CQRS, no MediatR. The project stays small; features are introduced gradually. Nothing is created until approval.

## 1. Requirements (MVP only)
Create / list / edit / delete tasks; mark complete. Fields: Title (required), Description, Status (Todo/InProgress/Done), Priority (Low/Medium/High), DueDate, CreatedAt/UpdatedAt. Filter by status, search by title.
Out of scope: auth, tags, drag-and-drop.

## 2. Architecture
```
React (Vite+TS) --HTTP/JSON--> TaskManager.API --> TaskManager.Application --> TaskManager.Domain
                                    |                    ^ (interfaces)            ^
                                    v                    |                         |
                              TaskManager.Infrastructure +-------------------------+
                                    |
                               SQL Server (stored procedures)
```

| Project | Contains | Must NOT contain |
|---|---|---|
| **Domain** | `TaskItem`, `TaskItemStatus`/`TaskPriority` enums, business rules (title required), domain exception | References to other projects/packages; DB, HTTP, DTOs |
| **Application** | `ITaskService`, `ITaskRepository`, `TaskService`, DTOs, validators (FluentValidation), manual mapping, `NotFoundException` | SQL, Dapper, ASP.NET types |
| **Infrastructure** | `TaskRepository` (Dapper + stored procedures), SQL connection factory, `AddInfrastructure()` DI | Business rules, controllers |
| **API** | Controllers, `Program.cs` (composition root), exception middleware -> ProblemDetails, CORS, Swagger | Business logic, SQL |

### Dependency directions
```
API -> Application -> Domain
API -> Infrastructure -> Application -> Domain
```
- Domain depends on nothing.
- Application depends only on Domain; it *declares* `ITaskRepository` and never knows how data is stored (Dependency Inversion).
- Infrastructure depends on Application + Domain to implement interfaces; never references API.
- API references Infrastructure only in `Program.cs` for DI registration; controllers use Application interfaces only.
- Dependencies point inward, no cycles, enforced by project references (compiler-checked).

### Data access
- Dapper + Microsoft.Data.SqlClient, `CommandType.StoredProcedure` (no EF Core).
- Procedures: `usp_Task_Create`, `usp_Task_Update`, `usp_Task_Delete`, `usp_Task_GetById`, `usp_Task_GetAll` (optional `@Status`, `@Search`).
- **SQL scripts are run manually in SSMS** from numbered files in the root `database/` folder, not inside the Infrastructure project (table first, then procedures). DbUp is a later learning step (see step 11).

**API:** `GET /api/tasks?status=&search=`, `GET /api/tasks/{id}`, `POST /api/tasks`, `PUT /api/tasks/{id}`, `DELETE /api/tasks/{id}`.

## 3. Folder structure
```
ClaudeCodeCourse/
├─ CLAUDE.md
├─ PROJECT_PLAN.md
├─ README.md
├─ .claude/                    # added gradually: settings.json, skills/, agents/
├─ database/                   # run manually in SSMS
│  ├─ 0001_CreateTasksTable.sql
│  └─ 0002_TaskProcedures.sql
├─ backend/
│  ├─ TaskManager.sln
│  ├─ src/
│  │  ├─ TaskManager.Domain/          (Entities/, Enums/, Exceptions/)
│  │  ├─ TaskManager.Application/     (Interfaces/, Services/, DTOs/, Validators/, Mapping/, Exceptions/)
│  │  ├─ TaskManager.Infrastructure/  (Persistence/, Repositories/, DependencyInjection.cs)
│  │  └─ TaskManager.API/             (Controllers/, Middleware/, Program.cs)
│  └─ tests/
│     ├─ TaskManager.Domain.Tests/        (start here)
│     ├─ TaskManager.Application.Tests/   (start here, mocked repository)
│     └─ TaskManager.Infrastructure.Tests/ (added later)
└─ frontend/                   # separate React project
   └─ src/ api/ components/ pages/ types/
```
Project references: Application->Domain; Infrastructure->Application,Domain; API->Application,Infrastructure.
Stack: **.NET 10 LTS**, xUnit, Vite + TypeScript, SQL Server (LocalDB or Docker) + SSMS.

## 4. Development steps (each = learning checkpoint)
1. **Setup:** `git init`, `/init`, hand-edit CLAUDE.md (layer rules, dependency directions, commands, "stored procedures only"). *Learn: memory, Plan Mode.*
2. **Solution skeleton:** 4 projects + references; `dotnet build` confirms direction.
3. **Domain:** `TaskItem`, enums, rules + **basic unit tests**.
4. **Application:** DTOs, interfaces, `TaskService`, validators + **basic unit tests** with mocked `ITaskRepository`.
5. **Database:** write SQL scripts; you run them manually in SSMS; verify tables/procs.
6. **Infrastructure:** connection factory, `TaskRepository` (Dapper).
7. **API:** controller, DI in `Program.cs`, exception middleware, Swagger, CORS; manual test via Swagger.
8. **Frontend:** scaffold Vite React TS, API client, list/add/edit/complete/delete, filter/search.
9. **Integration tests (gradual):** first one repository test (e.g. Create + GetById) against a test database; add more only as needed.
10. **Review:** `/code-review`, `/security-review`, README.
11. **Optional later learning steps:** DbUp for scripts, SQL Server MCP, more hooks, Playwright MCP.

Rhythm each step: Plan Mode -> approve -> implement -> run tests -> review diff -> commit.

## 5. Claude Code features – introduced gradually
**CLAUDE.md** (step 1): layer table, allowed references, commands.

**MCP – start with Context7** (early, e.g. step 2/4): fetches current .NET 10, Dapper, FluentValidation, React docs so Claude doesn't rely on stale knowledge. Configure via `.mcp.json`, use by saying "use context7" in prompts. **SQL Server MCP only later** (step 11), with a read-only dev login.

**Skills** (after the first use case is done by hand, ~step 7): one skill, `add-use-case` (Domain rule -> DTO -> interface -> service -> stored proc -> repository -> controller -> test). Add `add-stored-procedure` only if useful. Try built-ins `/init`, `/code-review`, `/security-review`.

**Subagents** (~step 7–10): use built-in `Explore` for code reading; then create one custom `architecture-reviewer` that checks diffs for layer violations. `test-writer` optional.

**Hooks** (introduced one at a time, each explained before it is added; **no auto-format after every edit**):
1. First (simple, read-only/safe): a Stop or PostToolUse notification hook, to see how hooks fire and read input JSON.
2. Later: a PreToolUse guard that blocks edits to `appsettings.Production.json`/`.env` (teaches blocking and exit codes).
3. Later, optional: a hook that runs `dotnet build` when Claude finishes (Stop hook).
Each hook gets: what event, why, how to test, how to disable.

## Verification (when implemented)
- `dotnet build` works only with allowed references.
- `dotnet test` passes (Domain + Application unit tests; later infrastructure integration test).
- Scripts run in SSMS; Swagger CRUD works and rows change in SSMS.
- UI performs create/edit/complete/delete/filter end to end.
- Context7 returns docs when prompted; each hook demonstrably fires.
