# Task Manager API

A RESTful API for task management built with Spring Boot. Demonstrates clean layered architecture (Controller → Service → Repository), input validation, and integration testing.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Spring Boot 2.7 |
| Persistence | Spring Data JPA + H2 |
| Validation | Bean Validation (JSR-380) |
| Testing | JUnit 5 + MockMvc |
| Build | Maven |

## Getting Started

**Prerequisites:** Java 11+, Maven 3.6+

```bash
git clone https://github.com/YOUR_USERNAME/task-manager-api.git
cd task-manager-api
mvn spring-boot:run
```

The API will be available at `http://localhost:8080`.  
H2 console (for inspecting the in-memory DB): `http://localhost:8080/h2-console`

## API Reference

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks?status=PENDING` | Filter by status |
| `GET` | `/api/tasks?search=keyword` | Search by title |
| `GET` | `/api/tasks/{id}` | Get task by ID |
| `POST` | `/api/tasks` | Create a task |
| `PUT` | `/api/tasks/{id}` | Update a task |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

### Task Status Values
- `PENDING` — not started (default)
- `IN_PROGRESS` — work in progress
- `COMPLETED` — done

### Request / Response Example

**POST** `/api/tasks`

```json
{
  "title": "Implement authentication",
  "description": "Add JWT-based login with Spring Security",
  "status": "PENDING"
}
```

**Response** `201 Created`

```json
{
  "id": 4,
  "title": "Implement authentication",
  "description": "Add JWT-based login with Spring Security",
  "status": "PENDING",
  "createdAt": "2024-01-15T10:30:00",
  "updatedAt": "2024-01-15T10:30:00"
}
```

### Error Handling

The API returns standard HTTP status codes:

| Code | Meaning |
|---|---|
| `201` | Resource created |
| `400` | Validation error (e.g. blank title) |
| `404` | Task not found |
| `204` | Deleted successfully |

Validation error response body:

```json
{
  "status": 400,
  "errors": ["Title is required"]
}
```

## Running the Tests

```bash
mvn test
```

Tests use `@SpringBootTest` + `MockMvc` — they spin up the full application context and hit the real in-memory DB, verifying behavior end-to-end without mocking the persistence layer.

## Project Structure

```
src/
├── main/
│   ├── java/com/portfolio/taskmanager/
│   │   ├── TaskManagerApplication.java   # Entry point
│   │   ├── controller/TaskController.java # HTTP layer
│   │   ├── service/TaskService.java       # Business logic
│   │   ├── repository/TaskRepository.java # Data access
│   │   └── model/Task.java               # Entity + validation
│   └── resources/
│       ├── application.properties
│       └── data.sql                      # Seed data
└── test/
    └── java/com/portfolio/taskmanager/
        └── TaskControllerTest.java
```

## Design Decisions

- **H2 in-memory DB** — zero-config local setup; swap for PostgreSQL via a single `application.properties` change.
- **Constructor injection** — preferred over `@Autowired` fields for testability and immutability.
- **`ResponseStatusException`** — keeps the service layer clean; no need for a custom exception hierarchy for a project of this size.
- **Integration tests over unit tests** — for CRUD APIs, testing the full stack (HTTP → DB) catches more real bugs than mocking the repository.

## What I Would Add Next

- [ ] JWT authentication with Spring Security
- [ ] Pagination for `GET /api/tasks`
- [ ] PostgreSQL profile for production
- [ ] Swagger / OpenAPI docs
- [ ] GitHub Actions CI pipeline

## License

MIT
