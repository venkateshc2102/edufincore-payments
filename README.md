# edufincore-payments

Payments & Event Processor Service for **EduFinCore**, built with **Quarkus `3.40.2.1` LTS**, **Java `25`**, **Quarkus REST**, **OIDC**, **Scheduler**, and **SmallRye Messaging Kafka**.

## Responsibilities
- RPC utility endpoints (`POST /internal/v1/actions/calculate-emi/{studentId}`, `POST /internal/v1/actions/trigger-reconcile`)
- Real-time payment processing & fraud/limit checks
- Kafka consumer/producer (`wallet.transfer.requested` → `payment.settled`)
- Recurring tuition auto-debit sweep, outbox poller & nightly reconciliation

## Current Endpoints
- `GET /q/health` (liveness, readiness, startup checks via `quarkus-smallrye-health`)

## Environment Variables (Local Defaults)

See [`.env.example`](./.env.example).

| Variable | Default | Description |
|---|---|---|
| `SERVER_PORT` | `8082` | HTTP port (`%test` uses random free port `0`) |
| `OIDC_ISSUER_URI` | `http://localhost:8180/realms/edufincore` | OIDC issuer URL (Keycloak → Entra ID → Cognito) |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9094` | Kafka broker address |

## Running Locally

### Prerequisites
- **JDK 25 (LTS)** *(or JDK 26, compiling `--release 25`)*
- Local infra running from [`edufincore`](https://github.com/<your-username>/edufincore) (`docker compose up -d`)

### Run Tests (Offline — No Docker Needed)
```powershell
# PowerShell (set JAVA_HOME if java is not on PATH)
$env:JAVA_HOME = "C:\Users\<you>\.jdks\openjdk-26.0.1"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
.\mvnw.cmd test
```
```bash
# macOS / Linux
./mvnw test
```
`%test` disables OIDC & Dev Services and binds `quarkus.http.test-port=0` so tests never collide with `edufincore-banking-core` (`:8081`).

### Run Service Live (`:8082`, Dev Mode)
```powershell
.\mvnw.cmd quarkus:dev
```
```bash
# macOS / Linux
./mvnw quarkus:dev
```
In Dev Mode, press **`r`** to re-run continuous tests, **`d`** for Quarkus Dev UI (`http://localhost:8082/q/dev/`), and **`q`** to quit.

### Verify
```powershell
curl.exe http://localhost:8082/q/health
# Expected: "status": "UP" with SmallRye Reactive Messaging liveness/readiness/startup UP
```

## Notes
- Pinned to **Quarkus `3.40.2.1` LTS** (December 2026 security-patched release).
- Maven Wrapper `3.3.4` (`mvnw` / `mvnw.cmd`) is included — no global Maven install required.
