# Changelog

All notable changes to this project will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versioning reflects package releases published to npm.

## [Unreleased]

### Added

- A manual `Publish to npm` GitHub Actions workflow publishes a tagged release
  through npm Trusted Publishing (OIDC), so no npm token is stored. It refuses
  to publish a version without a `v<version>` tag or one already on npm.
  Trusted Publishing must be configured for this package on npmjs.com before
  the first run.

### Changed

- Brought the repo to the companywide repo standard (`REPO_STANDARD.md` in both
  HQ roots, 2026-12-15): standard `.editorconfig`, `.gitattributes`, and
  `.claude/settings.json`, Dependabot config, and issue templates; every agent
  guide carries the required sections; guides name Claude Code without a model
  ID. Workflows use `actions/checkout@v7` and `actions/setup-node@v7`.
- Google Antigravity replaces Google Jules as the bounded automated-maintenance
  agent (Bradley Potts, 2026-12-15), with the same scope and commit authority:
  `JULES.md` is now `ANTIGRAVITY.md`, and every agent guide names Antigravity.
- README names the actual consumers (`spectre-shell` and `spectre-init`'s
  `shell-app` template) instead of `spectre-tokens`, `spectre-ui`, and
  `spectre-ui-astro`, and no longer says Claude Code can commit. Every
  description of the `npm run check` gate now includes the consumer type checks.
- Claude Code now has read-only git access here, as companywide (Bradley
  Potts, 2026-12-12): it may read status, diffs, and history, and every
  mutating git command stays denied in the agent guides and
  `.claude/settings.json`. Codex still executes all commits and pushes.

## [1.6.1] - 2026-10-18

**Release Title:** TypeScript Declaration Compatibility

Contract change type: fix

### Fixed

- Published declarations now compile for TypeScript consumers whose `lib` is
  older than ESNext and who do not set `skipLibCheck`. 1.6.0's types used
  `[Symbol.dispose]` without declaring it; the package now ships a global
  `SymbolConstructor.dispose` declaration that merges with
  `lib.esnext.disposable`.

### Added

- `npm run check:consumer-types`, part of `npm run check`, type-checks the
  built declarations from ES2022 and ESNext consumer projects with
  `skipLibCheck` off.

## [1.6.0] - 2026-10-17

**Release Title:** Reactive Control and Equality

Contract change type: additive

### Added

- `untracked(fn)` runs `fn` without registering its reads as dependencies of
  the surrounding effect or computed. Writing a signal inside a computed still
  throws inside `untracked`.
- `Computed.peek()` reads a computed's current value without subscribing,
  matching `Signal.peek()`.
- `signal(value, { equals })` and `computed(fn, { equals })` accept a custom
  equality function in place of `Object.is`, so structured values can skip
  unchanged writes and stop propagation on equal recomputes.
- `ReadonlySignal<T>` type: a read-only view satisfied by both `Signal<T>` and
  `Computed<T>`. New `SignalOptions` and `ComputedOptions` types.
- Effect and async effect stop handles and computeds implement
  `Symbol.dispose`, enabling `using`. Attached only on runtimes that define
  `Symbol.dispose`.
- `npm run bench` propagation benchmarks, run against the built `dist`.

### Changed

- Signal writes no longer allocate when nothing is queued to flush, and
  notification iterates subscribers without copying them. Unobserved writes
  benchmark about 2x faster; deep computed chains and batched writes about 10%
  faster.

## [1.5.0] - 2026-10-12

**Release Title:** Propagation Correctness

Contract change type: semantic change

### Fixed

- Make propagation glitch-free. A signal write first marks every dependent,
  then flushes effects, so an effect that reads a signal and a computed
  derived from it, or two computeds over one source (a diamond), runs once per
  write with consistent values. Previously this held only inside `batch()`;
  unbatched writes could run an effect with a stale computed and then run it
  again.
- Stop propagation at unchanged computeds. A computed that recomputes to an
  `Object.is`-equal value no longer re-runs dependent effects or computeds,
  matching the equality check `signal` already applies to writes.
