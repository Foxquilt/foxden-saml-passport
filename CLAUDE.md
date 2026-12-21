# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo-Specific Commands

```bash
# Build (compiles TypeScript to lib/)
yarn build

# Run all checks: lint + tsc typecheck + mocha tests with nyc coverage
yarn test

# Run only mocha tests (skips lint/tsc), in watch mode
yarn test-watch

# Lint (ESLint + prettier check) / auto-fix (ESLint on src + prettier write)
yarn lint
yarn lint:fix

# Type check (identical to `yarn build` — tsconfig.json has no noEmit, so this also emits to lib/)
yarn tsc

# Coverage report (lcov + text)
# nyc wraps mocha automatically via `yarn test`

# Release (git clean, `npm ci`, lint, tests, build; then release-it)
yarn prerelease && yarn release

# Watch modes (runs all *-watch scripts concurrently)
yarn watch
```

## Architecture

This is a published npm library (`@foxden/saml-passport`, `main: ./lib`). It is a Foxquilt fork of the upstream `@node-saml/passport-saml` package, adapted to use the internal `@foxden/node-saml` package instead of `@node-saml/saml-core`.

**Key difference from upstream:** The SAML core logic lives in `@foxden/node-saml` (a separate repo: `foxden-node-saml`), not in this repo. This repo only contains the Passport.js strategy wrappers.

## Source Files (`src/`)

```
src/
  index.ts             # Public exports: Strategy, AbstractStrategy, MultiSamlStrategy, the verify/config types + re-exports from @foxden/node-saml
  strategy.ts          # AbstractStrategy (base) + Strategy (concrete) — single-provider SAML
  multiSamlStrategy.ts # MultiSamlStrategy — dynamic multi-provider SAML via getSamlOptions callback
  types.ts             # TypeScript types: VerifiedCallback, VerifyWithRequest, VerifyWithoutRequest, MultiStrategyConfig, PassportSamlConfig, etc.
```

## Testing

- Framework: **Mocha** (not Jest) + Chai assertions + Sinon stubs
- Coverage: **nyc** (Istanbul), config in `.nycrc.json` — reporters: `lcov` + `text`
- Test files: `test/strategy.spec.ts`, `test/multiSamlStrategy.spec.ts` — both use fixtures from `test/types.ts` (shared certs) and `test/static/`
- Mocha config lives in `.mocharc.json` (spec glob `test/**/*.spec.ts`, requires `choma` + `ts-node/register`)
- Run with: `yarn test` (runs lint + tsc + `nyc mocha`)

## Key Design Patterns

- `AbstractStrategy` extends `passport-strategy`'s `PassportStrategy` and holds shared sign-on/logout verify function logic
- `Strategy` sets `static newSamlProviderOnConstruct = true` — creates a `SAML` instance in the constructor
- `MultiSamlStrategy` sets `static newSamlProviderOnConstruct = false` — defers `SAML` instantiation to each `authenticate()` call, creating a new instance per request via `getSamlOptions`
- Both strategies accept two verify functions: `signonVerify` (SSO) and `logoutVerify` (SLO)
- `passReqToCallback` option toggles between `VerifyWithRequest` and `VerifyWithoutRequest` signatures

## CI

`.circleci/config.yml` runs `npm run lint`, `npm run build` and `npm run test` on every build, and publishes with `npm publish`. `.github/workflows/workflow.yml` also runs the build/test on Node 18, 20 and latest for pushes and PRs to master (plus CodeQL and a stale-bot).

## Publishing

Built output goes to `lib/` (compiled JS + `.d.ts`). The `files` field in package.json limits published content to `lib/`, `README.md`, and `LICENSE`. Version bumping and GitHub release notes are handled by `release-it` + `@cjbarth/github-release-notes`.

## Agent skills

### Issue tracker

Issues are tracked in Jira project NCP (`https://foxquilt.atlassian.net`), via the `jira-housekeeping` skill. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), applied as Jira labels on NCP tickets. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
