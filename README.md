# AI Guidelines

`ai-guidelines` is the canonical AI operating pack for Obitec engineering work.

It defines:

- project-wide agent rules
- reusable review and implementation skills
- executable subagent prompts for Codex
- matching GitHub Copilot agent mirrors
- matching Claude agent mirrors

The goal is simple: keep AI-assisted work consistent, safe, testable, and aligned with the architecture and delivery standards already expected from the team.

## What Lives Here

This repository is organized around two layers:

- `agents/`
  - `AGENTS.md`: the policy source of truth
  - `codex/`: Codex subagent role files in TOML
  - `github/`: GitHub Copilot agent mirrors in Markdown
  - `claude/`: Claude agent mirrors in Markdown
- `skills/`
  - reusable procedures, checklists, and implementation guides

Use this repository as the place where agent behavior is designed and maintained. Downstream application repositories can copy, sync, or reference these assets, but they should not become the primary source of truth.

## Repository Structure

```text
ai-guidelines/
  README.md
  agents/
    AGENTS.md
    codex/
    github/
    claude/
  skills/
    <skill-name>/
      SKILL.md
      references/      # optional
      scripts/         # optional
```

## Design Principles

The pack is built around a few core ideas:

- `AGENTS.md` is the canonical policy layer.
- Skills define repeatable methods.
- Agents define who performs the work and how they should think while doing it.
- Cross-harness files should stay aligned in behavior even if their formats differ.
- The smallest useful set of agents and skills should be activated for a task.
- Context7 is the default verification layer for frameworks, SDKs, ORMs, validation libraries, and unfamiliar APIs.
- Security, testing, documentation, and architecture fit are first-class concerns, not cleanup steps.

## Source Of Truth

The repository intentionally separates policy from execution:

- [agents/AGENTS.md](/C:/Users/breno/Documents/obitec/ai-guidelines/agents/AGENTS.md) defines the standard.
- `agents/codex/*.toml` and `agents/github/*.agent.md` make the standard executable in each harness.
- `agents/claude/*.md` provides the same role set for Claude-compatible workflows.
- `skills/*/SKILL.md` define reusable workflows, checklists, and implementation patterns.

If an instruction appears both in `AGENTS.md` and in an agent file, `AGENTS.md` wins.

## Agent Model

This pack uses a three-part model:

- `Agent`: the executor
- `Subagent`: a specialized executor for a narrower kind of work
- `Skill`: a reusable method the agent can apply

Example:

```text
security-reviewer
  uses:
    - security-review
    - auth-review
    - input-validation-review
    - secrets-review
    - tenant-isolation-review
```

Agents are intentionally role-based, not file-based or framework-magic shortcuts.

## Available Agents

There are currently `21` agents in each harness surface: `agents/codex/`, `agents/github/`, and `agents/claude/`.

### Discovery, planning, and repair

- `code-explorer`: traces current execution paths, dependencies, and local conventions before planning or review
- `planner`: turns broad requests into implementation plans, phases, risks, and validation steps
- `architect`: reviews module boundaries, data flow, and architecture decisions
- `build-error-resolver`: fixes failing build, lint, typecheck, generation, or module-resolution issues with minimal diffs

### Language and framework implementation

- `typescript-developer`: implements focused TypeScript and JavaScript changes
- `nuxt-developer`: implements Nuxt 4, Vue 3, Nitro, Pinia, and server-side app work
- `nuxt-ui-specialist`: implements Nuxt UI pages, forms, dashboards, tables, overlays, and route tabs
- `go-developer`: implements Go handlers, use cases, services, and supporting infrastructure
- `python-developer`: implements FastAPI, service, repository, client, and pipeline changes

### Review specialists

- `code-reviewer`: final correctness, maintainability, test, and risk review
- `security-reviewer`: reviews auth, authorization, injection, secrets, logs, abuse paths, and tenant boundaries
- `database-optimizer`: reviews schema, migrations, indexes, queries, transactions, and query performance
- `api-designer`: reviews route contracts, schemas, status codes, response envelopes, and compatibility
- `typescript-reviewer`: reviews TypeScript and JavaScript changes for type safety and runtime correctness
- `go-reviewer`: reviews Go-specific structure, error handling, and test sufficiency
- `python-reviewer`: reviews Python-specific correctness, boundary discipline, and test sufficiency
- `lgpd-reviewer`: reviews Brazilian LGPD implications for personal and sensitive data

### Testing and documentation

- `tdd-guide`: drives red-green-refactor behavior for new work and bug fixes
- `test-expert`: chooses and implements the right test strategy across unit, integration, and E2E
- `e2e-runner`: creates and runs Playwright-based browser tests for user flows and UI regressions
- `doc-updater`: updates READMEs, setup docs, API docs, PRDs, specs, and operational notes

## Available Skills

There are currently `40` skills.

### Core planning and process

- `implementation-plan`
- `spec-to-feature-planning`
- `prd-authoring`
- `specification-authoring`
- `tool-usage-review`
- `context7-usage`

### General implementation and review

- `typescript-implementation`
- `go-implementation`
- `python-implementation`
- `code-review`
- `typescript-review`
- `go-review`
- `python-review`

### Testing

- `test-generation`
- `coverage-review`
- `regression-test-review`
- `mock-generation`
- `playwright-usage`
- `playwright-e2e-generation`

### Security, privacy, and boundary control

- `security-review`
- `auth-review`
- `input-validation-review`
- `secrets-review`
- `tenant-isolation-review`
- `lgpd-review`

### API, integration, and data

- `api-review`
- `api-contract-review`
- `external-integration-review`
- `database-review`
- `migration-review`
- `index-review`
- `query-performance-review`
- `performance-review`

### Documentation and PR workflow

- `documentation-review`
- `git-pr-review`

