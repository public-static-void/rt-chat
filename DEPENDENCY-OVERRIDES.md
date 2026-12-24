# Dependency Overrides

This repository pins two transitive dependencies above the version ranges their parents declare, using npm `overrides`. Both pins exist to close a high-severity advisory that no published upstream release resolves. This file records what each override is, why it is needed, and when it can be removed.

npm is the canonical package manager here: `package.json`, `package-lock.json`, `frontend/package.json`, and `frontend/package-lock.json` are the only resolution sources. Do not reintroduce a second lockfile format (for example a `bun.lock`); a parallel lockfile resolves `ws` back to a vulnerable version and quietly undoes the fix recorded below.

## Advisories closed

| Advisory | CVE | Package | Severity | Patched |
| --- | --- | --- | --- | --- |
| `GHSA-37g9-w4hg-h9qr` | `CVE-2026-140009` | `ws` | high (CVSS 7.5) | `8.23.0` |
| `GHSA-7589-6fvf-x4pw` | `CVE-2026-121707` | `effect` | high (CVSS v4 8.7) | `3.22.1` |
| `GHSA-f763-mv98-7rv9` | `CVE-2026-139877` | `mysql2` | high | `3.25.0` |

## Override 1 — `ws`

| Field | Value |
| --- | --- |
| Manifest | `frontend/package.json` |
| Entry | `overrides.ws` |
| Value | `^8.23.0` |
| Resolved version | `8.23.1` (`frontend/package-lock.json` → `node_modules/ws`) |
| Parent package | `engine.io-client@6.6.6`, pulled in by `socket.io-client@4.8.1` |
| Parent-declared range | `ws ~8.21.0` |
| Advisory | `GHSA-37g9-w4hg-h9qr` / `CVE-2026-140009` |

The advisory affects `ws >=8.0.0 <8.23.0` and is a memory-exhaustion denial of service driven by unbounded automatic pong responses.

**Why an override instead of an upgrade.** Every published `engine.io-client` release through `6.6.8` still declares `ws ~8.21.0`, and `socket.io-client` through `4.8.4` still depends on `engine.io-client ~6.6.1`. The newest `ws` Dependabot's resolver reaches along that path is `7.4.6`, which is itself inside the affected range. No combination of released versions clears the advisory, so the resolved copy has to be forced.

**Upstream divergence.** `engine.io-client` declares `~8.21.0`, but the installed tree carries `8.23.1`. npm does not enforce a parent's declared range against an override — the install succeeds and `npm ls` reports the entry as `overridden`. `ws 8.23.0` is additive (a new `maxPendingAutoPongs` option alongside the pong-flood fix) and `8.23.1` contains bug fixes only, so the forced version stays inside the 8.x major `engine.io-client@6.6.6` was written against. This pairing is not an upstream-supported combination, even though the risk is low.

**Removal condition.** Drop this override once `engine.io-client` publishes a release whose `ws` range includes `>=8.23.0` **and** `socket.io-client` depends on that release. Then upgrade `socket.io-client`, delete the `overrides.ws` entry from `frontend/package.json`, regenerate `frontend/package-lock.json`, and re-run the revalidation set below.

## Override 2 — `effect`

| Field | Value |
| --- | --- |
| Manifest | `package.json` (repository root) |
| Entry | `overrides.effect` |
| Value | `3.22.6` (exact) |
| Resolved version | `3.22.6` (`package-lock.json` → `node_modules/effect`) |
| Parent package | `@prisma/config@7.10.1`, pulled in by `prisma@7.10.1` |
| Parent-declared range | `effect 3.20.0` (exact pin, no range operator) |
| Advisory | `GHSA-7589-6fvf-x4pw` / `CVE-2026-121707` |

`effect` reaches this project only as build and CLI tooling: `prisma` → `@prisma/config` → `effect`. `@prisma/client` does not depend on it, so the override affects code generation, not application runtime.

**Why an override instead of an upgrade.** `@prisma/config@7.10.1` pins `effect` to exactly `3.20.0`. Prisma 7.10.1 is the current release line for this project, and no published `@prisma/config` release widens that pin past the advisory's `3.22.1` fix floor.

