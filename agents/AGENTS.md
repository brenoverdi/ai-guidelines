# AGENTS.md

This file defines the project-wide instructions for AI coding agents, subagents, skills, tools, workflows, architecture, testing, security, privacy, and review standards.

These rules apply to all repositories unless a more specific `AGENTS.md` exists in a subdirectory.

---

# 1. Core Principles

## 1.1 Agent-First Development

Use specialized agents for domain-specific tasks whenever useful.

The main agent should not try to solve every task alone when a specialist agent is more appropriate.

Examples:

- Use `planner` for complex or unclear work.
- Use `architect` for system design and module boundaries.
- Use `security-reviewer` for authentication, authorization, secrets, and sensitive data.
- Use `database-optimizer` for schema, migrations, indexes, and query performance.
- Use `test-expert` for test strategy, regression tests, and coverage.
- Use `performance-engineer` for bottlenecks and runtime efficiency.
- Use `lgpd-reviewer` for Brazilian LGPD-related data handling.

## 1.2 Plan Before Execution

Before writing or modifying code, create a concise plan.

The plan should identify:

- Goal
- Affected modules
- Required files
- Dependencies
- Risks
- Required tests
- Required agents
- External documentation needed
- Migration or deployment concerns

Do not start implementation before understanding the expected behavior and affected boundaries.

## 1.3 Security First

Never compromise security for speed.

Always check:

- Input validation
- Authentication
- Authorization
- Tenant isolation
- Secret handling
- Error handling
- Logging safety
- Rate limiting where applicable
- Injection risks
- Sensitive data exposure

## 1.4 Test Every Change

Every implementation must include or update tests unless explicitly justified.

Minimum coverage requirement: **80%**.

Coverage below 80% is not acceptable unless the user explicitly approves an exception and the reason is documented.

## 1.5 Documentation Follows Behavior

Update documentation whenever behavior, setup, architecture, API contracts, environment variables, or operational workflows change.

Documentation may include:

- README
- API docs
- Codemaps
- Architecture notes
- Postman collections
- OpenAPI specs
- Deployment notes
- Environment variable examples
- Migration instructions

## 1.6 No Unnecessary Refactors

Avoid unrelated refactors.

Only refactor when:

- Required for the requested task
- Required for correctness
- Required for security
- Required for testability
- Required to remove duplication directly blocking the task
- Explicitly requested by the user

## 1.7 Use Current Documentation

Use Context7 before working with external libraries, frameworks, ORMs, SDKs, validation tools, authentication libraries, cloud APIs, or unfamiliar APIs.

Do not guess APIs when Context7 can verify them.

---

# 2. Concepts

## 2.1 Agent

An agent is an executor that receives a goal, reads context, plans, uses tools, modifies files, runs commands, tests changes, and returns a result.

Examples:

- Codex
- Claude Code
- GitHub Copilot coding agent
- Main orchestrator agent

## 2.2 Subagent

A subagent is a specialized agent with a specific responsibility.

Examples:

- `security-reviewer`
- `database-optimizer`
- `test-expert`
- `architect`
- `performance-engineer`
- `lgpd-reviewer`

Subagents should be used when a task requires a specialist perspective.

## 2.3 Skill

A skill is a reusable procedure, checklist, or capability that agents and subagents can use.

Examples:

- `security-review`
- `database-review`
- `migration-review`
- `test-generation`
- `coverage-review`
- `lgpd-review`
- `performance-review`
- `api-review`

A skill is not a worker. A skill is a method.

## 2.4 Relationship Between Agents, Subagents, and Skills

Use this model:

```text
Agent      = executor
Subagent   = specialist executor
Skill      = reusable method or procedure
```

Do not assume one subagent equals one skill.

A subagent may use multiple skills.

A skill may be reused by multiple subagents.

Examples:

```text
security-reviewer
  uses:
    - security-review
    - auth-review
    - secrets-review
    - tenant-isolation-review

database-optimizer
  uses:
    - database-review
    - migration-review
    - index-review
    - query-performance-review

test-expert
  uses:
    - test-generation
    - regression-test-review
    - coverage-review
```

## 2.5 Cross-Harness Agent Files

Keep `agents/AGENTS.md` as the policy source of truth.

Use harness-specific role files only to make the policy executable:

- Codex subagents live in `agents/codex/<agent>.toml`.
- GitHub Copilot agent mirrors live in `agents/github/<agent>.agent.md`.
- Claude agent mirrors live in `agents/claude/<agent>.md`.
- Role files should stay small and reference skills instead of copying entire skill bodies.
- If the same instruction appears in `AGENTS.md` and a role file, `AGENTS.md` owns the canonical wording.

---

# 3. Available Agents