- Release computed subscriptions automatically. A computed subscribes to its
  sources only while an effect or another observed computed reads it, and
  unsubscribes through the whole chain when its last observer stops, so
  unobserved computeds no longer leak until `dispose()`. Unobserved reads stay
  correct by checking source versions on access. Effects that switch
  dependencies now unsubscribe from the ones they dropped.

### Changed

- Writing a signal inside a `computed` now throws
  `Signals cannot be written inside a computed.` Computeds are pure
  derivations; move writes into an `effect`.
- Standardized the package summary against the approved PHCDevworks product
  description.

## [1.4.0] - 2026-09-05

**Release Title:** Effect Recovery and Tooling Maintenance

Contract change type: semantic change

### Fixed

- Drain remaining batched effects before rethrowing the first error, so a failing
  effect cannot permanently strand other queued effects.
- Drain all effect cleanup callbacks before reporting the first error, route
  cleanup failures through `onError`, and restore runner state so subsequent
  dependency changes can retry. Async runs are aborted before cleanup on re-run.
- Execute late async cleanup registrations immediately when their originating
  run has stopped or been replaced, preventing leaked or misassigned cleanup.
- Allow release proposals to select patch versions with the `fix` classification
  and reject malformed classification values. Run the TypeScript release script
  with native type stripping and cover the CLI with regression tests.

### Changed

- Upgrade CI checkout and runtime setup actions to 7.0.1 and 7.0.0 respectively.
- Upgrade ESLint to 10.10.0 and Vitest to 5.0.0 without changing the supported
  runtime range or reactive primitive exports.
- Refresh the transitive PostCSS lockfile resolution from 8.5.26 to 8.5.28.
- Align contributor and agent guidance with the shipped async effect API,
  direct-to-main workflow, and standing release authority.

## [1.3.0] - 2026-08-09

**Release Title:** Async Effect Support

Contract change type: additive

### Added

- Added `asyncEffect(fn, options?)` — an additive async-capable effect
  variant for reactive bodies that perform cancelable async work (e.g.
  `fetch`). Dependencies are tracked only in the synchronous portion of the
  callback, before the first `await`. Each run receives a fresh `AbortSignal`
  that is aborted automatically on re-run and on `stop()`. Exported types:
  `AsyncEffectCallback`, `AsyncEffectContext`, `AsyncEffectOptions`. The
  synchronous `effect()` contract is unchanged. See
  `docs/decisions/async-effect-support.md` for the design rationale.

## [1.2.0] - 2026-07-21

Release Title: Integration and Adoption Release

Contract change type: additive

### Changed

- Added a `typescript` peer dependency range, `^5.0 || ^6.0 || ^7.0`, adding
  TypeScript 7 support alongside TypeScript 6. Internal tooling
  (ESLint/typescript-eslint) runs against TypeScript 6 via an
  `npm:@typescript/typescript6` alias since `typescript-eslint` does not yet
  support TypeScript 7's programmatic API; TypeScript 7's native compiler is
  available via the `@typescript/native` devDependency alias. Bumped
  `@typescript-eslint/eslint-plugin`, `@typescript-eslint/parser`, and
  `typescript-eslint` to `^8.65.0`.

### Added

- Added `docs/integration/spectre-tokens.md`, assessing which `spectre-tokens`
  values are static vs. reactive (only the active mode varies at runtime) and
  documenting the `signal`/`computed`/`effect` pattern for wiring mode-dependent
  token values into a consuming application.
- Added `docs/integration/spectre-ui.md`, documenting the pattern for wrapping
  `spectre-ui`'s pure recipe functions in `computed` and applying the resulting
  class strings to the DOM from `effect`.
- Added `docs/integration/spectre-ui-astro.md`, assessing the (currently
  nonexistent) Astro island lifecycle in `spectre-ui-astro` and recording the
  reference pattern for initializing signals at hydration and invoking
  `StopEffect` on teardown when the package ships its first interactive island.
