## Purpose

Manages the books stored inside a library, scoped to their parent library and covering list, create, update, and delete operations.

## ADDED Requirements

### Requirement: List books in a library
The system SHALL return all books that belong to a given library.

#### Scenario: List books of an existing library
- **WHEN** a client requests the books of a library that exists
- **THEN** the system returns 200 OK with the library's books (which may be an empty collection)

#### Scenario: List books of a missing library
- **WHEN** a client requests the books of a library that does not exist
- **THEN** the system returns 404 Not Found

### Requirement: Create a book in a library
The system SHALL allow clients to create a new book inside an existing library.

#### Scenario: Create a book in an existing library
- **WHEN** a client submits a book with a name and category for a library that exists
- **THEN** the system persists the book and returns 201 Created with the created book

#### Scenario: Create a book in a missing library
- **WHEN** a client submits a book for a library that does not exist
- **THEN** the system returns 404 Not Found

### Requirement: Update a book
The system SHALL allow clients to update the name and category of an existing book.

#### Scenario: Update an existing book
- **WHEN** a client updates a book that exists in a given library
- **THEN** the system persists the new values and returns 204 No Content

#### Scenario: Update a missing book
- **WHEN** a client updates a book that does not exist
- **THEN** the system returns 404 Not Found

### Requirement: Delete a book
The system SHALL allow clients to delete an existing book from its library.

#### Scenario: Delete an existing book
- **WHEN** a client deletes a book that exists
- **THEN** the system removes the book and returns 204 No Content

#### Scenario: Delete a missing book
- **WHEN** a client deletes a book that does not exist
- **THEN** the system returns 404 Not Found