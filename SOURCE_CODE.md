# Source Code Overview — cheap-py (Python)

All packages live under `packages/`.

| Directory | Contents |
|-----------|----------|
| `packages/cheap-core/` | Core CHEAP protocols and implementations — the foundational library (stdlib only, no external deps). |
| `packages/cheap-json/` | High-performance JSON serialization/deserialization using orjson with native UUID and datetime support. |
| `packages/cheap-db-sqlite/` | Async SQLite persistence (aiosqlite) with full schema management and in-memory support for testing. |
| `packages/cheap-db-postgres/` | Async PostgreSQL persistence (asyncpg) with connection pooling and JSONB support. |
| `packages/cheap-db-mariadb/` | Async MariaDB/MySQL persistence (aiomysql) with connection pooling. |
| `packages/cheap-rest/` | FastAPI-based REST API with automatic OpenAPI docs and configurable database backends. |
| `packages/cheap-rest-client/` | Async Python REST client (httpx) for the `cheap-rest` API with type-safe request/response models. |
| `packages/integration-tests/` | Cross-database integration tests covering consistency, end-to-end REST, and client workflows. |
