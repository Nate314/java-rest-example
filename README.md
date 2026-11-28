# Java REST API Example

This repository includes a basic REST API built with Spring Boot 4 (Java 17), MySQL 8.4 and auth0 java-jwt.

I used these resources heavily to create this demo Java REST api:
- https://github.com/cagataygurturk/java-rest-example
- https://springframework.guru/spring-requestmapping-annotation/
- https://www.tutorialspoint.com/spring_boot/spring_boot_interceptor.htm

## Run with Docker

No local JDK/Maven/MySQL install required. From the repo root:

```
docker compose up --build
```

This builds the app with Maven on JDK 17, runs it on `eclipse-temurin:17-jre-alpine` as a non-root user with a read-only filesystem, and starts a `mysql:8.4` service seeded from `db/`. The API is then available at `http://localhost:8080` (or the port printed by `./run.sh`, see "Running side by side / port selection"), e.g.:

```
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "pw12345678"}'
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "pw12345678"}'
curl http://localhost:8080/math/add/3/4 -H "Authorization: Bearer <token from login>"
```

Stop it with `docker compose down` (add `-v` to also drop the MySQL data volume).

### Configuration and secrets

All configuration comes from environment variables. Nothing secret is committed or baked into the image. `docker-compose.yml` falls back to obvious local-only defaults so a fresh clone runs with one command. **Those defaults are for local demos only: copy `.env.example` to `.env` (git-ignored) and change every value before any non-local use.**

| Variable | Used by | Purpose |
| --- | --- | --- |
| `JWT_SECRET` | app | HMAC key for signing JWTs, at least 32 characters. Required: the app refuses to start without it. |
| `DB_URL` | app | JDBC URL (default `jdbc:mysql://localhost:3306/testing`, compose sets the `mysql` host). |
| `DB_USER`, `DB_PASSWORD` | app, mysql init | Credentials of the least-privilege app account. Required. No single quotes. |
| `MYSQL_ROOT_PASSWORD` | mysql, phpMyAdmin login | MySQL root password. The app never uses it. |
| `SWAGGER_ENABLED` | app | `true` (default) or `false` to disable Swagger UI and the OpenAPI document. |
| `APP_PORT`, `PMA_PORT`, `MYSQL_PORT` | compose | Host ports (defaults 8080, 8082, 3306; `run.sh` / `run.ps1` choose free ones). MySQL and phpMyAdmin bind to `127.0.0.1` only. |

The app account is created by `db/99-app-user.sh` on first initialisation of the data volume and only has `SELECT, INSERT` on `users` and `math_operations`: no `DROP`, `UPDATE`, `DELETE` or access to other schemas. Because the account is only created once, changing `DB_PASSWORD` in `.env` later has no effect on MySQL by itself.

`./run.sh` and `.\run.ps1` fill a new `.env` with random values for `MYSQL_ROOT_PASSWORD`, `DB_PASSWORD` and `JWT_SECRET` (the `secret` lines in `run.conf`). The two database passwords are skipped while the `mysql-data` volume exists, because MySQL keeps the passwords it was initialised with: the launcher prints a note and the stack falls back to the compose defaults. Keep `.env` as long as you keep the volume: if its generated passwords are lost, the app can no longer log in to MySQL. Rotate them as below, or run `./run.sh down -v` and delete `.env` to start over with new ones.

#### Rotating `DB_PASSWORD`

To keep the data, with the stack running:

1. `docker compose exec mysql mysql -uroot -p` (enter `MYSQL_ROOT_PASSWORD`), then run `ALTER USER 'app'@'%' IDENTIFIED BY '<new password>';` (use your `DB_USER` if it is not `app`).
2. Set `DB_PASSWORD=<new password>` in `.env`.
3. `docker compose up -d` (or `./run.sh up -d`) to recreate the app with the new value.

To throw the data away instead, change `.env` and run `docker compose down -v` before starting again.

Running without Docker: start MySQL 8 with the schema in `db/01-schema.sql`, create a user, then `JWT_SECRET=... DB_USER=... DB_PASSWORD=... mvn spring-boot:run`.

## Browsing the database (phpMyAdmin)

The compose stack also starts phpMyAdmin wired to the `mysql` service, bound to `http://localhost:8082` (default, `PMA_PORT`) on the local machine only. There is no auto-login: log in with the app account (`DB_USER`/`DB_PASSWORD`, read only browsing of `users` and `math_operations`) or as `root` with `MYSQL_ROOT_PASSWORD` for administration. Registered passwords are stored as bcrypt hashes, and `math_operations` is an audit log of every addition tied to the authenticated user.

## Running side by side / port selection

Several projects default to host port 8080, so two of them cannot run at once with a plain `docker compose up`. Each of these repos ships a small launcher that picks free ports for you:

```
./run.sh          # macOS, Linux, Git Bash
.\run.ps1         # Windows PowerShell
```

What it does:

1. If no `.env` exists it creates one (with a header comment saying it was generated). An existing `.env` is never overwritten: only the port variables (`APP_PORT`, `PMA_PORT`, `MYSQL_PORT`) are added or adjusted, and every other line and comment is kept.
2. For each port it starts at the default (or the value already in `.env`) and picks the first port that is free on this machine, scanning upward. A port counts as busy if anything, Docker or a native process, accepts a TCP connection on 127.0.0.1. Ports already picked in the same run are skipped.
3. If this project's stack is already running it leaves the ports alone and does not rebuild (rebuild with `./run.sh up --build -d`). If it is stopped, the ports in `.env` are re-checked and only busy ones are reassigned, so starting a second and third project back to back just works.
4. Runs `docker compose up --build -d` and prints the URLs using the ports it chose, for example `App: http://localhost:8081`.

Any arguments are passed straight to `docker compose` after the `.env` step, for example `./run.sh down`, `./run.sh logs -f` or `.\run.ps1 ps`.

Plain `docker compose up --build` still works exactly as before with the 8080 defaults (fine for a single project). `docker compose` has no pre-run hook, so only the launcher generates `.env`.

To pin ports by hand, edit `.env` (see `.env.example`). To start over, run `./run.sh down` and delete `.env`; the next launcher run picks ports again. The launcher needs `docker compose` v2 and, on macOS and Linux, bash; it uses only POSIX tools (`sed`, `awk`, `grep`).

