Shared vocabulary and where code lives are in [CONTEXT.md](CONTEXT.md). Use those words and propose additions for naming and formatting.

## Ground rules

1. **Template first.** People clone this and diverge right away. Keep it generic and minimal; the example flows (the users API, the dashboard) are documentation as code. If a change only makes sense for one project, it does not belong here.
3. **Performance without compromise.** Render on the server, keep client JavaScript to what Datastar needs, and treat binary size, memory and verification time as features. Prefer the standard library; every dependency needs a reason.
4. **Network-ready dev servers.** The server binds `0.0.0.0:3000`, so it works the same on localhost, the LAN and Tailscale. Never bake `localhost` into code, emails or auth callbacks: origins come from `PUBLIC_URL`, `INTERNAL_URL` and `TRUSTED_ORIGINS`.
5. **Monorepo-aware.** `packages/database`, `packages/auth`, `apps/web`, `apps/admin` and `apps/mobile-app` move together. Every change gets a decision per workspace, even if it is "no change needed".

- Each layer talks only to the layer below. **The UI calls the API, never the services**: pages and actions use `apiclient.Client` (`apps/web/internal/apiclient`, the only app package `ui/**` may import for data), whose implementation `api.Client` runs each `api.Endpoint` in-process.
- **Browser interactions go through UI server actions, never to the API.** A form post or Datastar action targets a UI action route (`action(policy, ...)`: CSRF-protected, in `config.AppRoutes` / `ui/routes`), which calls the API client and answers with HTML.
- **Sign-in flows are API endpoints too.** Sign-up, sign-in, sign-out, verification, password reset and 2FA are `api.Endpoint`s (`api.Sessions`) over an `api.Authenticator` port that `server.Authenticator` adapts from `packages/auth`.

