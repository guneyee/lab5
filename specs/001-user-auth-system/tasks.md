# Tasks: User Authentication System

**Input**: Design documents from `/specs/001-user-auth-system/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Test tasks are required. This plan enforces testing pyramid coverage and >=80% business-logic coverage.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no blocking dependency)
- **[Story]**: User story mapping (`US1`, `US2`, `US3`)
- Include exact file paths in each task

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize Express + TypeScript project skeleton and quality gates.

- [ ] T001 Initialize Node/TypeScript project and scripts in package.json
- [ ] T002 Create strict TypeScript config in tsconfig.json (`"strict": true`)
- [ ] T003 [P] Add lint/format configs in .eslintrc.cjs and .prettierrc
- [ ] T004 [P] Create environment configuration module in src/config/env.ts
- [ ] T005 [P] Create Express app bootstrap in src/app.ts and src/server.ts
- [ ] T006 [P] Add Jest + ts-jest configuration in jest.config.ts
- [ ] T007 Configure coverage thresholds (>=80% business logic) in jest.config.ts
- [ ] T008 [P] Create base folder structure under src/api, src/domain, src/security, src/db, tests

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement database, shared security primitives, and cross-cutting middleware used by all stories.

- [ ] T009 Create PostgreSQL schema migration for users/sessions/refresh_tokens/reset_tokens/auth_events in src/db/migrations/001_auth_schema.sql
- [ ] T010 [P] Implement database client/pool in src/db/client.ts
- [ ] T011 [P] Implement bcrypt hashing service in src/security/hashing/password-hasher.ts
- [ ] T012 [P] Implement JWT token service (access/refresh) in src/security/tokens/jwt-service.ts
- [ ] T013 [P] Implement auth audit event repository in src/db/repositories/auth-event-repository.ts
- [ ] T014 Implement zod request validators for auth endpoints in src/api/validators/auth.validators.ts
- [ ] T015 Implement global error handler and response sanitizer middleware in src/api/middleware/error-handler.ts
- [ ] T016 Implement anti-enumeration response helper in src/api/middleware/anti-enumeration.ts
- [ ] T017 Implement lockout/throttling policy service in src/domain/services/login-throttle-service.ts
- [ ] T018 Add JSDoc for foundational exported modules in src/security/** and src/db/**

**Checkpoint**: Foundation complete; user story work can proceed.

---

## Phase 3: User Story 1 - Register with Email and Password (Priority: P1) 🎯 MVP

**Goal**: Users can register with unique email/password credentials.

**Independent Test**: Registration succeeds for valid unique email; duplicate email registration is rejected.

### Tests for User Story 1

- [ ] T019 [P] [US1] Add unit tests for registration domain rules in tests/unit/auth/register-service.test.ts
- [ ] T020 [P] [US1] Add integration tests for POST /auth/register in tests/integration/auth/register.integration.test.ts
- [ ] T021 [US1] Validate registration-related coverage in tests/unit/auth/register-service.test.ts and coverage report

### Implementation for User Story 1

- [ ] T022 [P] [US1] Implement User entity and email normalization rules in src/domain/entities/user.ts
- [ ] T023 [P] [US1] Implement user repository create/findByEmail in src/db/repositories/user-repository.ts
- [ ] T024 [US1] Implement register service in src/domain/services/register-service.ts
- [ ] T025 [US1] Implement register controller/route in src/api/routes/auth/register.route.ts
- [ ] T026 [US1] Wire register route in src/api/routes/auth/index.ts
- [ ] T027 [US1] Add JSDoc for register service/controller/repository exports in src/domain/services/register-service.ts and src/api/routes/auth/register.route.ts

**Checkpoint**: US1 complete and independently testable.

---

## Phase 4: User Story 2 - Login + JWT Session Management (Priority: P2)

**Goal**: Users can log in, receive access/refresh tokens, refresh access token via rotation, and be blocked after absolute 24-hour session expiry.

**Independent Test**: Valid login issues token pair; refresh rotates refresh token; requests fail after session hard-expiry.

### Tests for User Story 2

- [ ] T028 [P] [US2] Add unit tests for login service/token issuance in tests/unit/auth/login-service.test.ts
- [ ] T029 [P] [US2] Add unit tests for refresh rotation logic in tests/unit/auth/refresh-service.test.ts
- [ ] T030 [P] [US2] Add integration tests for POST /auth/login and POST /auth/refresh in tests/integration/auth/session.integration.test.ts
- [ ] T031 [US2] Verify coverage >=80% for auth/session business logic via npm run test:coverage

### Implementation for User Story 2

- [ ] T032 [P] [US2] Implement session repository in src/db/repositories/session-repository.ts
- [ ] T033 [P] [US2] Implement refresh token repository in src/db/repositories/refresh-token-repository.ts
- [ ] T034 [US2] Implement login service (credential check + token pair issuance) in src/domain/services/login-service.ts
- [ ] T035 [US2] Implement refresh service (rotation + prior token invalidation) in src/domain/services/refresh-service.ts
- [ ] T036 [US2] Implement auth middleware for access token verification in src/api/middleware/authenticate-jwt.ts
- [ ] T037 [US2] Implement login/refresh routes in src/api/routes/auth/login.route.ts and src/api/routes/auth/refresh.route.ts
- [ ] T038 [US2] Enforce progressive throttling + temporary lockout in src/domain/services/login-throttle-service.ts and src/domain/services/login-service.ts
- [ ] T039 [US2] Add anti-enumeration behavior for login responses in src/api/routes/auth/login.route.ts
- [ ] T040 [US2] Add JSDoc for session/token services and auth middleware in src/domain/services/login-service.ts, src/domain/services/refresh-service.ts, src/api/middleware/authenticate-jwt.ts

**Checkpoint**: US2 complete and independently testable.

---

## Phase 5: User Story 3 - Password Reset via Email (Priority: P3)

**Goal**: Users can request password reset and confirm reset via one-time token expiring in 60 minutes.

**Independent Test**: Reset request returns generic response; valid reset token updates password; expired/used token is rejected.

### Tests for User Story 3

- [ ] T041 [P] [US3] Add unit tests for reset token lifecycle in tests/unit/auth/password-reset-service.test.ts
- [ ] T042 [P] [US3] Add integration tests for reset request/confirm endpoints in tests/integration/auth/password-reset.integration.test.ts
- [ ] T043 [US3] Verify coverage impact and ensure >=80% business-logic threshold in coverage report

### Implementation for User Story 3

- [ ] T044 [P] [US3] Implement password reset token repository in src/db/repositories/password-reset-token-repository.ts
- [ ] T045 [P] [US3] Implement email dispatch abstraction interface in src/domain/services/email-service.ts
- [ ] T046 [US3] Implement password reset request service in src/domain/services/password-reset-request-service.ts
- [ ] T047 [US3] Implement password reset confirm service in src/domain/services/password-reset-confirm-service.ts
- [ ] T048 [US3] Implement reset routes in src/api/routes/auth/password-reset.route.ts
- [ ] T049 [US3] Enforce 60-minute reset token expiry in src/domain/services/password-reset-request-service.ts and src/domain/services/password-reset-confirm-service.ts
- [ ] T050 [US3] Add anti-enumeration behavior for reset request responses in src/api/routes/auth/password-reset.route.ts
- [ ] T051 [US3] Add JSDoc for password-reset services/routes in src/domain/services/password-reset-*.ts and src/api/routes/auth/password-reset.route.ts

**Checkpoint**: US3 complete and independently testable.

---

## Phase 6: Polish & Cross-Cutting

**Purpose**: Final hardening, documentation, and contract conformance.

- [ ] T052 [P] Add contract tests aligned with contracts/auth-api.yaml in tests/contract/auth.contract.test.ts
- [ ] T053 [P] Add repository-level integration tests for Postgres persistence in tests/integration/db/auth-repositories.integration.test.ts
- [ ] T054 Run quickstart verification scenarios from specs/001-user-auth-system/quickstart.md
- [ ] T055 Finalize API docs/JSDoc completeness across changed files in src/**
- [ ] T056 Enforce and verify final >=80% coverage gate in CI config and local run scripts
- [ ] T057 Perform clean-code refactor pass on auth services and controllers in src/domain/services/** and src/api/routes/auth/**

---

## Dependencies & Execution Order

### Phase Dependencies

- Setup (Phase 1): starts immediately
- Foundational (Phase 2): depends on Setup
- User Stories (Phases 3-5): depend on Foundational
- Polish (Phase 6): depends on completion of desired user stories

### User Story Dependencies

- US1 (P1): independent after Phase 2
- US2 (P2): depends on US1 user repository and foundational token/database primitives
- US3 (P3): depends on US1 user repository and foundational hashing/database primitives

### Within Each User Story

- Tests first (must fail before implementation)
- Entity/repository before service
- Service before route/controller
- Implementation before JSDoc finalization

### Parallel Opportunities

- Setup tasks marked [P] can run concurrently
- Foundational tasks marked [P] can run concurrently
- Within each story, [P] tasks can run in parallel where file paths do not conflict

---

## Parallel Example: User Story 2

```bash
# Parallel test work
Task: "T028 [US2] unit tests for login service"
Task: "T029 [US2] unit tests for refresh service"
Task: "T030 [US2] integration tests for login/refresh"

# Parallel implementation work
Task: "T032 [US2] implement session repository"
Task: "T033 [US2] implement refresh token repository"
```

---

## Implementation Strategy

### MVP First (US1)
1. Complete Phase 1 and Phase 2
2. Deliver Phase 3 (US1)
3. Validate registration end-to-end

### Incremental Delivery
1. Add US2 (login/session) and validate token lifecycle
2. Add US3 (password reset) and validate expiry + anti-enumeration
3. Complete cross-cutting polish and contract verification

### Team Parallelization
- Engineer A: API routes/controllers
- Engineer B: domain services/security
- Engineer C: tests/contracts/integration

---

## Notes

- All tasks include concrete file paths for direct implementation handoff.
- `[P]` indicates safe parallelism; otherwise execute sequentially.
- Story tags `[US1]`, `[US2]`, `[US3]` ensure traceability to spec priorities.
- Coverage and JSDoc are hard gates per constitution.
