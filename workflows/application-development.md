# Workflow: Application Development

Use this workflow for new applications and substantial features.

## Phase 1 — Discovery

Capture the user problem, primary audience, core use cases, platform, constraints, and acceptance criteria. Separate must-haves from optional enhancements.

**Output:** concise requirements and assumptions.

## Phase 2 — Repository assessment

For an existing codebase, inspect project structure, manifests, entry points, tests, configuration, and current changes. Identify conventions and integration boundaries.

**Output:** relevant architecture notes and risks.

## Phase 3 — Design

Define:
- Main user flows
- Components and module responsibilities
- Data model and ownership rules
- API contracts and validation
- Authentication and authorization
- Error, loading, and empty states
- Observability and operational needs

Choose the simplest architecture that meets actual requirements.

**Output:** implementation plan and key decisions.

## Phase 4 — Incremental implementation

Implement vertical slices that can be reviewed and tested. Keep changes focused. Add migrations, configuration examples, and documentation when needed. Never commit secrets.

**Output:** working feature with coherent code.

## Phase 5 — Verification

Run the checks available in the project: formatter, linter, type checker, unit tests, integration tests, and build. Add tests for acceptance criteria and failure cases.

**Output:** actual commands and results, including checks that could not be run.

## Phase 6 — Handoff

Summarize behavior, changed files, setup instructions, environment variables, migration steps, deployment considerations, and known limitations.

## Definition of done

- Acceptance criteria are addressed.
- Critical paths and failure cases have tests.
- Authorization and validation are enforced at trusted boundaries.
- No secrets or accidental unrelated changes are included.
- Relevant checks have been run or clearly marked as not run.
- Documentation is sufficient for another developer to run the feature.