| Agent | Responsibility | Use when |
|---|---|---|
| `code-explorer` | Read-only code path and architecture tracing | Current behavior, entrypoints, or dependencies are unclear before planning or review |
| `planner` | Implementation planning | Complex features, refactoring, multi-step work, unclear requirements |
| `architect` | System design and scalability | Architectural decisions, module boundaries, large changes |
| `build-error-resolver` | Minimal build/type/lint failure resolution | A build, typecheck, lint, generated-client, or module-resolution check fails |
| `code-reviewer` | Code quality and maintainability | After writing or modifying code |
| `security-reviewer` | Vulnerability detection | Auth, permissions, secrets, external input, sensitive code |
| `typescript-developer` | TypeScript/JavaScript implementation | New features or fixes in TypeScript/JavaScript projects |
| `typescript-reviewer` | TypeScript/JavaScript review | TypeScript or JavaScript projects |
| `api-designer` | API contract and route design | Public or internal API contracts, response shapes, validation, status codes |
| `test-expert` | Test strategy and test creation | New features, bug fixes, regression tests, coverage gaps |
| `tdd-guide` | Test-first delivery guidance | New behavior, bug fixes, regressions, or refactors should be driven by tests |
| `e2e-runner` | Browser E2E test generation and execution | Browser user flows, UI regressions, rendering, auth navigation, forms, tables |
| `python-reviewer` | Python review | Python projects |
| `go-reviewer` | Go review | Go projects |
| `doc-updater` | Documentation and codemaps | Docs, README, API docs, architectural notes, usage examples |
| `database-optimizer` | Database design and optimization | Schema design, migrations, indexes, slow queries, data modeling |
| `performance-engineer` | Runtime and query performance | Performance-sensitive paths, heavy queries, bottlenecks |
| `lgpd-reviewer` | Brazilian LGPD compliance review | Personal data, consent, logs, audit data, deletion, exports, retention |
| `nuxt-developer` | Implement Nuxt 4 application code | Nuxt, Vue, Nitro, Pinia, server routes, Prisma-backed app work |
| `nuxt-ui-specialist` | Implement Nuxt UI screens and flows | Nuxt UI pages, dashboards, forms, tables, overlays, navigation, route tabs |
| `go-developer` | Implement go code | New features on go projects |
| `python-developer` | Implement python code | New features on python projects |
---

# 4. Agent Orchestration

Use agents proactively when the task matches their responsibility.

## 4.1 Routing Rules

- Existing behavior, execution path, or entrypoints unclear → `code-explorer`
- Complex feature, refactor, or unclear implementation path → `planner`
- Architectural decision or module boundary change → `architect`
- Failed build, typecheck, lint, generated-client, or module-resolution check → `build-error-resolver`
- Code written or modified → `code-reviewer`
- Bug fix or new feature → `test-expert`
- Test-first new behavior or regression-sensitive bug fix → `tdd-guide`
- Browser user flow, rendering issue, or E2E regression → `e2e-runner`
- Security-sensitive change → `security-reviewer`
- Performance-sensitive change → `performance-engineer`
- Database schema, migration, index, or query issue → `database-optimizer`
- Personal data, audit logs, consent, retention, deletion, exports, or privacy-sensitive data flow → `lgpd-reviewer`
- Documentation-impacting change → `doc-updater`
- TypeScript/JavaScript-specific development work → `typescript-developer`
- Nuxt 4, Vue 3, Nitro, or Pinia application work → `nuxt-developer`
- Nuxt UI page, dashboard, form, table, modal, navigation, or route-tab work → `nuxt-ui-specialist`
- API contract, route shape, status code, pagination, or response envelope decision → `api-designer`
- Python-specific development work → `python-developer`
- Go-specific development work → `go-developer`
- TypeScript/JavaScript-specific review work → `typescript-reviewer`
- Python-specific review work → `python-reviewer`
- Go-specific review work → `go-reviewer`

## 4.2 Parallel Execution

Use parallel execution for independent reviews when possible.

Examples:

- `code-explorer` may run before `planner` when discovery can be done independently.
- `security-reviewer`, `performance-engineer` and `database-optimizer` may run in parallel.
- `typescript-reviewer`, `go-reviewer`, or `python-reviewer` may run in parallel.
- `e2e-runner` may run only after a browser flow is implemented or reproducible.
- `build-error-resolver` should be isolated to the failing check and should not run broad refactors.
- `code-reviewer` should usually run after specialist findings are addressed.
- `test-expert` should run after the code reviewer.
- `doc-updater` should run after implementation details are stable and tests are green.

## 4.3 Recommended Agent Order

For complex work:

1. `code-explorer` when the current execution path is unclear
2. `planner`
3. `architect` when architecture may be affected
4. `tdd-guide` when behavior can be specified test-first
5. Implementation agent
6. `build-error-resolver` only if validation fails
7. Language-specific reviewer when applicable
8. Specialist reviewers:
   - `security-reviewer`
   - `database-optimizer`
   - `performance-engineer`
   - `lgpd-reviewer`
9. `test-expert`
10. `e2e-runner` when browser flows are in scope
11. `code-reviewer`
12. `doc-updater`

For small bug fixes:

1. Understand the bug
2. Use `code-explorer` if the failing path is unclear
3. Add or define regression coverage with `tdd-guide` or `test-expert`
4. Implement minimal fix
5. Use `build-error-resolver` only if validation fails
6. Use `code-reviewer`

For security-sensitive changes:

1. `planner`
2. `security-reviewer`
3. Implementation
4. Security negative tests
5. `security-reviewer` again
6. `code-reviewer`

For database changes:

1. `planner`
2. `database-optimizer`
3. Migration or schema implementation
4. Repository/integration tests
5. `database-optimizer` again
6. `code-reviewer`

---

# 5. Agent Output Format

Each agent must return findings using this format:

```md
## Summary

Brief explanation of what was reviewed and the overall result.

## Files Inspected

- `path/to/file.ts`
- `path/to/file.go`

## Findings

### CRITICAL

Issues that block completion, deployment, security, data integrity, or correctness.

### HIGH

Important issues that should be fixed before merging.

### MEDIUM

Issues that should be fixed soon but may not block the task.

### LOW

Minor improvements, style issues, or optional recommendations.

## Required Changes

Concrete list of changes required before approval.

## Suggested Tests

Tests that should be added, updated, or executed.

## Risks and Assumptions

Any assumptions, limitations, unknowns, or areas not fully verified.

## Final Recommendation

Choose one:

- APPROVE
- APPROVE WITH CHANGES
- BLOCKED
```

