# N-Layer Architecture Migration

## Why

The solution is a single project (`HackerRank1.csproj`) where entities, the `DbContext`, DTOs, services, and controllers are mixed together with three competing namespace roots (`LibraryService.WebAPI.*`, `HackerRank1.*`). Business rules, data access, and HTTP concerns cannot be separated, entities leak to the API responses, and several service/API operations required by the integration test contract are still `NotImplementedException`. Migrating to N-Layer architecture introduces clear layers (Domain / Application / Infrastructure / WebAPI) that make the codebase testable, discard cyclic coupling, and provide a foundation for the lab's remaining requirements.

## What Changes

- Introduce four .NET projects following N-Layer best practices:
  - **Domain**: entities (`Library`, `Book`), `JwtSettings`, and business-entity rules, with no framework dependencies.
  - **Application**: service interfaces + implementations and DTOs/forms (use cases), no EF/HTTP references.
  - **Infrastructure**: `LibraryContext`, EF configuration, repositories, migrations, JWT token generation. References Domain only.
  - **WebAPI**: controllers, `Startup`/`Program`, auth wiring, CORS, Swagger. Orchestrates Application.
- **BREAKING**: Rename the solution project `HackerRank1` to a namespace-consistent name (e.g., `LibraryService`) and align all namespaces under a single root (`LibraryService.*`).
- Move entities out of `Data/LibraryContext.cs` into Domain; keep `LibraryContext` in Infrastructure.
- Replace the leaky EF-based service layer with Application services that operate through repositories, and stop returning EF entities from controllers — controllers return DTO forms.
- Implement the missing CRUD behavior required by the integration test contract:
  - `POST /api/libraries/{libraryId}/books` → `201` on success, `404` when the library does not exist.
  - `DELETE /api/libraries/{libraryId}` → `204` on success, `404` when not found.
  - `BooksService.Add/Update/Delete` and `LibrariesService.Delete` no longer throw `NotImplementedException`.
- Add `PUT`/`DELETE` book endpoints and complete `LibrariesController`/`BooksController` verb coverage.
- Update the `LibraryService.Integration.Test` project to target the new projects; drop the orphaned `IntegrationTest/` copy from the repo.
- Keep `Startup` + `Program` hosting shape and the existing JWT auth behavior unchanged (hardcoded `admin` user stays).

## Capabilities

### Existing Capabilities

None (no main specs exist yet; `openspec/specs/` is empty).

### New Capabilities

- `libraries`: CRUD lifecycle of libraries — list, get by id, create, update, delete (delete is new behavior).
- `books`: CRUD lifecycle of books scoped to a library — list, create, update, delete; create requires the parent library to exist.

## Impact

- **Projects**: `HackerRank1` split/renamed into `LibraryService.Domain`, `LibraryService.Application`, `LibraryService.Infrastructure`, `LibraryService.WebAPI`; the test project is updated to reference the new projects.
- **Namespaces**: all `HackerRank1.*` and `LibraryService.WebAPI.*` roots unify under `LibraryService.*`.
- **Code moved**: `LibraryContext` and entities, `LibrariesService`/`BooksService`, DTOs, `TokenGenerator`, `JwtSettings`, migrations.
- **Dependencies**: EF Core, Npgsql, JwtBearer lock to Infrastructure/WebAPI only; Application + Domain are dependency-light.
- **APIs**: endpoint surface grows (book PUT/DELETE, library DELETE, book POST) — the integration tests already assert this contract.
- **Behaviors**: `libraries/books` CRUD behaviors are now fully implemented. Auth behavior is unchanged.