# N-Layer Architecture Migration — Design

## Context

The solution is one WebAPI project (`HackerRank1.csproj`) with three competing namespace roots (`LibraryService.WebAPI.*`, `HackerRank1.*`), entities and `LibraryContext` co-located in `Data\LibraryContext.cs`, unused DTOs, and service methods that throw `NotImplementedException`. Behavior is unaltered except where the integration test contract demands endpoints (`POST`/`DELETE` books, `DELETE` library, `404` for missing libraries). See proposal.md — Why for motivation.

## Goals / Non-Goals

**Goals:**
- Split the solution into four projects — Domain, Application, Infrastructure, WebAPI — with a single dependency rule: WebAPI → Application → Infrastructure → Domain, and Domain → nothing; Infrastructure → Domain only.
- Unify namespaces under `LibraryService.*` and remove the `HackerRank1.*` root.
- Thin controllers (no `DbContext`, no EF entities in responses); services (Application) hold use-case logic; repositories (Infrastructure) are the only data-access code.
- Complete the CRUD contract the integration tests assert, including `404`/`201`/`204` status codes.
- Keep the test suite green via `dotnet test`.

**Non-Goals:**
- No auth changes — the hardcoded `admin/1234` login and JWT wiring stay as-is.
- No persistence technology change — Npgsql/EF Core remain; Postgres migrations are preserved.
- No front-end work, no CI pipeline setup.
- No new feature domains beyond the required CRUD completeness.

## Decisions

**1. Project layout (split, not folders).**
Four projects with the web project renamed from `HackerRank1` to `LibraryService.WebAPI`:
```
LibraryService.Domain/            net8 class lib   — C# records/classes, no packages
LibraryService.Application/       net8 class lib   — service & repo interfaces, DTOs, services
LibraryService.Infrastructure/    net8 class lib   — DbContext, EF configuration, repos, migrations, JwtSettings binding, TokenGenerator
LibraryService.WebApi/            net8 web         — renamed HackerRank1: controllers, Startup, auth/cors/swagger
```
Rationale: explicit compile-time enforcement of layering (leaks fail to compile). Alternatives considered: folder-based layers inside one project (rejected — no compiler boundary) and Clean Architecture with `Domain`/`Application` extras (rejected — more ceremony than a paradigm lab needs).

**2. Where the old classes land**
- `Library` and `Book` entities → `LibraryService.Domain`. Remove them from `Data\LibraryContext.cs`; `LibraryContext` → `LibraryService.Infrastructure`.
- `LibrariesService`/`BooksService` → `Application` as `LibrariesService`/`BooksService` for domain (note: many are scaffolding), with interfaces under `Application.Services`. Use-case logic (existence checks, mapping) lives here.
- Repository interfaces (`ILibraryRepository`, `IBookRepository`) → `Application.Repositories`; implementations → `Infrastructure.Repositories`. Services depend only on the interfaces, never on `LibraryContext` directly.
- `LibraryForm`/`BookForm` and `User` DTOs → `Application.DTO`. `JwtSettings` → `Domain`. `TokenGenerator` → `Infrastructure`.
- Migration files follow the context into `Infrastructure` (add-design-time factory pointing at the Postgres connection).

**3. Book listing validates the parent library**
`GET/POST /api/libraries/{id}/books` must `404` when the library id doesn't exist (existing test contract). `LibrariesService` gains an `Exists(id)`/`Get` seam so `BooksService` verifies the parent without touching the context.

**4. Delete semantics**
Library delete cascades to its books (spec: deleting a library removes its books). EF relationship config is updated in the Infrastructure model so the schema migration reflects the cascade.

**5. Controller surface**
- `LibrariesController`: `GET /api/libraries`, `GET /api/libraries/{id}`, `POST`, `PUT {id}`, `DELETE {id}` (all existing + new).
- `BooksController`: `GET`, `POST`, `PUT {bookId}`, `DELETE {bookId}` under `api/libraries/{libraryId}/books`.
- `AuthController` stays as-is.

**6. Test project alignment**
`LibraryService.Integration.Test` targets the new projects and bumps EF/Mvc.Testing packages to net8-compatible (8.x); the orphaned `IntegrationTest/` folder is removed from the repo and solution.

**7. DI wiring stays in the composition root (`Startup`)**
`AddDbContextPool` lives in Infrastructure (via an extension method such as `AddLibraryInfrastructure`), services/repositories registered in the same call; WebAPI keeps calling it from `ConfigureServices`.

## Risks / Trade-offs

- **Namespace/actual project renames churn every `using`** → Migrate project-by-project, restoring the build after each step; tests are the safety net.
- **EF migrations move assemblies** → Provide the design-time factory in Infrastructure; the Postgres migration path still works. SQLite-based integration tests use `EnsureCreated`, so they don't depend on Postgres migrations.
- **Test project already mismatches versions (EF 6 packages run against the EF 8 app)** → bumped to 8.x net8-compatible packages as part of this change; verified with `dotnet test`.
- **Delete causes data loss** — deleting a library permanently removes its books → deliberate per spec (`Delete a library`), and documented as the intended contract.
- **AddDbContextPool vs. test singleton** — integration tests override the context registration via `WithWebHostBuilder`; that override pattern is preserved.

## Migration Plan

1. Scaffold the four projects; add `.slnx` projects via `dotnet sln add`; delete `IntegrationTest/` folder.
2. Move classes to their new homes, fix namespaces, and restore `dotnet build` per project.
3. Implement repositories and complete service CRUD; add missing controller verbs and status codes.
4. Update the integration test project target/packages; run `dotnet test`.
5. Single-commit the migration so rollback is `git revert`.

## Open Questions

None — remaining unknowns (exact record names, position of the design-time factory) are implementation details that don't change the specs, the approach, or the task split.