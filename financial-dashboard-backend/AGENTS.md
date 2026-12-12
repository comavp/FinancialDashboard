# AGENTS.md

Spring Boot 3.1.1 web API — the backend the `financial-dashboard-frontend` Vue SPA talks to.
Runs on **port 8081**, H2 in-memory DB. This directory is its own Maven project (no parent
aggregator, no wrapper); run every command from here.

## Commands

```
mvn spring-boot:run          # dev server on http://localhost:8081
mvn clean verify             # build + tests
mvn -Dtest=InvestTransactionsControllerTest test           # single test class
mvn -Dtest=SomeTest#methodName test                        # single method
```

## Stack & layout

- Entrypoint: `src/main/java/ru/comavp/dashboard/Application.java`.
- Layers: `controller` → `service` → `repository` (Spring Data JPA) → `model/entity`, with
  `model/dto` for API shapes and `model/mappers` (**MapStruct**) for entity<->DTO mapping.
  MapStruct output is generated into `target/generated-sources` — never hand-edit it; edit the
  mapper interfaces.
- Schema is defined by **Liquibase** YAML changesets under
  `src/main/resources/liquibase/*.yaml` (`db.changelog-dashboard.yaml` is the root).
  `ddl-auto: none` in prod — add a Liquibase changeset for schema changes, do not rely on
  Hibernate auto-DDL.
- pom pins Java 19 (`<source>/<target>19`); a local JDK 21 compiles target 19 fine.

## Excel import (core feature)

- `ImportController` + `ImportService` (Apache POI). Sheet/anchor strings are configured under
  the `import:` block in `application.yml`, bound to `config/ImportProperties.java`.
  The strings are Russian (e.g. sheet name `"История"`, anchor `"Тикер"`).
- `MoexService` calls the MOEX ISS API via `ru.ex-data:moex2:1.0.0` — this dependency is **not
  on Maven Central**; it must be present in local `~/.m2` or a configured mirror, or the build
  fails to resolve.

## Tests

- Controller tests: `@WebMvcTest` + `@MockBean` (service mocked, MockMvc). Repository tests:
  `@DataJpaTest` + `TestEntityManager`. Service/repository integration tests run against H2.
- Test `src/test/resources/application.yml` **disables Liquibase** and sets `ddl-auto: update`,
  so schema is built from entities — prod migrations and test schema can diverge.
- `config/ClearInMemoryDbExtension` truncates tables before each test; add it to any
  integration test that writes to the DB.
- Fixtures are real spreadsheets in `src/test/resources/*.xlsx` (2017–2024 + `test_file.xlsx`).
- `npx`-style single-test runs use `-Dtest=` (see Commands); there is no wrapper.

## API surface

All endpoints are under `/api/*`. Import is multipart `POST /api/import-data/**` (file param
named `file`); `invest-transactions`, `replenishment-transactions`, `income-transactions`,
`expenses-transactions` each expose `GET`, a `POST /filter`, and some `GET /count` / `/portfolio`.
Controllers are `@CrossOrigin` for the SPA on a different origin.
