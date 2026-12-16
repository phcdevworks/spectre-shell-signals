# CLAUDE.md - spectre-shell-signals

## Verified TODO Completion Workflow

For every TODO item Claude Code completes, use this sequence in the same change:

1. Keep the item in `TODO.md` while implementation or verification is in progress.
2. Confirm every acceptance criterion is met and the repository's required tests and validation gate pass.
3. Only after verification passes, remove the completed item from `TODO.md` immediately; do not leave it active or checked off.
4. Update `CHANGELOG.md` under `[Unreleased]` as usual, update the applicable `ROADMAP.md` shipped/status table and phase text, and update every other affected status or dependency reference.

If implementation is incomplete or any required check fails, keep the TODO item open and do not describe the work as shipped.

**Package:** `@phcdevworks/spectre-shell-signals`
**Human owner:** Bradley Potts
**Primary AI developer:** Claude Code

This file is the authoritative guide for Claude Code operating in this
repository. Read it before touching any source file.

## Multi-Agent Team

Full roster, authority table, and PR requirements: [AGENTS.md](AGENTS.md).
Claude Code is the lead implementation authority for reactive primitive
authoring, source changes, and architecture. Resolve implementation conflicts
by referencing this file and `AGENTS.md`.

## Git Access — Read-Only

**Claude Code has read-only git access in this repo, as part of a companywide
policy.** Claude Code must not run `git commit`, `git push`, `git tag`, or
any other git command that changes the repository, its refs, its configuration, or a remote — here. This supersedes the
prior commit/push/tag grant described in [AGENTS.md](AGENTS.md). OpenAI
Codex now executes all git operations for this repo; see
[AGENTS.md](AGENTS.md) and [CODEX.md](CODEX.md).

When work is ready, Claude Code runs all validation, then stops short of any mutating git command and hands off to Codex (or Bradley Potts) with a summary of
files changed and validation performed.

## Pull Request Creation

Follow the shared PR requirements in `AGENTS.md`. Claude Code hands validated changes to Codex or Bradley Potts for commit and
immediate push directly to `main`. A PR requires Bradley's explicit exception.
Claude Code does not execute git operations.

## Commands

```bash
npm install          # install deps
npm run typecheck    # TypeScript check, no emit
npm run lint         # ESLint
npm run build        # tsup -> dist/ (ESM + CJS + .d.ts)
npm run test         # vitest run (one-shot)
npm run check:consumer-types # type-check dist/ declarations as an ES2022 and an ESNext consumer
npm run bench        # build, then vitest bench against dist/
npm run check        # typecheck + lint + build + check:consumer-types + test + check:version-sync + check:ecosystem (the full gate)
npm run format       # prettier --write
npm run clean        # rm -rf dist
npm run release:propose  # propose semver bump from CHANGELOG.md [Unreleased]
```

`npm run check` is the authoritative pre-publish and pre-PR gate. Always run it
before declaring work done.

## Architecture

```text
src/
  index.ts              # public re-exports only
  signal.ts             # Signal<T> - mutable reactive value
  computed.ts           # Computed<T> - lazy derived value with disposal
  effect.ts             # effect() - reactive side-effect with cleanup
  asyncEffect.ts        # asyncEffect() - cancelable effects with synchronous tracking
  batch.ts              # batch() - deferred subscriber notification
  internals/
    dispose.ts          # Symbol.dispose runtime support flag
    node.ts             # Node - subscriber registry per reactive source
    tracking.ts         # activeObserver stack, withTracking, untracked, clearTracking
tests/
  propagation.bench.ts  # propagation benchmarks (run against dist/)
  release.test.ts       # release proposal CLI tests
  signals.test.ts       # reactive primitive contract tests
```

**Reactive model**: every `.value` read inside a tracked context (effect or
computed) registers the reader as a subscriber on that signal's `Node`. When a
signal is written, its `Node` fans out `notify()` to all subscribers. Computed
values propagate invalidation lazily; effects re-run immediately.

**Internals are private**: `Node` and `tracking.ts` are not exported. Do not
export them.

## Public API

