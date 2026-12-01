# Project: aboutme

Personal website and CV of the homelab owner, built on Ghost 5 (SQLite), plus an `llms.txt` profile for AI recruiters and assistants.

Part of the beton-dysk homelab. `main` deploys to `https://aboutme.${DOMAIN}` (and the tailnet) via `.github/workflows/deploy.yml` → QNAP webhook. The rules of the stacks repository's `CLAUDE.md` apply here too: No-Ports, Traefik/TSDProxy label standard, `${VAR}` syntax, English only, Conventional Commits.

## Layout
- `docker-compose.yml`: single Ghost service. Container, router, middleware and TSDProxy names use `${APP_NAME}`, so preview copies (`aboutme-prN`) never collide with production.
- `llms.txt`: the AI-facing profile. Treat its content as owner-authored data and only edit it when asked.
- `lab.toml`: lab tooling config (protected paths, smoke paths, preview, tests, code graph).
- `.github/workflows/`:
  - `validate`: PR check,
  - `preview`: label `preview` → `aboutme-prN.osabosa.pl`,
  - `deploy`: `main` → production.

## Rules
- Ghost content (posts, images, `ghost.db`) lives on the NAS under `/share/Container/stacks/ops/${APP_NAME}/content`, owned by `1000:100`. Never commit it.
- A preview starts with an empty Ghost content directory: a fresh blog, not a copy of production.
- Secrets come from GitHub Secrets, packed into `.env` on deploy. Previews only receive `PREVIEW_*` secrets.
- Work in a worktree on a `<type>/<scope>-<slug>` branch. Merge only via `lab land`.

## Development notes
- Ghost needs the `X-Forwarded-Proto=https` middleware because TLS terminates at Cloudflare.
- `llms.txt` is currently mounted from `/share/Container/stacks/ops/${APP_NAME}/llms.txt`, not from this repository. Switching to the repository copy (`./llms.txt`) needs the webhook same-path mount (stacks PR "infra(webhook): same-path mounts ...") to be deployed first.