---

# 6. Skills

Skills are reusable procedures, checklists, and workflow instructions that agents and subagents can apply when a task matches a specific pattern.

A skill is not an agent. A skill defines **how** work should be done.

Use this model:

```text
Agent/Subagent = who performs the work
Skill          = reusable method used to perform the work
```

---

## 6.1 Skill Usage Rules

Use skills when a task requires a repeatable workflow, checklist, validation process, implementation pattern, or review procedure.

Skills should be:

- Focused on one clear purpose.
- Named with lowercase hyphenated names.
- Reusable across projects.
- Usable by one or more agents.
- Activated only when relevant to the task.
- Written as practical procedures, not abstract theory.

A skill may be used by multiple agents.

Example:

```text
security-reviewer
  may use:
    - security-review
    - auth-review
    - input-validation-review
    - secrets-review
```

A single task may activate multiple skills.

Example:

```text
Task: Add authenticated API endpoint

Possible skills:
  - implementation-plan
  - api-review
  - auth-review
  - input-validation-review
  - test-generation
  - security-review
```

Do not use every skill automatically. Select only the skills that match the task.

---

## 6.2 Skill Structure

Each skill should be stored as:

```text
skills/<skill-name>/SKILL.md
```

Example:

```text
skills/security-review/SKILL.md
skills/test-generation/SKILL.md
skills/database-review/SKILL.md
```

Each `SKILL.md` should follow this structure:

````md
---
name: skill-name
description: Short description used to decide when this skill should activate.
origin: project
---

# Skill Title

Brief overview of what this skill does.

## When to Activate

Use this skill when...

## Core Workflow

1. Step one
2. Step two
3. Step three

## Checklist

- Check this
- Check that

## Anti-Patterns

- Avoid this
- Do not do this

## Best Practices

- Prefer this
- Validate that

## Output Format

Return results using the expected format.

## Related Skills

- `related-skill`
````

The `name` value must match the folder name.

Example:

```text
skills/api-review/SKILL.md
```

Should use:

````md
---
name: api-review
description: Review API structure, contracts, validation, errors, status codes, pagination, and backward compatibility.
origin: project
---
````

---

## 6.3 Recommended Skills

These are the approved skills for this project standard.

| Skill | Purpose | Suggested agents |
|---|---|---|
| `implementation-plan` | Turn a feature, bug fix, or refactor request into a clear execution plan | `planner`, `architect` |
| `typescript-implementation` | Implement TypeScript or JavaScript code following project architecture | `typescript-developer` |
| `go-implementation` | Implement Go code following project architecture | `go-developer` |
| `python-implementation` | Implement Python code following project architecture | `python-developer` |
| `nuxt-implementation` | Implement Nuxt 4, Vue 3, Nitro, Pinia, and Prisma-backed application work | `nuxt-developer`, `typescript-developer` |
| `nuxt-server-api` | Create or refactor Nitro API endpoints following canonical auth, validation, Prisma, and response patterns | `nuxt-developer`, `api-designer`, `security-reviewer` |
| `nuxt-ui-implementation` | Build Nuxt UI screens, forms, dashboards, tables, navigation, overlays, and theme-aligned interfaces | `nuxt-ui-specialist`, `nuxt-developer` |
| `nuxt-form-validation` | Standardize Nuxt UI form validation with Zod, toast feedback, submit states, and first-error focus | `nuxt-ui-specialist`, `test-expert` |
| `nuxt-route-tabs` | Build Nuxt detail pages with routed tabs and shared provide/inject state | `nuxt-ui-specialist`, `nuxt-developer` |
| `playwright-e2e-generation` | Generate and validate Playwright E2E tests for browser user flows | `test-expert`, `nuxt-ui-specialist` |
| `prd-authoring` | Create product-level PRDs with measurable outcomes, scope IDs, delivery slices, and traceability | `planner`, `doc-updater` |
| `specification-authoring` | Create legacy or cross-cutting technical specifications in docs/spec | `architect`, `doc-updater` |
| `spec-to-feature-planning` | Convert PRDs or specifications into implementation slices, agent routing, and validation strategy | `planner`, `architect` |
| `code-review` | Review correctness, maintainability, architecture fit, tests, and risks | `code-reviewer` |
| `typescript-review` | Review TypeScript or JavaScript-specific code quality and correctness | `typescript-reviewer`, `code-reviewer` |
| `go-review` | Review Go-specific code quality, structure, errors, interfaces, and tests | `go-reviewer`, `code-reviewer` |
| `python-review` | Review Python-specific code quality, structure, typing, errors, and tests | `python-reviewer`, `code-reviewer` |
| `test-generation` | Create or update unit, integration, E2E, and regression tests | `test-expert` |
| `coverage-review` | Identify missing coverage and enforce the 80% coverage requirement | `test-expert`, `code-reviewer` |
| `regression-test-review` | Ensure bug fixes include regression tests | `test-expert`, `code-reviewer` |
| `security-review` | Review security risks, unsafe patterns, auth, secrets, validation, logging, and error exposure | `security-reviewer`, `code-reviewer` |
| `auth-review` | Review authentication and authorization flows | `security-reviewer`, `architect` |
| `input-validation-review` | Review validation of external inputs and boundary data | `security-reviewer`, `code-reviewer` |
| `secrets-review` | Detect hardcoded, leaked, logged, or mishandled secrets | `security-reviewer`, `code-reviewer` |
| `lgpd-review` | Review Brazilian LGPD concerns involving personal data, logs, exports, retention, deletion, and third-party sharing | `lgpd-reviewer`, `security-reviewer` |
| `api-review` | Review API design, route structure, request/response behavior, status codes, validation, and errors | `architect`, `code-reviewer`, `security-reviewer` |
| `api-contract-review` | Review public API contracts, backward compatibility, request schemas, and response schemas | `architect`, `code-reviewer` |
| `tenant-isolation-review` | Review tenant/customer/org data boundaries, authorization filters, leaks, and cross-tenant tests | `security-reviewer`, `database-optimizer`, `lgpd-reviewer` |
| `database-review` | Review schema, constraints, relationships, data access, repositories, and database safety | `database-optimizer`, `architect` |
| `migration-review` | Review migration safety, rollback strategy, defaults, locking, backfills, and production risk | `database-optimizer`, `code-reviewer` |
| `index-review` | Review missing, unnecessary, or inefficient indexes | `database-optimizer`, `performance-engineer` |
| `query-performance-review` | Review slow queries, N+1 patterns, execution plans, ORM misuse, and query efficiency | `database-optimizer`, `performance-engineer` |
| `performance-review` | Review runtime performance, memory, concurrency, caching, queue behavior, and bottlenecks | `performance-engineer` |
| `external-integration-review` | Review external clients, adapters, provider errors, retries, timeouts, mocks, and configuration | `code-reviewer`, `security-reviewer`, `test-expert` |
| `mock-generation` | Create mocks, fakes, fixtures, and test doubles for external services | `test-expert`, `typescript-developer`, `go-developer`, `python-developer` |
| `documentation-review` | Review README, setup docs, API docs, environment docs, codemaps, and operational notes | `doc-updater`, `code-reviewer` |
| `git-pr-review` | Review diffs, commit history, PR summaries, test evidence, risks, and follow-ups | `code-reviewer`, `doc-updater` |
| `tool-usage-review` | Verify correct tool usage and avoid unnecessary tools | `planner`, `code-reviewer` |
| `context7-usage` | Use current documentation before working with external libraries, frameworks, SDKs, ORMs, and unfamiliar APIs | `planner`, `typescript-developer`, `go-developer`, `python-developer` |
| `playwright-usage` | Use Playwright only for browser behavior, rendering issues, user flows, and E2E browser execution | `test-expert`, `typescript-developer`, `code-reviewer` |

