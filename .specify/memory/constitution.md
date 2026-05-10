<!--
Sync Impact Report
- Version change: N/A (template) -> 1.0.0
- Modified principles:
	- [PRINCIPLE_1_NAME] -> I. Clean Code First
	- [PRINCIPLE_2_NAME] -> II. TypeScript Strict Mode Required
	- [PRINCIPLE_3_NAME] -> III. Testing Pyramid Enforcement
	- [PRINCIPLE_4_NAME] -> IV. Business Logic Coverage Gate
	- [PRINCIPLE_5_NAME] -> V. Documentation-Complete Code (JSDoc)
- Added sections:
	- Engineering Standards
	- Delivery Workflow & Quality Gates
- Removed sections:
	- None
- Templates requiring updates:
	- ✅ updated: .specify/templates/plan-template.md
	- ✅ updated: .specify/templates/spec-template.md
	- ✅ updated: .specify/templates/tasks-template.md
	- ✅ reviewed (not present): .specify/templates/commands/*.md
- Runtime guidance reviewed:
	- ✅ reviewed: .specify/extensions/git/README.md (no constitution reference update needed)
	- ✅ reviewed: .github/agents/speckit.constitution.agent.md (already aligned)
- Follow-up TODOs:
	- None
-->

# Speckit Lab Constitution

## Core Principles

### I. Clean Code First
All production code MUST prioritize clarity, small focused units, explicit naming, and single responsibility. Code MUST avoid duplication, hidden side effects, and unnecessary abstraction. Complex logic MUST include concise rationale comments only when intent is not obvious from code structure.
Rationale: maintainability and defect prevention are direct outcomes of readable, cohesive code.

### II. TypeScript Strict Mode Required
All TypeScript projects in this repository MUST compile with strict mode enabled (`"strict": true`) and MUST not bypass type safety with broad escape hatches (`any`, unchecked casts, blanket `@ts-ignore`) unless explicitly documented with a justified exception.
Rationale: strict typing catches boundary and integration defects before runtime.

### III. Testing Pyramid Enforcement
Test suites MUST follow the testing pyramid: many unit tests, fewer integration tests, and minimal end-to-end tests. New features MUST include tests at the appropriate pyramid layer for the risk profile and architectural boundary being changed.
Rationale: balanced coverage gives fast feedback while preserving system confidence.

### IV. Business Logic Coverage Gate
Business logic modules MUST maintain at least 80% line coverage measured by the project test tooling. A change that lowers business-logic coverage below 80% MUST not be merged unless an approved, time-boxed waiver is recorded in the feature artifacts.
Rationale: core behavior reliability is a release gate, not an aspirational metric.

### V. Documentation-Complete Code (JSDoc)
All code artifacts MUST be documented with JSDoc comments, including exported APIs, public classes, functions, methods, parameters, return values, thrown errors, and important domain invariants. Internal helpers MAY use concise JSDoc when behavior is self-evident but MUST still include purpose and contract.
Rationale: consistent API documentation reduces onboarding and misuse risk.

## Engineering Standards

- Language policy: TypeScript is the default language for application and service code unless an approved exception is documented in feature research artifacts.
- Linting and formatting: automated lint and format checks MUST run in CI and locally before merge.
- Static quality gates: CI MUST fail on TypeScript strict-mode violations, uncovered business-logic coverage (<80%), or missing required JSDoc on changed code.
- Deterministic requirements: specifications MUST describe behavior in testable, measurable terms with explicit assumptions.

## Delivery Workflow & Quality Gates

- Plan stage: every implementation plan MUST include a Constitution Check that verifies clean-code strategy, strict TypeScript compliance, testing-pyramid approach, business-logic coverage strategy, and JSDoc completion strategy.
- Spec stage: every feature spec MUST include measurable success criteria and assumptions; ambiguous requirements MUST be labeled for clarification.
- Task stage: tasks MUST include explicit work items for tests, coverage verification, and documentation completion.
- Review stage: pull requests MUST include evidence of strict-mode compilation, test results, coverage report for business logic, and JSDoc updates for changed surfaces.

## Governance

This constitution is the highest-priority engineering policy for this repository. All plans, specs, tasks, and implementation work MUST comply with it.

- Amendment process: amendments require a documented proposal, impact assessment on templates/workflows, and approval by project maintainers.
- Versioning policy:
	- MAJOR: incompatible principle removal or redefinition.
	- MINOR: new principle/section or materially expanded obligation.
	- PATCH: clarification or non-semantic editorial improvement.
- Compliance review: each feature must pass constitution checks at plan time and PR review time; unresolved violations block merge unless a documented waiver is approved.

**Version**: 1.0.0 | **Ratified**: 2026-05-11 | **Last Amended**: 2026-05-11