- **Entry points.** A new page needs its handler, its route in `config.AppRoutes`, a Datastar loading indicator and translations in every locale; a new endpoint needs its route in `config.APIRoutes`.
- **Contracts.** Migrations and sqlc queries are the contract: `make generate`, then follow every consumer (repository, service, validator, both transports, the mobile app).
- **Reverse states.** Delete needs restore, disable needs enable, set needs clear.
- **Placeholders.** Replacing a template example (the welcome pages behind `config.Features.TemplateWelcome`, the dashboard's example cards, the admin Analytics page, the Infisical and 1Password stubs) deletes it in the same PR. A stub you add answers `501 Not Implemented`.

- Merged migrations are append-only; a new one takes the next number above the highest on origin/main (`make check-migrations`).

## Test boundaries (mandatory)

Place Go tests only in the boundaries below; service tests use mocked repository ports.

| Boundary | Directory (not subdirectories) | What a test does |
|---|---|---|
| service | `apps/web/internal/services`, `apps/admin/internal/services` | unit-tests the business rules, with generated mocks of the ports |
| route handler | `apps/web/internal/api`, `apps/admin/internal/api` | per route: no session → 401, other user → 403, invalid input → 400, happy path → 2xx + envelope |
| backend auth | `packages/auth` | its own suite on real Postgres: sessions, passwords, rate limits, rotation |
| local verification | `scripts/cilocal/verify` | the rules `make ci-local` and its GitHub checks enforce; standard library only |

If behaviour outside these directories matters, move the logic into a service and test it there.

Mocks are generated, never written: `//go:generate go tool mockgen -source=<file>.go -destination=mocks/<file>.go -package=mocks` next to the interfaces, `make generate`, commit the output (`make check-generated` fails on a stale mock). `mockgen` is a `tool` in the root `go.mod` so it always matches the `go.uber.org/mock` version the mocks import.

- **Two databases.** See [ADR-0001: Keep admin identities in a separate database](docs/decisions/0001-separate-admin-database.md). The admin database (`ADMIN_DATABASE_URL`) holds a second `packages/auth` instance (admins: `goose_auth`, cookie prefix `admin`) and `admin_audit_log` (`goose_admin`). The app database (`DATABASE_URL`) holds the users it administers, reached through `auth.UserAdmin` (packages/auth owns those tables, ban rules and session revocation) and read-only `adminrepo.Stats`.
- **Isolation is enforced.** `apps/web/**` never imports `apps/admin` or `adminrepo`; `apps/admin/**` never imports `apps/web` (copy patterns, not code, so either app can be deleted); admin transports never import `packages/auth` either: the admin API declares its ports (`api.Authenticator`) and `server` adapts auth to them. `make lint-layering` proves every rule both ways.
- **Every mutation fails closed** through `services.mutate`: intent row, change, outcome row. Never route an admin mutation through the best-effort auth events.

## Deploying

The platform runs on Railway: environments are declared in [deploy/platform.yaml](deploy/platform.yaml); the release rules are in [docs/RELEASES.md](docs/RELEASES.md).

- **Do not create, change or delete Railway resources unless the developer explicitly asks**: it creates billed resources in their account. Infrastructure comes from [deploy/platform.yaml](deploy/platform.yaml) through `make railway-setup` / `make railway-plan` / `make railway-apply` (`ARGS=--json`; `make railway-doctor` prints each fix), never from the dashboard. Never hand-edit Railway or `deploy/.railway/railway.go`.
- **Relay `nextSteps` verbatim.** They are what only a person can do. Never invent a sender address, a token or a secret, and never print, log or paste a secret value.
- **Hand-set variables.** Never set a Railway variable by hand without listing it in `unmanaged_variables` or as `manual` in `per_environment`: the next apply deletes it (`make deploy-vars` must pass).

## Environments: staging is always current

- Staging follows main; hourly catch-up dispatches only when main is attested and staging is behind.
- **Production may lag staging, never lead it.** Production only ever runs a commit that staging has already run and passed its readiness check on. No hotfixes straight to production, no production deploys of branches, and never a production commit that staging has not run.
- **A failed staging deploy, or an unattested `main` that staging refuses, is the top priority.** After a merge, check its deploy once with `make pr-merge ARGS="--check-deploy <squash sha>"` (one read, not a polling loop); "Post-merge report" also comments on the merged PR when Deploy staging fails on `main`. If it failed, fix it, or attest and dispatch `main` ([github-prs](.claude/skills/github-prs/SKILL.md), "After the merge"), before merging anything else. Never leave staging behind `main`.
- **Production ships only as a GitHub release** ([docs/RELEASES.md](docs/RELEASES.md)): publishing a `vX.Y.Z` release starts "Deploy production", whose gate proves staging ran that commit, still runs it or a later `main` commit and is healthy, and that the publisher is in `PRODUCTION_RELEASERS`. An agent publishes or dispatches one only when the developer explicitly says so.

## Branches and releases

Target feature PRs at main and follow the local-ci skill before merging.

## Pull requests

- Conventional commit titles in plain language: `fix(api): PATCH /users no longer drops the image`.
- Body: the problem in a sentence or two, then the fix. UI changes need before/after images; motion needs a short video.
- Follow the repo PR skill: the [github-prs](.claude/skills/github-prs/SKILL.md) skill.
- Open it from [.github/pull_request_template.md](.github/pull_request_template.md), ready (not draft), then run what it needs and `make ci-local RAN="<what you ran>"` on its pushed head; it fills "Local verification". A new push or rebase needs a new attestation.
- Merge with `make pr-merge PR="<number>..."` only. When babysitting, verify each finding against the source, fix real ones, and dismiss false positives with a reason.

<!-- gg:init:start -->
Go Fast Stack is a Go and Datastar application template with web, admin and mobile clients.
- Get local database URLs from `make env` in the target checkout; each worktree has its own Postgres port.
- Rebuild Tailwind output with `make css`; `make generate` skips both apps’ compiled stylesheets.
- Include `BACKUP_ADMIN=1` in `make db-backup` to back up both databases; the default omits admin data.
- Select staging with `make railway-up PLATFORM_ENV=staging`; `RAILWAY_ENV` selects Railway’s own API environment instead.
<!-- gg:init:end -->
