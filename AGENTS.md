# AGENTS.md

Multi-project financial dashboard. Three **independent** builds at the repo root — there is
**no aggregator pom** and **no Maven wrapper**. Build/run/test each project inside its own
directory. Git remote is `github.com/comavp/FinancialDashboard`; default branch is `main`.

## Layout

- `financial-dashboard-backend/` — Spring Boot web API (the one the frontend talks to).
- `financial-dashboard-frontend/` — Vue 3 SPA.
- `receipts-loader-bot/` — standalone Telegram bot, unrelated to the frontend.

## Backend (`financial-dashboard-backend`)

Spring Boot 3.1.1, **pom pins Java 19** (`<source>/<target>19</source>`). Local toolchain may be
newer (JDK 21 compiles target 19 fine). Runs on **port 8081**, H2 in-memory DB.

- Entrypoint: `src/main/java/ru/comavp/dashboard/Application.java`.
- Layers: `controller` → `service` → `repository` (Spring Data JPA) → `model/entity`, with
  `model/dto` for API shapes and `model/mappers` (**MapStruct**) for entity<->DTO mapping.
  Never hand-edit mapper output; it is generated into `target/generated-sources`.
- Schema comes from **Liquibase** YAML files in `src/main/resources/liquibase/*.yaml`
  (`ddl-auto: none` in prod). Add a changeset there, don't rely on Hibernate auto-DDL.
- Excel import is a core feature (`ImportController`/`ImportService`, Apache POI). Sheet/anchor
  strings are configured under the `import:` block in `application.yml`.

Commands (run from `financial-dashboard-backend/`):

```
mvn spring-boot:run          # dev server on http://localhost:8081
mvn clean verify             # build + tests
mvn -Dtest=InvestTransactionsControllerTest test            # single test class
mvn -Dtest=SomeTest#methodName test                         # single method
```

Test notes:
- Controller tests use `@WebMvcTest` + `@MockBean` (service mocked); repository tests use
  `@DataJpaTest` + `TestEntityManager`. Service/repository integration tests run against H2.
- Test `application.yml` disables Liquibase and sets `ddl-auto: update` — schema is built from
  entities, so prod migrations and test schema can diverge.
- Fixtures are real spreadsheets in `src/test/resources/*.xlsx`; `ClearInMemoryDbExtension`
  truncates tables between tests.
- Dependency `ru.ex-data:moex2:1.0.0` (MOEX market data) is **not on Maven Central**; it must be
  present in your local `~/.m2` or a configured mirror, otherwise the build fails to resolve.

## Frontend (`financial-dashboard-frontend`)

Vue 3 via vue-cli-service 5, **Options API**. `@` alias → `src` (see `jsconfig.json` + jest config).

Commands (run from `financial-dashboard-frontend/`):

```
npm install
npm run serve      # dev server
npm run build
npm run lint
npx jest           # run tests once (CI / non-interactive)
npx jest src/tests/TransactionRow.test.js      # single file
npx jest -t "renders header"                    # single test by name
```

Gotchas:
- `npm test` is `jest --watch` (interactive) — it will not run headlessly; call `npx jest` instead.
- Backend API URLs are **hardcoded** as `http://localhost:8081/api/...` in each page under
  `src/pages/*.vue`. There is no dev proxy and no env config — start the backend on 8081 first.
- Shared table/list components are registered **globally** by their `name` option through
  `src/components/ui/index.js`. A new shared component added under `ui/` must be exported from
  that index or it won't resolve in templates. Page-local components (e.g. `Navbar`) are imported
  normally instead.
- UI copy (headings, table columns) is in Russian.

## Bot (`receipts-loader-bot`)

Spring Boot 3.1.1 + `telegrambots` 6.9.0, PostgreSQL (`schema=receipt_loader`), Liquibase XML
changelogs under `src/main/resources/liquibase/db/changelog/`.

- Will **not start without env vars**: `TELEGRAM_API_TOKEN`, `BOT_NAME`, `DB_USER_NAME`,
  `DB_USER_PASSWORD` (referenced by `application.yml`). Needs a reachable Postgres.
- Quirk: Java sources live in a literal directory named `ru.comavp` (single folder with a dot),
  package `ru.comavp` — do not "fix" the nesting unless intentionally reorganizing.