```ts
signal<T>(initialValue: T, options?: SignalOptions<T>): Signal<T>
computed<T>(fn: () => T, options?: ComputedOptions<T>): Computed<T>
effect(fn: EffectCallback, options?: EffectOptions): StopEffect
asyncEffect(fn: AsyncEffectCallback, options?: AsyncEffectOptions): StopEffect
batch(fn: () => void): void
untracked<T>(fn: () => T): T
```

Exported types: `Signal`, `ReadonlySignal`, `SignalOptions`, `Computed`,
`ComputedOptions`, `EffectCallback`, `EffectCleanup`,
`EffectOptions`, `CleanupRegistrar`, `StopEffect`, `AsyncEffectCallback`,
`AsyncEffectContext`, `AsyncEffectOptions`.

Before adding any export, ask:

- Does this directly support primitive reactivity?
- Is this required now, not hypothetically later?
- Would this make the package feel more like a store or framework runtime?

If there is any doubt, do not add it.

## Non-goals (do not add)

Stores, selectors, atoms, resources, async signals, DOM helpers, framework hooks
(`useSignal`), persistence, event buses, observable streams, middleware, plugins,
devtools, transaction systems, scheduler complexity.

See `AGENTS.md` for the full boundary list.

## Tooling

| Tool                       | Config                                   |
| -------------------------- | ---------------------------------------- |
| TypeScript 6               | `tsconfig.json`                          |
| tsup                       | `tsup.config.ts`                         |
| ESLint + typescript-eslint | `eslint.config.ts`                       |
| Prettier                   | `.prettierrc`                            |
| Vitest                     | `vitest.config.ts`                       |
| CI                         | `.github/workflows/ci.yml` (Node 22, 24) |

`tsconfig.json` includes `"ignoreDeprecations": "6.0"` — required for TypeScript
6 compatibility with some legacy flags. Do not remove it.

## Development Rules

- Edit the smallest focused change that solves the problem.
- Never skip `npm run check` before claiming work is done.
- Tests are part of the contract — behavior changes require test updates.
- Do not add comments that explain what the code does; well-named identifiers
  handle that.
- Do not create new files unless strictly necessary.
- The `dist/` directory is generated — never edit it directly.

## Test Expectations

Reactive packages drift when semantics are changed casually. Changes that affect
behavior should add or update coverage for cases such as:

- signal read/write behavior
- unchanged writes not notifying dependents
- computed laziness and caching
- dependency invalidation
- effect initial execution
- cleanup before re-run and on disposal
- dependency switching
- nested computed values
- multiple subscribers
- circular/self-referential protection where applicable

Do not change semantics without tests that prove the intended behavior.

## Documentation Requirements

README and package metadata must stay aligned with the actual implementation.

- Keep the README narrow and package-oriented.
- Document only exports that actually exist.
- Reinforce non-goals to prevent drift.
- Avoid speculative roadmap language.
- Keep naming, repository URLs, badges, and package metadata consistent.

If the repository name, package name, and docs are misaligned, fix that as part
of repo hygiene.

## Change Sizing

Prefer small, controlled changes:

- one semantic fix
- one documentation alignment pass
- one validation or CI improvement
- one metadata consistency fix

Avoid large mixed changes that combine runtime redesign, docs rewrite, packaging
changes, test overhauls, and naming changes unless all are required to resolve one
clearly bounded issue.

## Drift Check Before Finalizing

Before submitting work, review the result against these questions:

- Is the package still reactive-primitives-only?
- Did any store-like concept leak in?
- Did any framework-specific concept leak in?
- Did the public API grow unnecessarily?
- Did docs promise anything not implemented?
- Did package metadata stay consistent with repo identity?

If any answer is yes, fix the drift before finishing.

## Release Hygiene

- Update `CHANGELOG.md` under `[Unreleased]` for any user-visible change.
- `package.json` version follows semver.
- Run `npm run release:propose` to get a semver bump proposal from
  `CHANGELOG.md [Unreleased]`.
- `npm run check` runs automatically as `prepublishOnly`.
- CI runs on every push/PR to `main` across Node 22 and 24.
- Cutting the release itself — version bump, changelog versioning,
  `v<version>` tag, and GitHub Release — is Codex's job; see `CODEX.md`
  "Release-Readiness Checklist" for the full procedure. `npm publish` stays
  with Bradley Potts regardless of who prepares the release.
