# MVP readiness verification

Release-candidate verification was repeated on 2026-12-24 from `chore/release-polish`.

## Automated verification

- `mvn -o -B clean spotless:check verify`: 107 backend tests passed across 21 suites. Coverage includes the PostgreSQL/Redis/Kafka Testcontainers paths for the HTTP customer journey, authentication and refresh rotation, booking/payment/refund lifecycle and reconciliation, administrator protection, idempotency, seat-lock expiration and contention, Flyway migrations, authorization and organizer ownership, QR validation/redemption, notifications, and outbox retry/deduplication.
- `npm test`: 67 frontend tests passed across 11 files.
- `npm run test:coverage`: 67 tests passed; 74.58% statement, 63.98% branch, 74.68% function, and 76.65% line coverage.
- `npm run lint`, `npm run typecheck`, and `npm run build`: passed.
- `npm run test:e2e`: 5 Chromium journeys passed after correcting a stale organizer-dashboard heading assertion.

## Container verification

`docker compose -p eventpass-mvp-readiness --profile application up -d --build --wait` was run with a temporary JWT secret and a new PostgreSQL volume. PostgreSQL, Redis, Kafka, and the backend became healthy. Application liveness and readiness both returned `UP`; Flyway reached migration 12; Redis returned `PONG`; and Kafka provisioned the booking, event, notification, payment, ticket, and configured dead-letter topics.

The first Compose run exposed an invalid Kafka advertised listener for container-to-container traffic. Compose now separates the `INTERNAL` listener at `kafka:29092` from the host `EXTERNAL` listener at `localhost:9092`, waits for broker health, and starts the application only after Kafka is healthy. A clean second run contained no topic-provisioning, unknown-topic, or broker-connectivity errors. The temporary containers, network, and PostgreSQL volume were removed after verification.

No load-test performance result is claimed; the k6 suite requires a separately seeded, production-like performance environment.

## Remaining production limitations

- Payments use the sandbox provider; a real provider integration, webhook authentication, and provider-specific operational procedures remain deployment work.
- The repository supplies hardened containers and deployment requirements, but intentionally does not prescribe cloud infrastructure. A production deployment still needs an external secrets manager, managed TLS, monitoring and alert routing, durable backup storage, and environment-specific capacity and disaster-recovery validation.
- Performance targets are not claimed until the documented k6 scenarios run against a production-like environment.
