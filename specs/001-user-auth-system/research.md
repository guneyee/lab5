# Research: User Authentication System

## Decision 1: Express.js + TypeScript strict mode
- Decision: Use Express.js with TypeScript (`strict: true`) for API layer and service orchestration.
- Rationale: Matches requested stack, strong ecosystem support, and aligns with constitution requirement for strict typing.
- Alternatives considered: Fastify (better baseline performance, but not requested), NestJS (higher framework overhead for current scope).

## Decision 2: PostgreSQL as source of truth
- Decision: Use PostgreSQL for users, sessions, refresh-token lineage, reset requests, and audit events.
- Rationale: Relational consistency for auth-critical state transitions and revocation/expiry checks.
- Alternatives considered: Redis-only session storage (insufficient durable audit/history), MongoDB (weaker fit for relational auth flows).

## Decision 3: Password hashing with bcrypt
- Decision: Use `bcrypt` with a configurable cost factor (start with 12) and gradual upgrade path.
- Rationale: Requested dependency and strong, battle-tested password hashing approach.
- Alternatives considered: Argon2id (excellent modern choice, but out of requested dependency scope).

## Decision 4: JWT access tokens + rotating refresh tokens
- Decision: Issue short-lived access JWT (15-30 min) and rotate refresh tokens on each refresh, with immediate invalidation of previous token.
- Rationale: Balances UX and security while addressing replay risk.
- Alternatives considered: 24-hour single JWT (larger compromise window), opaque server-only tokens (less portable for downstream API auth).

## Decision 5: Absolute 24-hour session lifetime
- Decision: Enforce hard 24-hour session cap from initial login regardless of refresh activity.
- Rationale: Explicit requirement from spec and clear security boundary.
- Alternatives considered: Sliding window extension (improves UX but weakens deterministic session bounds).

## Decision 6: Anti-enumeration responses
- Decision: Return generic success-style responses for login and reset requests regardless of account existence.
- Rationale: Prevents account discovery through endpoint behavior.
- Alternatives considered: Explicit account-not-found responses (higher user clarity but security leakage).

## Decision 7: Progressive throttling + temporary lockout
- Decision: Apply progressive delay and temporary lockout after repeated failed login attempts.
- Rationale: Mitigates brute-force attacks while avoiding permanent lockouts.
- Alternatives considered: No throttling (insufficient security), fixed static lockout only (less adaptive).

## Decision 8: Reset token lifetime
- Decision: Password reset token expires in 60 minutes.
- Rationale: Security and practical completion balance.
- Alternatives considered: 15 minutes (too strict for delayed email), 24 hours (too permissive).

## Decision 9: Testing strategy with Jest
- Decision: Use Jest for unit and integration tests, plus Supertest for API integration validation.
- Rationale: Requested framework and supports testing pyramid execution.
- Alternatives considered: Vitest (faster dev-loop but not requested), Mocha/Chai (more setup overhead).

## Decision 10: Coverage and documentation gates
- Decision: Enforce >=80% business-logic coverage and mandatory JSDoc on exported surfaces in CI.
- Rationale: Direct constitution compliance and maintainability requirements.
- Alternatives considered: Lower coverage thresholds (insufficient quality gate), docs-on-demand (inconsistent API contracts).
