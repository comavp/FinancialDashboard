# AGENTS.md

Standalone Spring Boot 3.1.1 Telegram bot (`receipts-loader-bot`). It receives a JSON
file (FNS/OFD receipt export) sent as a Telegram document, parses it, and persists
receipts/items to PostgreSQL. Unrelated to the backend/frontend projects in the parent
repo — there is no aggregator pom and no Maven wrapper; run `mvn` from this directory.

## Layout quirk

Java sources live in a literal directory named `ru.comavp` (`src/main/java/ru.comavp/…`),
a single folder with a dot in the name, package `ru.comavp`. Do not "fix" the nesting.

## Build / run

```
mvn clean verify          # build + tests (project currently has no tests)
mvn spring-boot:run       # dev run
```

Will not start without env vars `TELEGRAM_API_TOKEN`, `BOT_NAME`, `DB_USER_NAME`,
`DB_USER_PASSWORD`, and a reachable Postgres at `localhost:5432` (schema `receipt_loader`).
A real token is hardcoded in `.idea/runConfigurations/App.xml` — do not reuse or commit new tokens.

## Database

PostgreSQL with Liquibase XML changelogs in `src/main/resources/liquibase/db/changelog/`
(`ddl-auto: none`). Add a new changeset and `<include>` it in `db.changelog-master.xml`;
never rely on Hibernate auto-DDL.

## Request flow

`TelegramBot` (long-polling, registered in `@PostConstruct`) → downloads the document via
`GetFile` + `ApiUtils.FILE_URL` → `ReceiptLoaderService.saveFileDate` parses a JSON array
into `Request` → `Receipt` → `Item`. Input shape: array of `{ _id, ticket.document.receipt|bso }`;
sample data in `src/main/resources/test1.json` / `test2.json`.

## Gotchas

- `ReceiptRepository` extends `JpaRepository<Receipt, String>` but `Receipt.id` is `Long` (latent mismatch).
- `Request.data` / `Request.metadata` are `String` fields mapped to `jsonb` via `@JdbcTypeCode(SqlTypes.JSON)`.
- Enums `RequestStatus` / `ReceiptType` are stored as `.toString()` strings, not JPA enum types.
- `ReceiptLoaderService` uses fragile coercion: `totalSum`/`quantity` via `asLong()`, `price` via
  `asDouble()`, `dateTime` via `LocalDateTime.parse` (several `// todo` markers remain).
- Entities/`BotProperties` use Lombok (`@Getter/@Setter/@Builder`).
