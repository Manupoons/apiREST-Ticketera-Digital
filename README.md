# Ticketera Digital

Spring Boot application to manage a digital ticketing system: **events**, **people (PR / promoters)**, the **relations** between them and the **ticket purchases** for each event. It started as a JSON REST API and later gained a server-rendered web UI (Thymeleaf + Bootstrap) on top of the same layers.

## Stack

Java 22 · Spring Boot 3.2.5 · Spring Web · Spring Data JPA (Hibernate) · MySQL · Thymeleaf · Bootstrap · Bean Validation · Lombok · JUnit 5 + MockMvc · Maven

## Domain model

| Entity | Table | Description |
|---|---|---|
| `Evento` | `evento` | Event: name, date, time, organising company |
| `Persona` | `personarpp` | Person (PR): name, email, phone, leave date |
| `RelEventoPersona` | `evento_persona_relacion` | Many-to-many link between events and people |
| `Compra` | `compras` | Purchase: client name, number of tickets, date, event (and optionally the person who sold it) |

## Architecture

Classic layered structure under `src/main/java/org/api`:

```
web/          Controller (routes under /api)
servicio/     Service interfaces + implementations (business rules)
dao/          Spring Data JPA repositories
domain/       JPA entities and DTOs
Mapper/       Entity <-> DTO mappers
validations/  Input validation rules
exception/    Custom exceptions + @ControllerAdvice error handling
config/       Web configuration
utils/        Date conversion helpers
```

## Validation rules

Inputs are validated before reaching the database and rejected with a custom exception and an error page. For example, a purchase requires a client name (letters and spaces only, max. 50 characters), between 1 and 20 tickets, a purchase date and an existing event. Events require name, date, time and company.

## Routes

Everything lives under `/api`:

| Area | Routes |
|---|---|
| Home | `GET /api` |
| Events | `GET /eventos`, `GET /evento/nuevo`, `POST /evento/guardar`, `GET\|POST /evento/editar/{id}`, `GET /evento/eliminar/{id}` |
| People | `GET /personas`, `GET /personas/evento/{idEvento}`, `GET /persona/nueva`, `POST /persona/guardar`, `GET\|POST /persona/editar/{id}`, `GET /persona/eliminar/{id}` |
| Event ↔ person | `GET /relsEventosPersonas`, `GET /relEventoPersona/nueva`, `POST /relEventoPersona/guardar`, `GET /relEventoPersona/eliminar/{id}` |

## Run it

Requirements: JDK 22, Maven (or the included `mvnw`) and a running MySQL server.

1. Create the database:
   ```sql
   CREATE DATABASE apirest;
   ```
2. Copy `.env.example` to `.env` and fill in your MySQL credentials (`DB_USERNAME`, `DB_PASSWORD`). `.env` is git-ignored and loaded by Spring Boot via `spring.config.import`; real environment variables work too.
3. Start the app:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Open http://localhost:8080/api

## Tests

`src/test/java/org/api/ApiRestApplicationTests.java` holds 67 integration tests (JUnit 5, MockMvc, `@SpringBootTest` + `@Transactional`, so each test rolls back), grouped with `@Nested` classes by feature: purchases, purchases with person, events, people and event–person relations. They cover valid and invalid input (bad ids, empty or malformed fields, limits on ticket numbers).

```bash
./mvnw test
```

They need the MySQL database from the previous section.

## Project status

The tests were written against the JSON REST endpoints of the earlier version. In the latest commits the controller was moved to server-rendered pages, and the purchase (`compras`) routes and the JSON error handlers are currently commented out in `Controller.java` and `CustomExceptionHandler.java`. Re-enabling them and bringing the tests in line with the current controller is the next step.
