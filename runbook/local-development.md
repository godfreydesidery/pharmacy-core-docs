# Local development

You need JDK 21 or later (CI and the image run Java 25), Maven 3.9 and Node 26 with the Angular CLI (Angular 22 refuses older Node). You don't need to install a database.

## 1. API

```bash
cd pharmacy-core-api
mvn -pl application/pharmacy-core -am spring-boot:run -Dspring-boot.run.profiles=local
```

- It starts an embedded PostgreSQL on port 54330, with its data in `application/pharmacy-core/target/local-postgres` and the production roles. It then migrates all schemas.
- **PostgreSQL major versions (QA-OPS-4).** The build bundles PostgreSQL 18. A data directory made by another major (the demo database, QA copies and the world's `.data/postgres` made before the move to 18 are PostgreSQL 17: see their `PG_VERSION`) is refused at start with what to do. Either start that directory with a matching server on the same port first (`pg_ctl -D <dir> -o "-p <port>" -l <log> -w -t 120 start`; the API then uses the running server), upgrade it with `pg_upgrade`, or point `PHARMACY_LOCAL_DATA` at a new directory and let it seed.
- It creates the root administrator and the demo tenant **Afya Pharmacy (AFYA)**, with branches HQ and MBZ.
- API: `http://localhost:8080/api/v1`
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Health: `http://localhost:8080/actuator/health`

| Who | Email | Password |
|---|---|---|
| Root administrator | `root@pharmacy.local` | `Root#2026` |
| Afya admin | `admin@afya.co.tz` | `Afya#2026` |
| Afya cashier (HQ) | `cashier@afya.co.tz` | `Cashier#2026` |

## 2. Web

```bash
cd pharmacy-core-web
npm install
npm start          # ng serve on http://localhost:4200, proxying /api to :8080
```

## 3. Common tasks

| Task | How |
|---|---|
| Reset the local database | Stop the API, then delete `pharmacy-core-api/application/pharmacy-core/target/local-postgres` |
| Use another DB port or data directory | `PHARMACY_LOCAL_DB_PORT=54331`, `PHARMACY_LOCAL_DATA=/path` |
| Run all tests | `mvn verify` in `pharmacy-core-api` |
| Fix formatting | `mvn spotless:apply` |
| Module diagrams | `mvn -pl architecture-tests -am verify`, then open `architecture-tests/target/spring-modulith-docs` |
| Run against Docker PostgreSQL | `docker compose up --build` in `pharmacy-core-api` |