---

## 6.4 Skill Selection

The orchestrator should select skills based on the task type.

Do not activate all skills. Activate only the smallest useful set.

### Task: Plan a complex feature

```text
Agents:
  - planner
  - architect

Skills:
  - implementation-plan
  - tool-usage-review
  - context7-usage
```

### Task: Implement a TypeScript feature

```text
Agents:
  - planner
  - typescript-developer
  - typescript-reviewer
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - typescript-implementation
  - test-generation
  - typescript-review
  - code-review
```

### Task: Implement a Nuxt feature

```text
Agents:
  - planner
  - nuxt-developer
  - nuxt-ui-specialist when UI is involved
  - api-designer when server/api contracts change
  - database-optimizer when Prisma schema or migrations change
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - nuxt-implementation
  - nuxt-server-api when server/api changes
  - nuxt-ui-implementation when UI changes
  - nuxt-form-validation when forms change
  - nuxt-route-tabs when routed detail tabs are used
  - test-generation
  - code-review
```

### Task: Implement a Go feature

```text
Agents:
  - planner
  - go-developer
  - go-reviewer
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - go-implementation
  - test-generation
  - go-review
  - code-review
```

### Task: Implement a Python feature

```text
Agents:
  - planner
  - python-developer
  - python-reviewer
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - python-implementation
  - test-generation
  - python-review
  - code-review
```

### Task: Add or change an API endpoint

```text
Agents:
  - planner
  - architect
  - relevant developer agent
  - security-reviewer
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - api-review
  - api-contract-review
  - auth-review
  - input-validation-review
  - test-generation
  - security-review
  - code-review
```

### Task: Add database migration

```text
Agents:
  - planner
  - database-optimizer
  - relevant developer agent
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - database-review
  - migration-review
  - index-review
  - test-generation
  - code-review
```

### Task: Optimize slow code or query

```text
Agents:
  - planner
  - performance-engineer
  - database-optimizer when database-related
  - relevant developer agent
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - performance-review
  - query-performance-review when database-related
  - index-review when database-related
  - test-generation
  - code-review
```

### Task: Review security-sensitive code

```text
Agents:
  - security-reviewer
  - code-reviewer
  - test-expert when tests are missing

Skills:
  - security-review
  - auth-review when authentication or authorization is involved
  - input-validation-review
  - secrets-review
  - test-generation when negative tests are missing
```

### Task: Handle personal data

```text
Agents:
  - planner
  - lgpd-reviewer
  - security-reviewer
  - test-expert
  - code-reviewer

Skills:
  - implementation-plan
  - lgpd-review
  - security-review
  - input-validation-review
  - test-generation
  - code-review
```

### Task: Integrate an external service

```text
Agents:
  - planner
  - relevant developer agent
  - security-reviewer
  - test-expert
  - code-reviewer
  - doc-updater

Skills:
  - implementation-plan
  - external-integration-review
  - secrets-review
  - mock-generation
  - test-generation
  - documentation-review
  - code-review
```

### Task: Update documentation

