# Security policy

Onlooker is early-stage and maintained by one person. We take security reports seriously, but there is no on-call rotation, so expect a reply in days rather than hours.

This is the default policy for repositories in `onlooker-community`. A repository with its own `SECURITY.md` replaces this one; [ecosystem's](https://github.com/onlooker-community/ecosystem/blob/main/SECURITY.md) covers plugin-specific scope.

---

## Reporting a vulnerability

Please don't open a public issue, pull request, or discussion for a vulnerability.

Report it privately through GitHub instead. In the affected repository, open the **Security** tab and choose **Report a vulnerability**. For example: [ecosystem](https://github.com/onlooker-community/ecosystem/security/advisories/new).

A useful report includes:

- the repository, component, and version affected
- what an attacker controls, such as a fetched page, a file, a prompt, or a request
- the steps or input that reproduce it, and what happens as a result
- how severe you think it is

We'll acknowledge the report, keep you updated while we work on a fix, and credit you in the advisory unless you'd rather we didn't.

---

## Scope

The most important things to report:

- **Plugins** ([ecosystem](https://github.com/onlooker-community/ecosystem)): untrusted content that makes a hook run commands, write files, or send data it shouldn't. A safety gate that crafted input can bypass. Session content or secrets written outside `$ONLOOKER_DIR` or sent off the machine.
- **The hosted app and API** ([onlooker](https://github.com/onlooker-community/onlooker), `app.onlooker.dev`, `api.onlooker.dev`): authentication, isolation between accounts, and anything that exposes session summaries or private lessons.
- **Public lessons**: a lesson served publicly that carries an injected instruction, a secret, or a deliberately misleading claim.
- **The CLI and the Homebrew formula**: anything that runs unexpected code on install or upgrade.

Lower priority, but still welcome:

- Theoretical issues without a practical exploit path.
- Vulnerabilities in third-party dependencies. Report those upstream, and tell us if one affects us directly.
- Anything that requires an attacker who can already run code as your user.

Behavior of Claude Code itself, or of the model, should be reported to Anthropic.

---

## Supported versions

Fixes land in the latest release of the affected component. Older releases are not patched.
