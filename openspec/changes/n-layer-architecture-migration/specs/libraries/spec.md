## Purpose

Manages the full lifecycle of library records in the catalog, from listing and retrieval through creation, update, and deletion.

## ADDED Requirements

### Requirement: List and retrieve libraries
The system SHALL expose the library collection so clients can list all libraries or fetch a single library by id.

#### Scenario: List all libraries
- **WHEN** a client requests the library list
- **THEN** the system returns 200 OK with all libraries

#### Scenario: Retrieve an existing library
- **WHEN** a client requests a library by an existing id
- **THEN** the system returns 200 OK with the library details

#### Scenario: Retrieve a missing library
- **WHEN** a client requests a library by a non-existent id
- **THEN** the system returns 404 Not Found

### Requirement: Create a library
The system SHALL allow clients to create a new library with a name and location.

#### Scenario: Create a library
- **WHEN** a client submits a new library with a name and location
- **THEN** the system persists the library and returns 200 OK with the created library

### Requirement: Update a library
The system SHALL allow clients to update the name and location of an existing library.

#### Scenario: Update an existing library
- **WHEN** a client updates an existing library with a new name and/or location
- **THEN** the system persists the new values and returns 204 No Content

#### Scenario: Update a missing library
- **WHEN** a client updates a library that does not exist
- **THEN** the system returns 404 Not Found

### Requirement: Delete a library
The system SHALL allow clients to delete an existing library. Deleting a library also removes the books that belong to it.

#### Scenario: Delete an existing library
- **WHEN** a client deletes a library that exists
- **THEN** the system removes the library and its books, and returns 204 No Content

#### Scenario: Delete a missing library
- **WHEN** a client deletes a library that does not exist
- **THEN** the system returns 404 Not Found