### Nuxt and Nuxt UI

- `nuxt-implementation`
- `nuxt-server-api`
- `nuxt-ui-implementation`
- `nuxt-form-validation`
- `nuxt-route-tabs`

## Nuxt Layer

This pack includes a dedicated Nuxt layer for projects following the Blueprint Nuxt UI conventions.

Use these skills together when working in a Nuxt internal app:

- `nuxt-implementation` for app/server/runtime behavior
- `nuxt-server-api` for Nitro server routes
- `nuxt-ui-implementation` for interface work
- `nuxt-form-validation` for Zod-backed `UForm` workflows
- `nuxt-route-tabs` for detail pages split into routed tabs
- `playwright-e2e-generation` for browser-level flows

`skills/nuxt-ui-implementation/references/` contains compact, targeted references for:

- conventions
- forms
- dashboard layout
- data tables
- navigation
- overlays
- auth screens

The Nuxt layer is intentionally additive. It does not replace the cross-stack standards in `AGENTS.md`; it refines them for Nuxt projects.

## Cross-Harness Support

The same role set is exposed in three harness-specific formats:

- Codex: `agents/codex/<agent>.toml`
- GitHub Copilot: `agents/github/<agent>.agent.md`
- Claude: `agents/claude/<agent>.md`

Behavior should stay aligned across all three surfaces. The format changes, not the intent.

## Recommended Working Flow

For most substantial engineering work, the pack assumes a flow like this:

1. Use `code-explorer` if the current behavior is unclear.
2. Use `planner` for multi-step or risky work.
3. Use `architect` when boundaries, module structure, or data flow may change.
4. Use the relevant implementation agent:
   - `typescript-developer`
   - `nuxt-developer`
   - `nuxt-ui-specialist`
   - `go-developer`
   - `python-developer`
5. Use specialist reviewers as needed:
   - `security-reviewer`
   - `database-optimizer`
   - `api-designer`
   - `lgpd-reviewer`
   - language-specific reviewers
6. Use `test-expert`, `tdd-guide`, or `e2e-runner` depending on the validation surface.
7. Use `code-reviewer` for final review.
8. Use `doc-updater` when behavior, setup, contracts, or operational workflows changed.

## When To Use Which Agent

Use these simple routing heuristics:

- Unknown current behavior: `code-explorer`
- Complex implementation path: `planner`
- Architecture or module boundaries: `architect`
- Broken checks: `build-error-resolver`
- API contract design: `api-designer`
- Security-sensitive code: `security-reviewer`
- DB schema/query/migration work: `database-optimizer`
- Personal or sensitive data: `lgpd-reviewer`
- Test-first delivery: `tdd-guide`
- Browser flow validation: `e2e-runner`
- Final review: `code-reviewer`

## Authoring Rules

### Agents

When adding or updating agents:

- Keep `AGENTS.md` as the policy source.
- Add the Codex role in `agents/codex/`.
- Add or regenerate the GitHub mirror in `agents/github/`.
- Add or regenerate the Claude mirror in `agents/claude/`.
- Keep the role prompt operational, not motivational.
- Include these sections when relevant:
  - `Prompt Defense Baseline`
  - role and mission
  - proactive activation
  - tooling expectations
  - workflow
  - review or implementation checklist
  - `Output Format`
  - related skills

### Skills

When adding or updating skills:

- Use lowercase hyphenated directory names.
- The folder name must match the frontmatter `name`.
- Keep `SKILL.md` concise and action-oriented.
- Move large examples, framework specifics, or detailed notes into `references/`.
- Add `scripts/` only when deterministic repeated behavior is actually useful.

## Validation Expectations

This pack should remain easy to validate mechanically.

At minimum, validate:

- every skill folder contains `SKILL.md`
- skill frontmatter includes `name` and `description`
- skill folder name matches skill `name`
- every Codex TOML parses
- every GitHub agent file has frontmatter
- every Claude agent file has frontmatter
- Codex, GitHub, and Claude role parity is preserved
- agent skill references point to real skills
- direct references to external agent-pack branding do not leak into the canonical prompts unless intentionally documented

## Suggested Validation Commands

These commands are good maintenance checks when editing the pack:

```powershell
rg -n "affaan-m|Vercel Agent Browser|Claude-only|CLAUDE\.md" agents skills
rg -n "db-review|name:\s*lgpd-reviewer" agents skills
```

For file inventory:

```powershell
Get-ChildItem -Path .\agents\codex -Filter *.toml
Get-ChildItem -Path .\agents\github -Filter *.agent.md
Get-ChildItem -Path .\agents\claude -Filter *.md
Get-ChildItem -Path .\skills -Directory
```

## Maintenance Notes

- Keep the role inventory and the skill inventory in sync with `AGENTS.md`.
- Prefer updating existing skills over creating near-duplicates.
- Keep direct framework guidance in the smallest useful skill or reference file.
- Preserve ASCII where practical, especially in agent and skill prompts.
- When adapting guidance from external inspiration, rewrite it into local standards rather than copying it through verbatim.

## Quick Start

If you are adopting this pack in another repository:

1. Copy or sync `agents/AGENTS.md`.
2. Copy the `skills/` directory.
3. Copy the matching `agents/codex/`, `agents/github/`, or `agents/claude/` surface for the harness you are using.
4. Add any repository-specific `AGENTS.md` overrides only when there is a real local rule that should supersede the shared pack.

## Current Inventory

- `21` agents in `agents/codex/`
- `21` GitHub mirrors in `agents/github/`
- `21` Claude mirrors in `agents/claude/`
- `40` skills in `skills/`

This README is meant to help people and agents orient quickly. The normative behavior still lives in [agents/AGENTS.md](/C:/Users/breno/Documents/obitec/ai-guidelines/agents/AGENTS.md).
