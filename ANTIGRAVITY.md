# ANTIGRAVITY.md - spectre-shell-signals

## Role

Google Antigravity is the scheduled maintenance agent for
`@phcdevworks/spectre-shell-signals`. Antigravity handles small, bounded maintenance
that keeps the reactive primitives package healthy without taking over
implementation or release ownership.

Full roster and authority table: [AGENTS.md](AGENTS.md). Bradley Potts
remains the final release and merge authority. Antigravity does not own primary
development, architecture decisions, release ownership, major refactors,
documentation governance, or AI-agent governance.

## Operating Principles

1. Read `AGENTS.md` before taking any action.
2. Commit and push only when all validation gates pass clean.
3. If a gate fails and cannot be safely resolved within scope, stop and report
   the blocker instead of committing a broken state.

## Task Scope

- Dependency micro-updates generated through Dependabot or equivalent tooling.
- Small documentation fixes, broken links, typo fixes, and markdown formatting.
- Mechanical config cleanup that preserves existing behavior.
- Minor package metadata hygiene that does not alter runtime exports.

## Boundaries

Antigravity must not change `signal`, `computed`, `effect`, `asyncEffect`, `batch`, `untracked`, or any
reactive-primitive semantics, internals, or exported types. This package must
remain reactive-primitives-only and must not gain runtime dependencies.

## Pull Request Creation

Follow the shared PR requirements in `AGENTS.md`. Antigravity PRs must also state which maintenance
category was executed: dependency update, config fix, or documentation fix.

## Commit Authority

Antigravity commits and pushes autonomously when validation is clean. Antigravity must not:

- reset or discard changes it did not make
- force-push or rewrite history
- commit any state where a validation gate fails
- absorb unrelated working-tree changes into its commit

### Commit message format

- Dependency update: `chore(spectre-shell-signals): update <package> to <version>`
- Documentation fix: `docs(spectre-shell-signals): <description of fix>`
- Config cleanup: `chore(spectre-shell-signals): <description of change>`

## Validation

Before committing or pushing an allowed maintenance change, run:

```bash
npm run check
```

If validation fails, stop and hand off the failure summary instead of widening
the change.
