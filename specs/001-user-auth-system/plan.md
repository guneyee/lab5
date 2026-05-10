# Implementation Plan: User Authentication System

**Branch**: `001-user-auth-jwt` | **Date**: 2026-05-11 | **Spec**: `/specs/001-user-auth-system/spec.md`
**Input**: Feature specification from `/specs/001-user-auth-system/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Build an authentication service that supports email/password registration, JWT-based login, rotating refresh-token sessions with a hard 24-hour expiry, and password reset via email. The implementation uses Express.js + TypeScript (`strict`), PostgreSQL for persistence, `bcrypt` for credential hashing, and JWT tokens for authentication. Testing uses Jest with a testing-pyramid strategy and a business-logic coverage gate of >=80%.

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: TypeScript 5.x on Node.js 20 LTS  
**Primary Dependencies**: Express.js, `pg`, `bcrypt`, `jsonwebtoken`, `zod`, `dotenv`  
**Storage**: PostgreSQL 15+  
**Testing**: Jest (unit + integration), Supertest for HTTP integration checks  
**Target Platform**: Linux containerized backend service
**Project Type**: Web service API  
**Performance Goals**: p95 login and token refresh <=500ms under nominal load; p95 registration <=700ms  
**Constraints**: Absolute 24-hour session lifetime, 60-minute reset-token lifetime, anti-enumeration responses, progressive lockout/throttling  
**Scale/Scope**: Initial release target 10k registered users, peak 100 concurrent auth requests

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [x] Clean Code First: service boundaries are explicit (`auth`, `session`, `password-reset`, `audit`) and responsibilities are separated.
- [x] TypeScript Strict Mode: implementation mandates `"strict": true`; no blanket type escapes are allowed.
- [x] Testing Pyramid: plan prioritizes unit tests for domain/services and targeted integration tests for API + persistence.
- [x] Coverage Gate: CI enforces >=80% business-logic line coverage.
- [x] JSDoc Completeness: exported modules and public contracts require JSDoc.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
src/
├── api/
│   ├── middleware/
│   ├── routes/
│   └── validators/
├── config/
├── db/
│   ├── migrations/
│   └── repositories/
├── domain/
│   ├── entities/
│   └── services/
├── security/
│   ├── hashing/
│   └── tokens/
└── app.ts

tests/
├── contract/
├── integration/
└── unit/
```

**Structure Decision**: Single backend web-service structure selected to implement authentication APIs with clear domain, persistence, and transport boundaries. This aligns with clean-code and testability requirements while keeping scope focused for the feature.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| None | N/A | N/A |

## Post-Design Constitution Check

*GATE: Re-evaluated after Phase 1 design artifacts (`research.md`, `data-model.md`, `contracts/`, `quickstart.md`).*

- [x] Clean Code First: design artifacts preserve explicit boundaries between API, domain, security, and persistence layers.
- [x] TypeScript Strict Mode: all design choices assume strict typing for domain contracts and repository/service interfaces.
- [x] Testing Pyramid: quickstart and contract definitions support unit-heavy strategy with targeted integration tests.
- [x] Coverage Gate: coverage strategy remains >=80% for business-logic modules.
- [x] JSDoc Completeness: exported API/service contracts are documented as mandatory implementation criteria.