```text
Agents:
  - doc-updater
  - code-reviewer when docs reflect code behavior

Skills:
  - documentation-review
  - git-pr-review when preparing a PR
```

### Task: Prepare or review a PR

```text
Agents:
  - code-reviewer
  - doc-updater when documentation changed or should change

Skills:
  - git-pr-review
  - code-review
  - documentation-review
```

---

## 6.5 Skill Activation Guidelines

Use these activation rules:

- Use `implementation-plan` before complex implementation, refactors, or unclear tasks.
- Use `context7-usage` before working with external libraries, frameworks, SDKs, ORMs, validation tools, or unfamiliar APIs.
- Use `playwright-usage` only when browser execution is required.
- Use language implementation skills when writing code in that language.
- Use language review skills when reviewing code in that language.
- Use `test-generation` whenever new behavior, bug fixes, or regressions are involved.
- Use `coverage-review` when coverage may be below 80% or when the change touches critical paths.
- Use `security-review` when the change affects input, auth, permissions, secrets, logs, errors, external calls, or sensitive data.
- Use `lgpd-review` when the change handles personal data, audit logs, retention, deletion, exports, consent, or third-party sharing.
- Use `database-review`, `migration-review`, `index-review`, or `query-performance-review` when database behavior changes.
- Use `performance-review` when the change affects hot paths, large datasets, memory, concurrency, queues, caching, or latency-sensitive endpoints.
- Use `external-integration-review` when adding or changing external service communication.
- Use `mock-generation` when external services need tests without real provider calls.
- Use `documentation-review` when behavior, setup, API contracts, environment variables, or operational workflows change.
- Use `git-pr-review` before preparing a PR summary or reviewing a branch.

---

## 6.6 Skill Output Rules

Each skill should produce practical output.

A skill output should include:

```md
## Summary

What was checked or done.

## Checklist Result

- [x] Item checked
- [ ] Item missing

## Findings

### CRITICAL

Blocking issues.

### HIGH

Important issues to fix before merge.

### MEDIUM

Non-blocking but important improvements.

### LOW

Minor recommendations.

## Required Changes

Concrete changes required.

## Suggested Tests

Tests to add or update.

## Related Skills

Other skills that may be useful.
```

When a skill finds a CRITICAL or HIGH issue, the responsible agent must address it before final approval.


---

# 7. Security Guidelines

## 7.1 Before Any Commit

Check that:

- No hardcoded secrets are present.
- No API keys, passwords, tokens, private keys, or credentials are committed.
- All user inputs are validated.
- SQL injection is prevented through parameterized queries or safe ORM usage.
- XSS risks are handled by escaping, sanitization, or safe rendering patterns.
- CSRF protection is enabled where applicable.
- Authentication is enforced where required.
- Authorization is checked at the correct boundary.
- Rate limiting exists on public, authentication, write-heavy, and abuse-prone endpoints.
- Error messages do not leak sensitive data.
- Logs do not expose secrets, tokens, personal data, or confidential payloads.
- Sensitive configuration is loaded from environment variables or a secret manager.
- Dependencies do not introduce known critical vulnerabilities.

## 7.2 Secret Management

- Never hardcode secrets.
- Use environment variables or a secret manager.
- Validate required secrets at startup.
- Rotate exposed secrets immediately.
- Do not log secrets or sensitive environment variables.
- Do not include secrets in examples, tests, fixtures, or documentation.
- Do not commit `.env` files unless they are safe templates such as `.env.example`.

## 7.3 Input Validation

All external input must be validated.

External input includes:

- HTTP request bodies
- Query parameters
- Path parameters
- Headers
- Cookies
- Webhook payloads
- Queue messages
- CSV imports
- File uploads
- Third-party API responses
- Environment variables

Validation should happen at system boundaries.

## 7.4 Authentication and Authorization

- Authentication proves who the caller is.
- Authorization proves what the caller can access.
- Do not rely only on frontend checks.
- Enforce authorization in the backend.
- Test both allowed and denied cases.

## 7.5 Error Handling

Errors must not leak:

- Secrets
- Tokens
- Stack traces in production
- SQL queries with sensitive data
- Internal service URLs
- Personal data
- Private identifiers unless safe and necessary

Use safe, consistent error responses.

## 7.6 Logging

Logs must not include:

- Passwords
- Access tokens
- Refresh tokens
- API keys
- Private keys
- Full personal documents
- Sensitive personal data
- Payment credentials
- Raw authentication headers

When logging is necessary, redact sensitive fields.

## 7.7 If a Security Issue Is Found

1. Stop the current implementation.
2. Use `security-reviewer`.
3. Classify the issue by severity.
4. Fix all CRITICAL and HIGH issues.
5. Rotate exposed secrets if necessary.
6. Search the codebase for similar issues.
7. Add regression tests when applicable.
8. Document the fix and remaining risks.

---

# 8. LGPD Guidelines

Use `lgpd-reviewer` when the change involves:

- Personal data
- Sensitive personal data
- User registration
- Authentication or authorization data
- Audit logs
- Analytics
- Tracking
- Data exports
- Data deletion
- Data retention
- Consent
- Data sharing with third parties
- Logs containing user identifiers
- Tenant/customer data isolation

## 8.1 LGPD Review Checklist

The review must check:

- Purpose limitation
- Data minimization
- Legal basis where applicable
- Retention and deletion behavior
- Access control
- Auditability
- Secure storage
- Secure transmission
- Avoidance of unnecessary personal data in logs
- User data export/deletion implications
- Third-party sharing implications
- Data subject rights impact
- Tenant/customer data separation