`run.sh` and `run.ps1` are small stubs. The launcher itself lives in [compose-launcher](https://github.com/Nate314/compose-launcher), which is included here as a git submodule in the `compose-launcher` folder. A plain `git clone` leaves that folder empty, so the first launcher run fetches it with `git submodule update --init compose-launcher`. That step needs network access and a real git clone (a zip download cannot fetch it). To get it up front, clone with `git clone --recurse-submodules`. This project's ports, defaults and printed URLs live in `run.conf`. Plain `docker compose up --build` does not use the launcher or the submodule.

## API docs (Swagger)

With the app running, interactive API docs are at `http://localhost:8080/swagger-ui.html` and the raw OpenAPI 3 document at `http://localhost:8080/v3/api-docs` (replace 8080 with your `APP_PORT` if the launcher moved it). Both are excluded from JWT auth. Set `SWAGGER_ENABLED=false` to turn both off (recommended outside local demos).

The math endpoints are marked as secured (padlock icon). To call them from Swagger UI:

1. In `account-controller`, `POST /auth/register`, then `POST /auth/login`, and copy the JWT from the response.
2. Click **Authorize**, paste the token only (Swagger UI adds the `Bearer ` prefix itself), click **Authorize**, then **Close**.
3. Expand `math-controller`, click **Try it out**, then **Execute**.

## End-to-end tests (Playwright)

The `e2e/` folder has [Playwright](https://playwright.dev) tests that exercise the running app over HTTP (register, login, token lifetime, auth rejection, input validation, throttling, security headers) and drive Swagger UI in a real browser, including the Authorize flow. Start the app first, then set `BASE_URL` to the app URL printed by the launcher (it defaults to `http://localhost:8080`, which is only right if the app got port 8080):

```
cd e2e
npm install
npx playwright install chromium
BASE_URL=http://localhost:<APP_PORT> npx playwright test
```

(On Windows PowerShell: `$env:BASE_URL="http://localhost:<APP_PORT>"; npx playwright test`.) The tests forge tokens with `JWT_SECRET`. They read it from the environment, then from the repository's `.env` (where the launcher writes a random one), then fall back to the compose dev default. The login throttle test needs the app to see a stable client address, which is true for a normal local run.

Scripts (run from `e2e/`): `npm test` (all tests), `npm run test:headed`, `npm run test:smoke` (only tests tagged `@smoke`) and `npm run report` (opens the last HTML report). Every run writes an HTML report to `e2e/playwright-report/index.html`.

### Running the e2e tests in Docker

Nothing but Docker is needed: the official Playwright image already contains Node and the browsers, so there is no `npm install` or `npx playwright install` on the host. The image tag has to match the `@playwright/test` version, which `e2e/package.json` pins exactly (currently 1.63.0). Start the stack first and use the app URL the launcher printed as `BASE_URL` (8082 in the examples below, replace it with yours).

The named volume keeps the container's Linux `node_modules` apart from any `node_modules` on the host.

PowerShell:

```powershell
docker run --rm --ipc=host --network host -v "${PWD}:/repo" -v jre-e2e-node-modules:/repo/e2e/node_modules -w /repo/e2e -e BASE_URL=http://localhost:8082 mcr.microsoft.com/playwright:v1.63.0-noble sh -c "npm ci && npx playwright test"
```

Git Bash (`MSYS_NO_PATHCONV=1` stops Git Bash from rewriting the `/repo` paths into Windows paths):

```bash
MSYS_NO_PATHCONV=1 docker run --rm --ipc=host --network host -v "$(pwd -W):/repo" -v jre-e2e-node-modules:/repo/e2e/node_modules -w /repo/e2e -e BASE_URL=http://localhost:8082 mcr.microsoft.com/playwright:v1.63.0-noble sh -c "npm ci && npx playwright test"
```

`$(pwd -W)` gives the Windows form of the path. With plain `$PWD` (`/c/Users/...`) Docker Desktop mounts an empty folder and the run fails with "No tests found".

macOS and Linux: the Git Bash command without `MSYS_NO_PATHCONV=1` and with `$PWD` instead of `$(pwd -W)`.

- The tests read `JWT_SECRET` from the mounted repository's `.env`, so a launcher-generated secret needs nothing extra. If the app was started with a different value, pass it with `-e JWT_SECRET=...`.
- `--network host` lets the container reach the app at `localhost`. Linux supports it out of the box. Docker Desktop needs "Enable host networking" (Settings, Resources, Network, Docker Desktop 4.34 or newer).
- Without host networking, drop `--network host` and use `-e BASE_URL=http://host.docker.internal:8082` instead (on Linux also add `--add-host=host.docker.internal:host-gateway`).
- Results are written to `e2e/test-results` and the HTML report to `e2e/playwright-report` in the repository. On Linux those files are owned by root.
- Verified on Windows with Docker Desktop 4.41: all 28 tests pass in the container, with and without host networking. macOS and Linux were not tested.

## Endpoints

**Important:** `Content-Type: application/json` header must be present to use API.

Errors are JSON `{"message": "..."}` with no stack traces or internal detail.

### Account Controller
No authentication required
```
/auth/register [POST] {"username": "...", "password": "..."}

Creates a user (password stored as a bcrypt hash). Username: 3-64 characters of
letters, digits, . _ @ -. Password: at least 8 characters and at most 72 bytes
(bcrypt ignores anything longer). 400 on invalid input, 409 if the username is taken.

/auth/login [POST] {"username": "...", "password": "..."}

Returns a JWT valid for 15 minutes. 401 with the same body for an unknown user and
a wrong password (a dummy bcrypt check keeps timing similar). After 5 failed logins
for the same address and username within 15 minutes, 429 until the window passes.
```

### Math Controller
Requires `Authorization: Bearer <jwt>`. Missing, malformed, expired, forged or unsigned
tokens, and tokens for users that no longer exist, get 401. Every successful addition is
logged to `math_operations` with the authenticated username, both operands and the result.
```
/math/add [POST] {"a": a, "b": b}
/math/add/{a}/{b} [GET]

Both return {"value": a + b}. Non-numeric path operands return 400.
```

## Security notes

Summary of what is hardened and what is deliberately left as a follow-up.

- **Dependencies:** Spring Boot 4.2.x (Spring Framework 7, Tomcat 11, Jackson 3) with every version managed by Boot except the few libraries Boot does not manage, `mysql-connector-j`, current `org.json`, `gson` and `java-jwt` 4.x. Swagger moved from springfox (unmaintained, Boot 2.5 max) to springdoc-openapi.
- **JWT:** secret from `JWT_SECRET` (min 32 chars, fail fast), one `JwtService` owns signing and verification, HS256 only, issuer checked, 15 minute lifetime (`exp - iat = 900`).
- **Auth errors:** 401 JSON responses, no logging of headers, tokens or URLs. Public routes are matched by exact path, not URL substring.
- **Database:** app uses a least-privilege account, all SQL uses `PreparedStatement`, credentials come from the environment.
- **Containers:** non-root user, read-only root filesystem, all capabilities dropped, `no-new-privileges`, pinned major/minor base image tags, `.dockerignore` keeps secrets and config out of the image, MySQL and phpMyAdmin on `127.0.0.1` only.
- **Headers:** `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Cache-Control: no-store` on `/auth` and `/math`, no `Server` header.
- **Known limits / follow-ups:** the login throttle is in-memory and per instance (use a shared store or a gateway for multiple replicas), and it keys on the direct client address (behind a proxy, configure forwarded headers deliberately). Registration returns 409 for a taken username, which reveals whether a name exists. There is no TLS termination (put a reverse proxy in front), no refresh tokens or token revocation, and no CSP header (it would break Swagger UI's inline scripts).
