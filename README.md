# dep-firewall

A GitHub Action (and install-time shim) that blocks dependencies younger than a configurable minimum age (default: 24h). Targets the supply-chain window where a freshly-published malicious package version is most likely to be live and most likely to be unreviewed.

## Problem

Most published-package supply-chain attacks (compromised maintainer, typosquat, dependency confusion) are detected, yanked, or remediated within hours of upload. A simple "do not install anything published in the last 24h" policy catches a large share of these without needing per-package allowlists or signature verification.

Several ecosystems already ship native min-age controls:

- npm has `--before <date>` (resolution, not enforcement).
- pnpm has `minimumReleaseAge` config.
- cargo has `--locked` workflows + `cargo-deny`.

Where ecosystems already provide native min-age enforcement, this project should **defer to them** rather than re-implement.

## Scope

**Primary target:** Node.js dependencies pulled in during the build of GitHub Actions themselves (i.e. `node_modules` of an Action's `dist/`, `lib/`, etc.). This is the user's biggest pain point — Action authors using `npm install` / `yarn` / `pnpm` without min-age guarantees, and downstream consumers of those Actions inheriting that risk transitively.

**Secondary targets** (only where no native min-age flag exists or it isn't being used):

- GitHub Actions `uses:` references in `.github/workflows/*.yml` — checking that the resolved tag/SHA points to a release older than the threshold.
- pip / poetry / uv.
- Go modules.

**Out of scope (for v1):**

- Ecosystems where a native min-age flag is already wired up in the project's config.
- Static analysis of package contents.
- Maintainer-identity / signature verification.

## Constraints

1. **Must run on every repo** — so the Action itself has to be cheap to install and cheap to run.
2. **Cannot add significant build-time overhead.** Latency budget should be measured in seconds, not minutes. Caching of registry-age responses is mandatory.
3. **Two install paths must both be covered:**
   - Installing the Action (its own deps, when the Action is built/published).
   - Building the consumer's code (deps pulled during the consumer's CI).
4. **Behavior on detection:** auto-substitute the most recent version older than the threshold *and/or* block at install time via a shim/proxy so the package manager only ever sees compliant versions. (Hard-fail-the-build mode is acceptable as a fallback, but the goal is for the build to succeed with a substituted version.)
5. **No proprietary code or vulnerability data should be uploaded** to third-party planning tools — this repo is intentionally clean-slate so it can be designed in the open.

## Design questions for the plan

- **Shim vs. resolver-rewrite vs. lockfile-rewrite** — which combination gives the lowest-overhead, most-transparent enforcement for npm / pnpm / yarn?
- **Registry-age caching strategy** — public CDN proxy? GitHub Actions cache? Per-repo cache? What's the cache invalidation story given the threshold itself is time-relative?
- **Lockfile-aware mode** — only check deps that *changed* vs. the base ref of a PR, so steady-state CI cost stays near zero.
- **Auto-substitution safety** — substituting an older version may break semver-pinned consumers. What's the fallback ladder (older patch → older minor → fail)?
- **`uses:` enforcement** — actions are pinned to tags/SHAs; how do we resolve a SHA back to a release date efficiently?
- **Telemetry / observability** — how does a repo owner see what got substituted and why, without leaking dep info to third parties?

## Repo state

Empty scaffold. Plan + implementation to follow via `/ultraplan` on Claude Code on the web.
