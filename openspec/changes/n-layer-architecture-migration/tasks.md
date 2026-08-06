# Tasks: N-Layer Architecture Migration

## 1. Project Scaffolding

- [ ] 1.1 Create `LibraryService.Domain` class library (net8.0), move `Library` and `Book` entities there; delete them from `Data\LibraryContext.cs`
- [ ] 1.2 Create `LibraryService.Application` class library (net8.0) with project reference to Domain
- [ ] 1.3 Create `LibraryService.Infrastructure` class library (net8.0) with project reference to Domain; add EF Core + Npgsql packages
- [ ] 1.4 Rename `HackerRank1.csproj` web project to `LibraryService.WebAPI` (update csproj, folder, solution entry); add references to Application and Infrastructure
- [ ] 1.5 Delete the orphaned `IntegrationTest/` folder (not referenced by the solution)
- [ ] 1.6 Restore `dotnet build` for the full solution

## 2. Namespace Alignment

- [ ] 2.1 Unify all namespaces under `LibraryService.*` (remove `HackerRank1.*` and `LibraryService.WebAPI.Data`/`Services` roots) in Domain, Application, Infrastructure, and WebAPI
- [ ] 2.2 Move `JwtSettings` to `LibraryService.Domain` and DTOs (`LibraryForm`, `BookForm`, `User`) to `LibraryService.Application.DTO`
- [ ] 2.3 Move `LibraryContext`, entity configuration, and migrations to `LibraryService.Infrastructure`; add a design-time factory targeting the Postgres connection
- [ ] 2.4 Move `TokenGenerator` to `LibraryService.Infrastructure`
- [ ] 2.5 Restore `dotnet build`

## 3. Repositories and Services

- [ ] 3.1 Define `ILibraryRepository` and `IBookRepository` interfaces in Application; implement in `Infrastructure.Repositories` with EF Core only (no `DbContext` leaks outside Infrastructure)
- [ ] 3.2 Rewrite `LibrariesService` to use `ILibraryRepository`; implement `Delete` (cascade-removes books) instead of `NotImplementedException`
- [ ] 3.3 Rewrite `BooksService` to use `IBookRepository`; implement `Add`/`Update`/`Delete`; validate the parent library exists before listing or creating (404 when missing)
- [ ] 3.4 Add EF relationship configuration (Book→Library with cascade delete) and generate the schema migration
- [ ] 3.5 Restore `dotnet build`

## 4. Controllers and API Surface

- [ ] 4.1 Add `DELETE /api/libraries/{libraryId}` returning 204, or 404 when not found
- [ ] 4.2 Add `POST /api/libraries/{libraryId}/books` returning 201 with the created book, or 404 when the library is missing
- [ ] 4.3 Add `PUT /api/libraries/{libraryId}/books/{bookId}` and `DELETE /api/libraries/{libraryId}/books/{bookId}` returning 204/404
- [ ] 4.4 Ensure `GET /api/libraries/{libraryId}/books` returns 404 for a missing library (currently 200 with empty list)
- [ ] 4.5 Replace EF-entity responses in controllers with DTO forms; keep `AuthController` unchanged

## 5. Tests and Verification

- [ ] 5.1 Update `LibraryService.Integration.Test` project references to the new projects; bump EF InMemory/Sqlite and Mvc.Testing packages to net8-compatible 8.x versions
- [ ] 5.2 Run `dotnet test` — all integration tests (`TestAddBook_Ok_GetBook_NotFound`, `TestGetBooks_Ok_NotFound`, `TestDeleteLibrary`) pass
- [ ] 5.3 Run a final `dotnet build` on the whole solution with no warnings/errors
