# Onlooker Community

Observability, memory, and quality gates for AI-assisted development. Know what your agents are doing, and learn from what goes wrong.

Onlooker is early and maintained by one person. What's below is what exists today.

---

## What we build

**[ecosystem](https://github.com/onlooker-community/ecosystem)**: a Claude Code plugin marketplace. A shared event substrate plus plugins for session memory (archivist, librarian, historian), quality gates (tribunal, inspector, assayer), safety gates (warden, customs, compass), cost tracking (governor, bursar), and provenance (lineage). Plugins write to one schema-validated event log and never call each other directly.

**[schema](https://github.com/onlooker-community/schema)**: the canonical event schema, published to npm as `@onlooker-community/schema` and served at `schema.onlooker.dev`. It is the contract between plugins and everything that reads their events.

**[onlooker](https://github.com/onlooker-community/onlooker)**: the hosted side. It includes the site at [onlooker.dev](https://onlooker.dev), the app at [app.onlooker.dev](https://app.onlooker.dev), its API, and the `onlooker` CLI, which pushes approved lessons from your machine to your account.

---

## Getting started

Add the marketplace in Claude Code, install the substrate first, then the plugins you want:

```text
/plugin marketplace add onlooker-community/ecosystem
/plugin install ecosystem@onlooker-community
/plugin install inspector@onlooker-community
```

Before you install anything, read [what each plugin stores and sends to a model](https://github.com/onlooker-community/ecosystem/blob/main/docs/data-and-cost.md).

The CLI is optional and installs through Homebrew:

```bash
brew tap onlooker-community/tap
brew trust onlooker-community/tap
brew install onlooker
```

The rest of the documentation is at [docs.onlooker.dev](https://docs.onlooker.dev).

---

## Repositories

| Repository | What it is |
|------------|------------|
| [ecosystem](https://github.com/onlooker-community/ecosystem) | Claude Code plugin marketplace: the event substrate and its plugins |
| [schema](https://github.com/onlooker-community/schema) | Canonical event schema (`@onlooker-community/schema`) |
| [onlooker](https://github.com/onlooker-community/onlooker) | Website, web app, API, CLI, and the `@onlooker-community/lesson-contract` package |
| [docs](https://github.com/onlooker-community/docs) | Source for [docs.onlooker.dev](https://docs.onlooker.dev) |
| [homebrew-tap](https://github.com/onlooker-community/homebrew-tap) | Homebrew formula for the `onlooker` CLI |
| [onlooker.nvim](https://github.com/onlooker-community/onlooker.nvim) | Neovim integration (early) |

---

## Contributing

Start with [CONTRIBUTING.md](https://github.com/onlooker-community/.github/blob/main/CONTRIBUTING.md). Contributors are expected to follow the [Code of Conduct](https://github.com/onlooker-community/.github/blob/main/CODE_OF_CONDUCT.md).

If you've found a vulnerability, follow [SECURITY.md](https://github.com/onlooker-community/.github/blob/main/SECURITY.md) rather than opening an issue.

---

## License

Each repository carries its own license. `ecosystem`, `onlooker`, and `docs` are MIT-licensed.
