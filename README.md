# Library API

A small Spring Boot REST API for managing a book/author library catalog. Built as a starter project to practice Java, Spring Boot, and PostgreSQL.

## Tech Stack

- Java 17
- Spring Boot 3.3 (Web, Data JPA, Validation)
- PostgreSQL
- Maven

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.9+
- PostgreSQL running locally (or update `src/main/resources/application.yml` with your own connection details)

### Database setup

```sql
CREATE DATABASE library_db;
```

### Run the app

```bash
mvn spring-boot:run
```

The API will start on `http://localhost:8080`.

## Endpoints

### Authors

| Method | Path                | Description        |
|--------|---------------------|---------------------|
| GET    | `/api/authors`      | List all authors    |
| GET    | `/api/authors/{id}` | Get an author by id |
| POST   | `/api/authors`      | Create an author    |
| DELETE | `/api/authors/{id}` | Delete an author    |

### Books

| Method | Path                        | Description             |
|--------|-----------------------------|--------------------------|
| GET    | `/api/books`                | List all books          |
| GET    | `/api/books/available`      | List available books    |
| GET    | `/api/books/{id}`           | Get a book by id        |
| POST   | `/api/books`                | Create a book           |
| PUT    | `/api/books/{id}/checkout`  | Mark a book checked out |
| PUT    | `/api/books/{id}/return`    | Mark a book returned    |
| DELETE | `/api/books/{id}`           | Delete a book           |

### Example request

```bash
curl -X POST http://localhost:8080/api/authors \
  -H "Content-Type: application/json" \
  -d '{"name": "Robert C. Martin"}'

curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title": "Clean Code", "isbn": "9780132350884", "author": {"id": 1}}'
```

## Project Structure

```
src/main/java/com/reebaguio/libraryapi/
├── LibraryApiApplication.java
├── controller/       # REST endpoints
├── model/            # JPA entities
├── repository/        # Spring Data repositories
└── exception/         # Custom exceptions
```

## Next Steps / Ideas

- Add DTOs and a service layer to separate persistence from API contracts
- Add pagination and search/filtering on `GET /api/books`
- Add integration tests with Testcontainers
- Containerize with Docker and add a docker-compose for local Postgres
- Deploy to AWS (great next step while learning AWS!)
