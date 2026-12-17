# Contributing to Onlooker Community

Thanks for helping. This guide applies to every repository in `onlooker-community` that doesn't have its own. Where a repository has its own `CONTRIBUTING.md`, that one comes first. [ecosystem](https://github.com/onlooker-community/ecosystem/blob/main/CONTRIBUTING.md) has one.

If you've found a vulnerability, don't open an issue. Follow [SECURITY.md](./SECURITY.md).

---

## Before you start

**Bug fixes and small improvements:** open a pull request directly.

**New features, new plugins, or anything that changes behavior people rely on:** open an issue first and describe what you want to build, so we can confirm it fits before you spend time on it.

**Changes to the event schema:** open an issue in [onlooker](https://github.com/onlooker-community/onlooker) first, where the schema lives at `packages/schema`. Every plugin and every reader of the event log depends on it (see below).

Onlooker is maintained by one person, so reviews can take a few days.

---

## Repository notes

### `ecosystem`: plugins

Plugins live in [ecosystem](https://github.com/onlooker-community/ecosystem) under `plugins/`, and that repository's [CONTRIBUTING.md](https://github.com/onlooker-community/ecosystem/blob/main/CONTRIBUTING.md) covers setup, conventions, and how to add one. In short: hooks are bash, events go through the shared emitter, and each plugin is released on its own.

### `onlooker/packages/schema`: the event schema

[`@onlooker-community/schema`](https://github.com/onlooker-community/onlooker/tree/main/packages/schema) is the contract between every plugin and everything that reads their events. It lives in the onlooker monorepo, which publishes it to npm and serves it at `schema.onlooker.dev`; the old [schema](https://github.com/onlooker-community/schema) repository is kept only for its history. Its versioning policy:

- Adding an event type, adding an optional payload field, or relaxing an enum is a **minor** release.
- Removing an event type, making an optional field required, tightening an enum, or changing `additionalProperties` is a **major** release, and it bumps `schema_version`.

A plugin can't emit a new event type until the type is registered here, so a schema change usually lands before the plugin change that needs it.

### `onlooker`: site, app, API, and CLI

[onlooker](https://github.com/onlooker-community/onlooker) is a pnpm and Turborepo monorepo that deploys to Cloudflare. Merging to `main` deploys to staging, and then to production after an approval step. Read its README before you touch `apps/api`, `apps/web`, or `packages/api-contract`: the API contract is checked against both the real API and the web app's mock.

---

## Development setup

Each repository's README lists its exact commands. They follow one of these patterns:

```bash
# ecosystem
mise install
npm ci
npm test

# onlooker
pnpm install
pnpm test
pnpm typecheck

# schema, docs
npm install
npm test          # schema
npm run dev       # docs
```

---

## Pull requests

1. **Branch** from `main`, named `<type>/<short-description>` (for example `fix/warden-false-positive`).
2. **Titles and commits** follow [Conventional Commits](https://www.conventionalcommits.org): `fix:`, `feat:`, `docs:`, `chore:`, `refactor:`, `test:`. Pull requests are squash-merged, so the title becomes the commit, and [release-please](https://github.com/googleapis/release-please) reads it to decide the version bump and write the changelog. Don't edit `CHANGELOG.md` by hand.
3. **Tests:** existing tests pass, and new behavior comes with tests.
4. **One concern per pull request.** Split unrelated changes.
5. **CI must pass** before merge.
6. **American English** in code, comments, docs, and commit messages.

---

## Reporting issues

Open a GitHub issue in the repository the problem is in and use its template. Include versions and steps to reproduce, and remove secrets and private session content first.