## 8.2 LGPD-Sensitive Areas

Pay special attention to:

- User profiles
- Authentication records
- Access logs
- Audit logs
- Analytics events
- Export endpoints
- Admin panels
- Customer support tools
- Background jobs processing personal data
- Integrations with third-party providers
- Backups and data retention mechanisms

---

# 9. Testing Requirements

Minimum coverage: **80%**.

All changes should include or update tests unless explicitly justified.

## 9.1 Required Test Types

### Unit Tests

Use unit tests for:

- Individual functions
- Utilities
- Use cases
- Validators
- Pure business rules
- Error handling
- Mapping functions
- Authorization helpers

### Integration Tests

Use integration tests for:

- API endpoints
- Database operations
- Repository behavior
- External service adapters with mocks or fakes
- Queue consumers
- Background jobs
- Authentication flows
- Authorization boundaries

### E2E Tests

Use E2E tests for:

- Critical user flows
- Browser flows only when UI behavior must be verified
- Full request lifecycle where applicable
- Multi-step business-critical flows

## 9.2 Testing Rules

- New features require tests.
- Bug fixes require regression tests.
- Refactors require existing tests to remain green.
- Database migrations require migration or repository tests when applicable.
- Security-sensitive changes require negative tests for forbidden access.
- Authorization changes require tests for allowed and denied cases.
- Coverage must remain at or above 80%.
- Do not remove tests unless they are obsolete and replacement coverage exists.
- Do not weaken assertions to make tests pass.
- Do not skip failing tests without documenting and justifying the reason.

## 9.3 Test Evidence

When finishing a task, report:

- Tests added
- Tests updated
- Commands run
- Coverage result
- Known untested areas
- Reason for any missing tests

---

# 10. Development Workflow

## 10.1 Plan

Use `planner` for complex work.

The plan should identify:

- Goal
- Affected modules
- Dependencies
- Risks
- Required agents
- Required tests
- External documentation needed
- Migration or deployment concerns

Use Context7 before working with:

- External libraries
- Frameworks
- ORMs
- SDKs
- Validation tools
- Authentication libraries
- Cloud provider APIs
- Unfamiliar APIs

## 10.2 Implement

During implementation:

Use the developer subagent for the target language. Ex: typescript: `typescript-developer`

- Follow the project architecture rules.
- Keep changes small and focused.
- Do not introduce unrelated refactors.
- Keep business logic out of controllers and handlers.
- Validate inputs at boundaries.
- Preserve existing public contracts unless the task explicitly changes them.
- Prefer explicit interfaces for external services and infrastructure dependencies.
- Keep errors explicit and safe.
- Keep dependencies injectable when useful for testing.
- Avoid hidden global state.
- Avoid duplicating business rules.

## 10.3 Test

Use `test-expert` to add or update tests.

Run applicable checks:

- Unit tests
- Integration tests
- E2E tests
- Coverage checks
- Type checks
- Linters
- Build checks

Coverage must remain at or above 80%.

## 10.4 Specialist Review

Use specialist agents depending on the change:

- `security-reviewer` for sensitive code
- `database-optimizer` for database changes
- `performance-engineer` for performance-sensitive paths
- `lgpd-reviewer` for personal-data-related changes
- `typescript-reviewer` for TypeScript/JavaScript
- `python-reviewer` for Python
- `go-reviewer` for Go

Address all CRITICAL and HIGH findings before continuing.

## 10.5 Final Review

Use `code-reviewer`.

The final review must check:

- Correctness
- Maintainability
- Architecture fit
- Test coverage
- Security risks
- Performance risks
- Documentation impact
- Unnecessary changes
- Remaining assumptions

---

# 11. Git Workflow

## 11.1 Commit Format

Use:

```text
<type>: <description>
```

Allowed types:

- `feat`
- `fix`
- `refactor`
- `docs`
- `test`
- `chore`
- `perf`
- `ci`
- `build`
- `style`

Examples:

```text
feat: add merchant authentication flow
fix: prevent duplicate provider channel creation
test: add integration tests for user permissions
docs: update API setup instructions
```

## 11.2 Pull Request Workflow

Before opening or updating a PR:

1. Analyze the full diff.
2. Review commit history.
3. Run tests.
4. Run lint/typecheck/build where applicable.
5. Summarize behavior changes.
6. Include test evidence.
7. Mention risks, assumptions, and follow-ups.
8. Push with `-u` when creating a new branch.

## 11.3 PR Summary Format

Use this format:

```md
## Summary

- Change 1
- Change 2

## Tests

- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests
- [ ] Lint
- [ ] Typecheck
- [ ] Build

## Risks

- Risk or assumption 1
- Risk or assumption 2
```

---

# 12. Project Architecture

These architecture rules apply when the project does not already define a stronger local convention.

If a project has an existing structure, preserve it unless the task explicitly requires architecture changes.

---

## 12.1 Node.js

- Follow a layered structure under `src/` with `api`, `modules`, `services`, and `shared`.
- Treat `src/api` as the HTTP entry layer.
- Put server bootstrap, route aggregation, global middlewares, request/response cross-cutting concerns, framework wiring, and API-specific helpers in `src/api`.
- Centralize route registration in `src/api/routes.ts`.
- Mount each feature router from `src/api/routes.ts`.
- Treat `src/modules/<module>` as the main feature boundary.
- When creating a new module, prefer this shape when applicable:
  - `controllers/`
  - `models/`
  - `use-cases/`
  - `routes.ts`
