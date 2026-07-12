# CLAUDE.md — flair-demo

> Repo-specific context.
> Read organisation CLAUDE.md first — it lives at `../flair-security/.github/CLAUDE.md`

---

## Quick reference

**Stack**: not finalized — see "Open questions" below
**Role**: FLAIR demo/showcase site — standard email/password auth, meant to let a visitor try
FLAIR without standing up the full platform themselves
**Licence**: Apache-2.0 (inferred — this repo isn't in the licensing split table in the org
`CLAUDE.md` yet; Apache-2.0 was chosen as the closest bucket match to `flair-ui`/`flair-helm`.
Confirm or correct once the org table is updated.)

---

## Status

This repo currently has no application code — only the org-standard CI/security baseline
(`security.yml`, `scorecard.yml`, `.plumber.yaml`, `.claude/settings.json`) added on
2026-07-13. Everything below is inferred from the repo description and PR history, not from
an implementation that exists yet.

## Open questions (need a maintainer decision before implementing)

- **What actually runs here?** PR #6 (`feat/e2e-docker-stack`, closed 2026-06-19 **without
  merging**) proposed a `docker-compose.e2e.yml` orchestrating PostgreSQL 16 + Dex v2.39 (OIDC,
  password grant) + `flair-core` + `flair-ui` behind nginx, with `flair-agent` commented out
  (needs `CAP_NET_ADMIN` + a real Linux kernel). That may still be the right shape for "email/
  password auth showcase" via Dex's password-grant flow, but since it was closed unmerged it
  should be treated as a **starting reference, not an approved plan**.
- **Is this a docker-compose orchestration repo (no source of its own, like `flair-helm`) or
  does it get real application code (a login/demo-data-seeding service)?** This decides whether
  `security.yml` ever needs a CodeQL job.
- **Where does it deploy?** (static demo environment vs. spun up on demand vs. local-only dev
  convenience) — affects whether secrets/OIDC client config here are real or CI-only fixtures.

---

## Build & test commands

Not applicable yet — no source code. If the docker-compose E2E approach from PR #6 is revived,
commands would look like:

```bash
docker compose -f docker-compose.e2e.yml up --build
# UI  → http://localhost:4200
# API → https://localhost:8443
# Dex → http://localhost:5556
```

---

## Repo structure

```text
flair-demo/
  README.md
  LICENSE
  CLAUDE.md
  .claude/settings.json
  .github/workflows/
    security.yml      ← Gitleaks + Plumber (no source code to Semgrep/CodeQL yet)
    scorecard.yml      ← OpenSSF Scorecard
    configuration/.gitleaks.toml
  .plumber.yaml
```

---

## Skills auto-loaded for this repo

Not yet assigned — depends on the stack decision above. Once resolved, cross-reference against
`../flair-security/.github/.project/skills/` the same way the other repos' CLAUDE.md files do.

---

## Repo-specific rules

- No `--tls-verify=false` or equivalent, anywhere, ever (org-wide non-negotiable)
- Whatever auth flow this repo showcases, it must reflect a **real, supported** FLAIR auth path
  (see `AuthProvider` in the org `CLAUDE.md`) — this repo should never invent a demo-only auth
  shortcut that doesn't exist in `flair-core`