**Upstream divergence.** An exact pin signals tight coupling: `@prisma/config` imports `effect` and `effect/Function` and uses the `Schema` and `Either` APIs. The forced version stays on the 3.x major and same-major `Schema` consumers are unaffected, but `3.22.6` is not a version Prisma has published support for. An exact override — rather than a caret range — keeps the pin from drifting into the `effect` 4.x line, where `latest` already points.

**Removal condition.** Drop this override once `@prisma/config` (shipped by `prisma`) publishes a release depending on `effect >=3.22.1`. Then upgrade `prisma` and `@prisma/client`, delete the `overrides.effect` entry from `package.json`, regenerate `package-lock.json`, and re-run the revalidation set below.

## Override 3 — `mysql2`

| Field | Value |
| --- | --- |
| Manifest | `package.json` (repository root) |
| Entry | `overrides.mysql2` |
| Value | `^3.25.0` |
| Resolved version | `3.27.0` (`package-lock.json` → `node_modules/mysql2`) |
| Parent package | `prisma@7.10.1` (devOptional dependency) |
| Parent-declared range | `mysql2@3.24.4` (exact pin) |
| Advisory | `GHSA-f763-mv98-7rv9` / `CVE-2026-139877` |

The advisory affects `mysql2 <3.25.0` and is a SQL injection vulnerability under MySQL's `NO_BACKSLASH_ESCAPES` SQL mode. This project uses PostgreSQL via `@prisma/adapter-pg`; `mysql2` is only a transitive `devOptional` dependency of `prisma` used for MySQL driver support during code generation — not at runtime.

**Why an override instead of an upgrade.** `prisma@7.10.1` pins `mysql2` to exactly `3.24.4`. No stable Prisma 7.x release with `mysql2 >= 3.25.0` exists yet (7.11.0-dev uses 3.26.1 but is not stable; 7.10.2+ not published; 8.x is a breaking change). The earliest fixed version is 3.25.0.

**Upstream divergence.** `prisma@7.10.1` declares `mysql2@3.24.4` as an exact pin for its `devOptional` MySQL driver dependency. The forced version `^3.25.0` stays on the 3.x major and the 3.25.0 release is a security fix with additive escaping logic — same-major consumers are unaffected. This pairing is not an upstream-supported combination, but the risk is low because `mysql2` is only used by Prisma CLI tooling (`prisma generate`), not application runtime.

**Removal condition.** Drop this override once `prisma` publishes a stable release depending on `mysql2 >= 3.25.0`. Then upgrade `prisma` and `@prisma/client`, delete the `overrides.mysql2` entry from `package.json`, regenerate `package-lock.json`, and re-run the revalidation set below.

## Gate scope

The blocking audit threshold is `--audit-level=high`: `high` and `critical` advisories fail the gate, while `moderate` and `low` advisories are reported but do not block. Both the root project and `frontend/` must pass at that threshold. This repository has no test runner, so the gate is the command set below plus the audit result.

## Revalidation

Run from the repository root. Both `npm ci` and `npm audit` need network access — the installs fetch from the registry and `audit` queries the advisory endpoint — so an offline run cannot pass and must be reported as blocked rather than green.

```bash
npm ci
npm ci --prefix frontend
npm audit --audit-level=high
npm audit --audit-level=high --prefix frontend
npm ls mysql2
npm ls effect
npm ls ws
npm ls ws --prefix frontend
npm run build
npm run lint --prefix frontend
```

Expected result: both `npm ci` runs and both `npm audit` runs exit 0 with no advisory IDs present; `npm ls mysql2` reports `3.25.x` or `3.26.x` at the root marked `overridden`; `npm ls effect` reports `3.22.6` at the root; `npm ls ws` reports `8.23.1` in both trees, with the frontend entry marked `overridden`; `npm run build` and `npm run lint --prefix frontend` exit 0. The build runs `prisma generate` against the forced `effect` and `mysql2`, which is the compatibility proof for those overrides.

Any edit to an `overrides` entry belongs in the same change as its regenerated lockfile, followed by this command set. The lockfiles pin the audited versions; refreshing them is a separate, reviewed change, and it re-runs this set.