- Added `docs/integration/guide.md`, the consuming-package integration guide:
  install, the state → derivation → effect pattern, shared signal instances,
  `computed`/`effect` usage in a component context, `StopEffect` cleanup
  patterns, and Astro-specific notes on island hydration and teardown. Ties
  together the patterns recorded in the `spectre-tokens`, `spectre-ui`, and
  `spectre-ui-astro` integration assessments.
- Added `docs/versioning-policy.md`, documenting how semver is applied to this
  package (what counts as breaking/feature/fix) and how downstream Spectre
  packages are coordinated on major releases. Linked from `CONTRIBUTING.md`.
- Added `@phcdevworks/spectre-manifest` as a devDependency. `spectre.manifest.json`
  at the repo root declares this package's ecosystem role, layer, exports, and
  allowed dependency targets. `check:ecosystem` validates it in the check pipeline.
- Added `scripts/check-readme-version.ts` and wired it into `npm run check` as
  `check:version-sync`, verifying the README "Current version/status" row
  matches `package.json`'s version on every check run.

## [1.1.0] - 2026-06-04

Release Title: Reactive Ergonomics Release

### Added

- **`signal.peek()`**: Reads the current signal value without registering a dependency. Use inside effects or computed bodies when you need the value but do not want the observer to re-run when it changes.
- **`batch(fn)`**: Defers subscriber notification until `fn` returns so that effects in diamond-dependency graphs run once per batch instead of once per signal write. Nested `batch()` calls defer until the outermost batch ends.
- **`EffectOptions.onError`**: Optional error handler for `effect(fn, { onError })`. When provided, errors thrown inside the effect callback are passed to `onError` instead of propagating. The effect stays active and re-runs on the next dependency change. Default behavior (no `onError`) continues to throw synchronously.

### Changed

- **Computed stability audit**: Confirmed and tested that no-op signal writes (`signal.value = signal.value`) do not re-derive downstream computed values or re-run downstream effects anywhere in the invalidation path.

## [1.0.0] - 2026-04-25

Release Title: Stable Reactive Primitives Release

### Added

- **Computed Disposal**: Added `computed.dispose()` so computed values can explicitly release tracked dependencies when they are no longer needed.
- **Public Types**: Exported `CleanupRegistrar` to describe the cleanup registration callback passed to `effect` functions.
- **Build Artifacts**: Added compiled `dist` output for CommonJS, ESM, and TypeScript declarations.

### Changed

- **Package Identity**: Aligned package naming and metadata around `@phcdevworks/spectre-shell-signals`.
- **Documentation**: Tightened README guidance around the package's reactive-primitives-only ownership.
- **Tooling**: Refreshed development dependencies, including TypeScript, ESLint, TypeScript ESLint, Prettier, and Vitest.

### Fixed

- **Effect Protection**: Added coverage for effects that synchronously trigger themselves.
- **Disposal Coverage**: Added tests for computed dependency cleanup after disposal.

## [0.0.1] - 2026-04-13

Release Title: Initial Reactive Primitives Foundation

### Added

- **Initial Release**: Published `@phcdevworks/spectre-shell-signals` as the minimal reactive-primitives package for the Spectre system.
- **Reactive Core**: Added framework-agnostic `signal`, `computed`, and `effect` primitives with tracked `.value` access, lazy derivation, synchronous invalidation, and effect cleanup/disposal semantics.
- **Coverage**: Added behavioral tests for unchanged writes, computed caching and laziness, dependency switching, nested computed values, multiple subscribers, and circular computed protection.
- **Tooling**: Added TypeScript build output with `tsup`, Vitest coverage for reactive semantics, and CI validation for build, test, and type-check workflows.
- **Documentation**: Added package README, contribution guidance, and repository metadata aligned to the scoped package and its narrow reactivity-only ownership.

[unreleased]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.6.1...HEAD
[1.6.1]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/phcdevworks/spectre-shell-signals/compare/v0.0.1...v1.0.0
[0.0.1]: https://github.com/phcdevworks/spectre-shell-signals/tree/v0.0.1
