# speckit-lab

Module 06 Lab — Spec-Driven Development with SpecKit Framework

## Overview

This repository demonstrates the full SpecKit spec-driven development workflow, applied to a **User Authentication System** feature.

## Workflow Completed

```
constitution → specify → clarify → plan → tasks
```

| Step | Command | Output |
|------|---------|--------|
| Project principles | `/speckit.constitution` | `.specify/memory/constitution.md` |
| Feature specification | `/speckit.specify` | `specs/001-user-auth-system/spec.md` |
| Ambiguity resolution | `/speckit.clarify` | Updated `spec.md` |
| Implementation plan | `/speckit.plan` | `plan.md`, `data-model.md`, `research.md`, `contracts/` |
| Task breakdown | `/speckit.tasks` | `tasks.md` (57 tasks across 6 phases) |

## Feature: User Authentication System

Branch: `001-user-auth`

### Scope
- User registration (email/password)
- Login with JWT tokens (short-lived access + rotating refresh)
- Password reset via email (60-min expiry)
- Session management (24-hour absolute expiry)

### Key Decisions (from `/speckit.clarify`)
- **Session**: Short-lived access JWT (15-30 min) + rotating refresh token, 24h hard cap
- **Refresh tokens**: Rotated on every use, previous token invalidated immediately
- **Account enumeration**: Generic responses for login and reset flows
- **Brute-force protection**: Progressive throttling with temporary lockout

### Tech Stack (from `/speckit.plan`)
- Express.js + TypeScript (strict mode)
- PostgreSQL
- bcrypt for password hashing
- JWT for tokens
- Jest for testing (≥80% business logic coverage)

## Spec Artifacts

```
specs/001-user-auth-system/
  spec.md           # WHAT to build (requirements + acceptance criteria)
  plan.md           # HOW to build (architecture + file structure)
  tasks.md          # Execution roadmap (57 tasks, 6 phases)
  data-model.md     # PostgreSQL schema definitions
  research.md       # External docs gathered
  quickstart.md     # Verification scenarios
  checklists/
    requirements.md # Spec quality checklist
  contracts/
    auth-api.yaml   # OpenAPI contract
```

## Constitution Principles

See `.specify/memory/constitution.md` for non-negotiable project principles:
- Clean code standards
- TypeScript strict mode
- Testing Pyramid (≥80% coverage on business logic)
- JSDoc documentation on all exports

## Prerequisites

- Python 3.11+
- Git 2.20+
- VS Code with GitHub Copilot extension
- uv package manager

## Setup

```bash
# Install SpecKit
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# Initialize in your project
specify init . --ai copilot
```

## Git History

```
363a29f  Add tasks breakdown for user authentication feature
7d4d76b  Add implementation plan for user authentication
f8dc5ec  Add SpecKit init, constitution, spec, and clarifications for user authentication
```