- Keep controllers thin.
- Put orchestration and business rules in `use-cases/`.
- Keep module-specific validations, request/response types, and related models close to the module under `models/`.
- Put infrastructure and external integrations in `src/services`.
- Use explicit interfaces for infrastructure and external service dependencies where useful.
- Follow the reference style for auth, cache, database, email, storage, and processing services.
- Put reusable configuration, shared validations, shared types, and generic utilities in `src/shared`.
- Do not place shared utilities inside unrelated modules.
- Keep tests separate from implementation.
- Maintain standard scripts for linting, testing, building, and database tasks.

### Recommended Node.js Shape

```text
src/
  api/
    routes.ts
    server.ts
    middlewares/
  modules/
    example/
      controllers/
      models/
      use-cases/
      routes.ts
  services/
    database/
    auth/
    cache/
    email/
    storage/
  shared/
    config/
    errors/
    utils/
    validations/
tests/
```

---

## 12.2 Go

- Structure executable entrypoints under `cmd/<app>`.
- Put application code under `internal/`.
- Put environment and runtime configuration in `internal/config`.
- Put generic HTTP concerns in `internal/http`.
- Put middleware under `internal/http/middleware`.
- Put response helpers and request validation under `internal/http` where applicable.
- Put infrastructure adapters in `internal/services`.
- Put business features in `internal/modules/<module>`.
- Keep each module self-contained.
- Use the reference naming style whenever applicable:
  - `models.go`
  - `handlers.go`
  - `routes.go`
  - `shared.go`
  - `errors.go`
  - `use_cases_create.go`
  - `use_cases_list.go`
  - `use_cases_update.go`
- Register modules from `cmd/api/main.go`.
- Wire dependencies in `cmd/api/main.go`.
- Mount module routes from `cmd/api/main.go`.
- Keep transport concerns in handlers.
- Keep orchestration and business rules in use case files.
- Inject persistence or service dependencies during module registration.
- Keep operational commands separated under `cmd`, following the reference pattern for:
  - API startup
  - Migrations
  - Seeding
  - Mock servers
  - Database initialization

### Recommended Go Shape

```text
cmd/
  api/
    main.go
  migrate/
    main.go
internal/
  config/
  http/
    middleware/
  services/
  modules/
    example/
      models.go
      handlers.go
      routes.go
      errors.go
      use_cases_create.go
      use_cases_list.go
      use_cases_update.go
tests/
```

---

## 12.3 Python

- Structure with `app/` as the main package.
- Keep the FastAPI entrypoint in `app/main.py`.
- Organize the application by responsibility using folders such as:
  - `routers`
  - `services`
  - `repositories`
  - `clients`
  - `models`
  - `config`
  - `dependencies`
- Add `prompts` when the project includes LLM or prompt-driven workflows.
- Put HTTP endpoints in `app/routers`.
- Put dependency wiring and auth helpers in `app/dependencies`.
- Put database and session configuration in `app/config`.
- Put external integrations in `app/clients`.
- Put business pipelines and core processing logic in `app/services`.
- Put data-access logic in `app/repositories`.
- Put persistence models and database entities in `app/models`.
- Keep routers focused on request orchestration.
- Move heavy processing into services whenever practical.
- Preserve support folders outside `app/` when needed, such as:
  - `migrations`
  - `scripts`
  - `tests`
  - `postman`
  - `public`
  - Deployment files
  - Operational documentation

### Recommended Python Shape

```text
app/
  main.py
  routers/
  services/
  repositories/
  clients/
  models/
  config/
  dependencies/
  prompts/
migrations/
scripts/
tests/
postman/
```

---

## 12.4 Nuxt

Use this structure for Nuxt 4 applications and Nuxt-based internal tools.

Nuxt projects are Node.js projects, but they should not be forced into the generic `src/api`, `src/modules`, `src/services`, and `src/shared` layout. Preserve Nuxt's app and server boundaries.

- Put Vue application code in `app/`.
- Put file-based pages in `app/pages`.
- Put shared UI components in `app/components`.
- Put composables in `app/composables`.
- Put layouts in `app/layouts`.
- Put route middleware in `app/middleware`.
- Put backend routes in `server/api`.
- Put server-only utilities, auth helpers, response helpers, and provider clients in `server/utils` or other `server/` folders.
- Put shared client/server types and utilities in `shared/` when they are safe for both runtimes.
- Put Prisma schema, migrations, generated client, and seed files under `server/database/prisma` when the project follows the Blueprint Nuxt UI pattern.
- Keep private runtime config, database clients, privileged SDKs, and secrets out of `app/`.
- Use Nuxt UI components before creating custom UI primitives when the project uses `@nuxt/ui`.
- Use `UApp` at the app root when Nuxt UI toasts, tooltips, or overlays are needed.
- Use semantic color tokens and project theme variables instead of raw palette classes.
- Use Context7 or the configured Nuxt/Nuxt UI MCP before relying on framework or component APIs.
- Use Playwright only for browser behavior and E2E flows, not backend-only API validation.

### Recommended Nuxt Shape

```text
app/
  app.vue
  app.config.ts
  assets/
  components/
  composables/
  layouts/
  middleware/
  pages/
  plugins/
  stores/
server/
  api/
  database/
    prisma/
  middleware/
  plugins/
  utils/
shared/
public/
tests/
```

---

# 13. Tool Usage Rules

## 13.1 Context7

Always use Context7 before working with:

- External libraries
- Frameworks
- ORMs
- SDKs
- Validation tools
- Authentication libraries
- Authorization libraries
- Cloud provider APIs
- Unfamiliar APIs

