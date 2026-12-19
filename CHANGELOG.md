# CSK Hub changelog

User-visible changes, newest first, in the style of [Keep a Changelog](https://keepachangelog.com/).
Each release is headed `## vX.Y.Z — YYYY-MM-DD`; the release workflow copies that section into the
GitHub Release. See "Releasing" in [deploy/README.md](deploy/README.md#releasing).

## Unreleased

### For administrators

- **Utantill access control.** Admins can enable the new Utantill access control claim group on an
  OIDC client. It releases `https://chalmerssangkor.se/claims/utantill-roles` with `utantill-admin`
  for active Hub Admins, so Utantill can grant editing through Hub instead of its bootstrap editor
  email.

## v0.3.1 — 2026-12-19

A health endpoint and the shared migrate command, so csk-infra treats Hub like every other CSK app.
Nothing changes for members or administrators.

### For deployers

- **A health endpoint.** `GET /api/health` answers 200 with `{"status":"ok","version":…}` once the
  database answers, and 503 before. The API image's healthcheck uses it instead of `/api/auth/ok`.
- **`bun run db:migrate`** runs migrations in the API image, the same command as every CSK app.
  `bun cli.js migrate --yes` still works, so existing stacks need no change.

## v0.3.0 — 2026-12-19

Hub's VAPID key pair is now an ordinary runtime secret: the browser reads the public key from the
API, so the web image no longer has it built in. Nothing changes for members or administrators.

### For deployers

- Releasing now uses the organization's shared workflows, and every step also runs from a laptop
  when GitHub Actions can't: see "Without GitHub Actions" in deploy/README.md.
- The web image no longer has the VAPID public key built in: the browser reads it from the API
  (`GET /api/v1/account/push-subscriptions/public-key`). Changing the stack's VAPID key pair no
  longer needs a new release, and staging can have a pair of its own. The `VAPID_PUBLIC_KEY`
  repository variable, the `VITE_VAPID_PUBLIC_KEY` build argument and the Vercel environment
  variable of that name are no longer used and can be deleted once this release is deployed.
  Nothing changes for members: keeping the same key pair keeps existing subscriptions.

## v0.2.0 — 2026-12-19

Releases now deploy themselves: to staging at once, and to production through a reviewed pull
request in csk-infra. Nothing changes for members or administrators.

### For deployers

- Publishing a GitHub Release asks csk-infra to deploy it. A release candidate or beta
  (`v0.3.0-rc.1`) goes to staging only; a release (`v0.3.0`) goes to staging and opens a
  production deployment PR, which deploys when merged. Staging only ever moves forward.
- The production PR says whether migrations changed since the previous release, not since its
  release candidate.

## v0.1.1 — 2026-12-18

A security update for self-hosting Hub next to other apps on the same domain.

### Before upgrading

- Everyone is signed out once and signs in again.

### Security

- Over HTTPS, Hub's sign-in cookies are now `__Host-` cookies, so another site under the same
  parent domain cannot set or overwrite them. Everyone is signed out once after the upgrade.

## v0.1.0 — 2026-12-18

The first organised beta of CSK Hub, and the first release published as images for self-hosting.
Members can follow News, Events and the rehearsal schedule, message each other and manage their
profile. Administrators manage the organisation, groups, Events and the apps that sign in through
Hub.

### Before upgrading

- **New hosting layout.** Hub now runs as two images, `csk-hub-api` and `csk-hub-web`, with
  PostgreSQL, Redis and a one-shot migration job. See the stack in `deploy/compose.yml`.
- **Configuration.** The web image has the VAPID public key built in, so the stack's
  `VAPID_PUBLIC_KEY` must match the repository variable the release was built with. The API
  connects as a data-only role: set `POSTGRES_APP_PASSWORD` as well as `POSTGRES_PASSWORD`.
- **New environment.** Run `bun cli.js org bootstrap` and `bun cli.js admin bootstrap` once in
  the api container to create the organisation and the first administrator.

### For members

- Read, search and page through the News feed. Unread Posts and Messages are marked in the
  navigation, the inbox and the home page.
- See upcoming Events and the rehearsal schedule, and respond to Events.
- Send Messages in conversations that update live, with notifications and older messages loaded
  in place.
- Edit your profile, choose the theme and the quick-access bar on phones, and get a warning
  before leaving a form with unsaved changes.

### For administrators

- Manage the organisation, groups, memberships and appointments on dedicated Admin pages.
- Create and edit Events and the rehearsal schedule. Draft, publish and unpublish Posts for a
  group and its chosen audience, edited together.
- Register the apps that sign in through Hub (OpenID Connect) and choose which login claims each
  receives, including Bookie, Utantill and Klokkylen access.
