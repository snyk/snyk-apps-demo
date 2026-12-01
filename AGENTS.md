# AGENTS.md

<!--
Format conventions (keep consistent when adding rules):
- Each rule is a single bullet. Use one of these prefixes:
    when: <trigger> — do: <action>      (conditional)
    always: do: <action>                (unconditional, do this everywhere)
    never: <action>                     (prohibition)
    glossary: <term> = <definition>     (project terminology)
- Keep rules imperative, terse, and scannable.
- Include a trailing `Rationale: ...` sentence only when the *why* matters for compliance.
- For long guides, keep details in `docs/*.md` or `README.md` and add a `when:/always: do: follow <path>` pointer here.
-->

## Overview
- glossary: snyk-apps-demo = example Node.js / TypeScript / Express / EJS Snyk App that shows the OAuth 2.0 install flow, scoped API calls (V1 and REST), and a dummy admin view. It is a teaching/demo repository, not a Polaris-deployed service.
- glossary: Snyk App = OAuth 2.0 integration that receives scoped access to the Snyk API after consent. Public docs: https://docs.snyk.io/snyk-api/snyk-apps
- glossary: owner = `@snyk/platformeng_identity-tenancy`; Slack [#ask-platform-engineering](https://snyk.slack.com/archives/C08LCKLSPLZ). Prefer `@identity-tenancy-oncall` for inbound asks.

## Layout
- glossary: `src/index.ts` = process entry; loads `.env`, constructs `App` with controllers, listens on `config.port` (default 3000).
- glossary: `src/app.ts` = Express app wiring: env checks, lowdb init, Passport OAuth2, helmet/rate-limit/session, routes, error handler.
- glossary: `src/lib/controllers/` = route controllers (`auth`, `callback`, `projects`, `settings`, `admin`, `index`, `default`).
- glossary: `src/lib/utils/` = OAuth2 strategy, Snyk API clients, token refresh, encrypt/decrypt, lowdb helpers.
- glossary: `src/scripts/create-app.ts` = CLI (`npm run create-app`) that registers a Snyk App via the API and writes `.env`.
- glossary: `src/views/` = EJS templates for user and admin pages; `src/public/` = static assets.
- glossary: `config/default.json` = API/app base URLs, OAuth paths, port.
- glossary: `docs/` = `api-flow.md` (OAuth/API reference) and `demo-app-flow.md` (user vs admin walkthrough).
- glossary: `tests/` = Jest tests (unit under `tests/src/`, helpers under `tests/helper/`).
- never: commit `.env` or the local lowdb data file `db/db.json` (ignored via `db/*`) — they hold client secrets and tokens.

## Running locally
- when: first-time setup — do: use Node matching `.nvmrc` (16.14.2), then `npm ci`.
- when: no Snyk App credentials yet — do: `npm run create-app -- --authToken=… --orgId=… --scopes=… --name=…` (optional `--redirect-uris=…`). That writes `.env` with `CLIENT_ID`, `CLIENT_SECRET`, `REDIRECT_URI`, `SCOPES`, `ENCRYPTION_SECRET`. Or copy `.env.example` and fill values for an existing app.
- when: building — do: `npm run build` (`tsc` into `dist/`, then copies `src/public` and `src/views`).
- when: running the compiled app — do: `npm run dev` (`node dist/index.js`), then open http://localhost:3000 (admin at `/admin`).
- when: iterating on TypeScript without a prior build — do: `npm run dev:ts` or `npm run dev:ts-watch`.
- always: do: follow `README.md` for create-app flags and env var meanings; follow `docs/api-flow.md` and `docs/demo-app-flow.md` before changing OAuth or page flows.

## Testing and lint
- when: unit tests — do: `npm test` (Jest).
- when: linting TypeScript — do: `npm run lint` (ESLint + Prettier config). Format with `npm run format`.
- when: linting EJS — do: `npm run lint:ejs`.
- always: do: keep new tests under `tests/` mirroring `src/` where practical (see `.github/CONTRIBUTING.md`).

## Docs (read before deep work)
- when: changing install/OAuth/API usage — do: read `README.md`, `docs/api-flow.md`, and the public [Snyk Apps docs](https://docs.snyk.io/snyk-api/snyk-apps).
- when: changing user or admin pages — do: read `docs/demo-app-flow.md`.
- when: unsure who to ask — do: [#ask-platform-engineering](https://snyk.slack.com/archives/C08LCKLSPLZ) and `@identity-tenancy-oncall`.

## Committing
- always: do: use Conventional Commits (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, …).
- when: sending a PR — do: run `npm run lint` and `npm test`; PRs are reviewed only when checks pass (see `.github/CONTRIBUTING.md`).