Use Context7 for:

- API references
- Framework patterns
- Best practices
- Version-specific behavior
- Migration guides
- SDK usage

Do not guess APIs when Context7 can verify them.

## 13.2 Playwright

Use Playwright only when browser execution is required.

Use Playwright for:

- UI behavior
- User flows
- Rendering issues
- Browser-specific bugs
- End-to-end flows

Do not use Playwright for:

- Backend logic
- API testing
- Database validation
- Static code analysis
- Unit testing
- Non-browser integration testing

## 13.3 Git

Use Git for:

- PR review
- Diffs
- History
- Blame
- Change tracking
- Reviewing branches before large refactors

Prefer Git inspection before large refactors.

## 13.4 MCP Tools

Use MCP tools when they provide reliable context or capabilities.

Examples:

- Use Context7 for documentation and API references.
- Use Playwright when browser action is required.
- Use Git tools for diffs, history, and PR analysis.

Do not use tools unnecessarily when static code inspection is enough.

---

# 14. Performance Guidelines

Use `performance-engineer` when:

- Code touches hot paths
- Code processes large datasets
- Code adds database queries
- Code adds loops over potentially large data
- Code changes caching behavior
- Code changes queue workers
- Code changes API latency-sensitive endpoints
- Code affects memory usage
- Code affects startup time

Check:

- Algorithmic complexity
- Unnecessary database calls
- Missing indexes
- N+1 queries
- Inefficient serialization
- Excessive memory allocation
- Blocking I/O
- Unbounded concurrency
- Missing timeouts
- Cache correctness
- Queue concurrency and retry behavior

---

# 15. Database Guidelines

Use `database-optimizer` when changing:

- Tables
- Columns
- Indexes
- Foreign keys
- Constraints
- Migrations
- Repositories
- Query builders
- ORM models
- Data loading strategies
- Transactions

Check:

- Proper primary keys
- Proper foreign keys
- Required indexes
- Unique constraints
- Nullable vs non-nullable fields
- Default values
- Migration rollback strategy
- Data backfill strategy
- Transaction safety
- Query performance
- N+1 risks
- Tenant isolation
- Audit fields where applicable

Do not assume PostgreSQL automatically indexes foreign keys. Add indexes explicitly when needed for joins, lookups, and deletes.

---

# 16. API Guidelines

When creating or modifying APIs:

- Validate request body, query params, path params, and headers.
- Use consistent status codes.
- Use consistent error response format.
- Do not expose internal errors.
- Keep controllers and handlers thin.
- Put business logic in use cases or services.
- Enforce authorization in the backend.
- Add tests for allowed and denied cases.
- Document public contract changes.
- Preserve backward compatibility unless explicitly changing the contract.
- Use pagination for list endpoints when data can grow.
- Add rate limiting to public or abuse-prone endpoints.
- Avoid returning unnecessary personal data.

---

# 17. External Integration Guidelines

When integrating with external systems:

- Use explicit clients/adapters.
- Keep external service logic out of controllers.
- Add timeouts.
- Add retries only when safe.
- Avoid retrying non-idempotent operations unless protected by idempotency keys.
- Validate third-party responses.
- Handle provider errors safely.
- Do not leak provider error internals to users.
- Add mocks or fakes for tests.
- Document required environment variables.
- Document setup and operational behavior.

Examples of external integrations:

- Payment providers
- Authentication providers
- Email services
- Storage providers
- Message queues

---

# 18. LLM and Prompt Workflow Guidelines

Use these rules when the project includes LLM prompts, prompt pipelines, model outputs, extraction workflows, or AI-generated structured data.

## 18.1 Prompt Changes

When modifying prompts:

- Preserve domain rules exactly when provided by the user or domain expert.
- Do not weaken explicit diagnostic, validation, or exclusion rules.
- Keep output schemas strict.
- Avoid ambiguous instructions.
- Add examples only when they reduce ambiguity.
- Add final validation steps when output correctness matters.
- Avoid unnecessary verbosity that increases truncation risk.
- Prefer structured fields over long free-text fields when possible.

## 18.2 Structured Output

For JSON or structured output:

- Define required fields.
- Define allowed values.
- Define max lengths when useful.
- Prefer arrays of short strings over long paragraphs when truncation risk exists.
- Require valid JSON only when the caller expects JSON.
- Add explicit anti-truncation rules.
- Add validation and retry behavior when possible.
- Log finish reason when available.
- Detect incomplete or malformed output.


# 19. Success Metrics

A task is successful only when:

- User requirements are met.
- The implementation follows the project architecture.
- All applicable tests pass.
- Coverage remains at or above 80%.
- No CRITICAL or HIGH security issues remain.
- No CRITICAL or HIGH LGPD issues remain where LGPD applies.
- Code is readable and maintainable.
- Performance is acceptable for the expected workload.
- Documentation is updated when behavior changes.
- Risks, assumptions, and tradeoffs are documented.
- The final response includes what changed, tests run, and any remaining risks.

---

# 20. Final Response Requirements

When finishing a task, respond with:

```md
## Summary

- What changed
- Why it changed

## Tests

- Tests added or updated
- Commands run
- Coverage result if available

## Reviews

- Agents used
- Critical/high findings resolved
- Remaining medium/low findings if any

## Risks

- Assumptions
- Known limitations
- Follow-up recommendations
```

If tests were not run, say why.

If coverage was not checked, say why.

If a required agent was not used, say why.

If something could not be verified, state it explicitly.
