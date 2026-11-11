# Progress

## Current phase
**Phase 1: Backend skeleton**

**Next up:** Step 3 — Flyway `V1__init.sql` creating the `item` table.

## Decisions
- Monorepo: backend lives in `hoard-api/` inside this repo
- Maven (not Gradle) for the backend
- Spring Boot 4.1.2 (not 3 — Spring Boot 3.x is past end of free support and no longer on Initializr)
- Java 21
- Base package: `com.hoard.api`
- Local Postgres: `postgres:17` (matches Neon) in Docker, mapped to host port **5433** (Homebrew Postgres 18 already uses 5432)
- Local credentials live in `hoard-api/.env` (gitignored); `.env.example` is committed. Both Docker Compose and Spring (`local` profile) read it.

## Phase 1 steps
- [x] 1. Generate `hoard-api` project (Web, Data JPA, Validation, Flyway, PostgreSQL, Testcontainers)
- [x] 2. Docker Compose Postgres + `application-local` config from env vars, `ddl-auto: validate`
- [ ] 3. `V1__init.sql` — `item` table
- [ ] 4. `Item` JPA entity
- [ ] 5. `ItemRepository`
- [ ] 6. `ItemRequest` / `ItemResponse` records with validation
- [ ] 7. `ItemService`
- [ ] 8. `ItemController`
- [ ] 9. Global exception handler (`ProblemDetail`)
- [ ] 10. Testcontainers integration test (pin Postgres image version — generated config uses `postgres:latest`)

## Concepts learned
- **Flyway vs Hibernate:** Flyway owns the schema via versioned SQL migrations; Hibernate only validates. Flyway stores checksums in `flyway_schema_history`, so editing an already-run migration fails startup.
- **Maven wrapper (`./mvnw`):** pins the Maven version per project; no global install needed.
- **Auto-configuration:** Spring Boot creates beans based on the classpath. JPA + Postgres driver on the classpath → it tries to build a `DataSource` and fails without a URL.
- **Boot 4 starters:** `spring-boot-starter-webmvc` (was `-web`), separate `spring-boot-starter-flyway`, per-feature `*-test` starters.
- **Testcontainers files:** `TestcontainersConfiguration` and `TestHoardApiApplication` come from the Testcontainers dependency (not JUnit). `@ServiceConnection` wires the container's connection details into the `DataSource` automatically.
- **Docker basics:** image = class, container = object. Containers give a pinned, reproducible, disposable Postgres that anyone can start with one command.
- **Port mapping:** `"5433:5432"` = host port : container port.
- **Named volumes:** `docker compose down` keeps data; `down -v` deletes it. `POSTGRES_*` env vars only apply when the volume is first created.
- **Profiles:** `application.properties` always loads; `application-local.properties` only with the `local` profile. Settings that must apply everywhere (`ddl-auto=validate`) go in the base file.
- **Placeholders:** `${NAME}` looks up a property/env var. Typos fail quietly: an unknown property name (`dll-auto`) is ignored, and a bad placeholder (`{X}` or `${$X}`) is sent as literal text.
- **`.env` vs properties format:** Compose strips quotes/spaces; Spring's properties format keeps them and treats `\` as an escape.
- **Reading stack traces:** start at the last `Caused by:` for the root cause; the frames above show which component hit it (here, Flyway opening the first connection).
