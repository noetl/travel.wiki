# Deployment

How the travel SPA gets to production at
https://travel.mestumre.dev.

The SPA is a Vite-built static bundle served from Cloudflare
Pages. It talks to the NoETL gateway on a separate origin
(`https://gateway.mestumre.dev`). The gateway and the NoETL
server run on GKE.

## The pieces

| Surface | Hosting | Source |
|---|---|---|
| SPA static bundle | Cloudflare Pages | [`dist/`](https://github.com/noetl/travel/tree/main) (Vite build output) |
| Container image (alt. for self-host) | Docker / OCI | [`Dockerfile`](https://github.com/noetl/travel/blob/main/Dockerfile) + [`nginx.conf`](https://github.com/noetl/travel/blob/main/nginx.conf) |
| Cloudflare Workers / Pages config | Cloudflare | [`wrangler.toml`](https://github.com/noetl/travel/blob/main/wrangler.toml) |
| Cloudflare Pages workflow | GitHub Actions | [`.github/workflows/cloudflare-pages.yml`](https://github.com/noetl/travel/blob/main/.github/workflows/cloudflare-pages.yml) |
| Build script | Local / CI | [`scripts/build_container.sh`](https://github.com/noetl/travel/blob/main/scripts/build_container.sh) |

## Build

The SPA build runs Vite with TypeScript and produces a static
bundle:

```bash
npm ci
npm run contracts       # regenerate src/contracts/widgets.ts from JSON schemas
npm run type-check      # tsc --noEmit
npm run build           # tsc --noEmit && vite build
```

The output lands in `dist/`. The package's `build:cf` script
runs the full sequence in one command for Cloudflare Pages.

### Build-time environment

The SPA reads these `VITE_*` env vars at build time. The full
list is in
[`.env.example`](https://github.com/noetl/travel/blob/main/.env.example).

| Var | What |
|---|---|
| `VITE_NOETL_API_BASE_URL` | Direct NoETL API base, used only in guest mode (local dev). |
| `VITE_GATEWAY_BASE_URL` | Production gateway URL (e.g. `https://gateway.mestumre.dev`). |
| `VITE_ALLOW_GUEST` | Allows an unauthenticated visitor to use the demo. **The public demo now builds with this `true`** so `mestumre.dev` is usable without a login; it is set on the `travel` Pages project and in the workflow. Set `false` for a login-only deployment. |
| `VITE_AUTH0_DOMAIN` | Auth0 tenant (e.g. `mestumre-development.us.auth0.com`). |
| `VITE_AUTH0_CLIENT_ID` | Auth0 SPA client ID (public value). |
| `VITE_GOOGLE_MAPS_KEY` | Restricted Google Maps embed key fetched by CI from GSM secret `maps-java-script-api` through WIF. |

None of these are secrets. The Auth0 domain and client ID are
public; the Google Maps key is restricted by referrer; the
gateway URL is intentionally a public endpoint.

## Cloudflare Pages deployment

The travel SPA deploys through the keyed GitHub Actions workflow
`.github/workflows/cloudflare-pages.yml`. Pull requests run the full
build/test/smoke sequence and upload `dist/`; pushes to `main` deploy
that artifact to the Cloudflare Pages project `travel` with Wrangler.

Production deploys must go through that workflow. Do not run a local
Wrangler deploy for production: the workflow fetches the restricted
Google Maps browser key from Google Secret Manager (`maps-java-script-api`)
through Workload Identity Federation before building. A keyless local
bundle will load the shell but break map and photo surfaces.

Wrangler still picks up `wrangler.toml` in the workflow. The `main`
branch is the production deployment; other branches map to preview URLs.

### ⚠ The keyless-bundle race, and how to check for it

The Pages project has historically also had a **native Cloudflare Git
integration** that auto-builds on push. That build has no access to the Actions
job environment, so it produces a **keyless bundle** — and it *races* the keyed
Actions deploy for the production alias. When the keyless build won, the shell
loaded fine and every map and photo surface silently broke: the SPA appends the
restricted key to Google photo URLs at `<img>` time via `withMapsKey()`, so with
no key in the bundle the URL goes out unkeyed, Google returns 403, and
`PhotoStrip` falls back to "No photo available".

Nothing errors. The only way to tell is to look at the served bundle:

```bash
BUNDLE=$(curl -s https://mestumre.dev/ | grep -oE '/assets/index-[A-Za-z0-9_-]+\.js' | head -1)
curl -s "https://mestumre.dev$BUNDLE" | grep -c 'AIza'      # must be > 0
curl -s "https://mestumre.dev$BUNDLE" | grep -c 'ALLOW_GUEST'
```

A `0` on the first command means a keyless build is being served — the Actions
deploy lost the race, or did not run. Tracked as
[ai-meta#177](https://github.com/noetl/ai-meta/issues/177); the durable fix is
to disable the native Git integration so only the keyed workflow deploys.

Note the emitted photo URL is keyless **by design**: a keyed URL would be
scrubbed to `[REDACTED]` at the response boundary and fail the `place_card`
`uri` contract, so the browser — not the playbook — supplies the key.

Cloudflare Pages sits behind Cloudflare DNS for
`travel.mestumre.dev`. Access protection (Cloudflare Access)
can be added in front; the gateway-session model works equally
well with or without it.

## Container deployment (alternative)

For self-hosting or container-based platforms, the SPA also
builds as a Docker image with nginx serving the bundle:

```bash
TAG="$(date -u +%Y%m%d-%H%M%S)" ./scripts/build_container.sh
```

The build script:

1. Runs `npm ci && npm run build` inside a build stage.
2. Copies `dist/` into an nginx-alpine image.
3. Tags the result with the date-stamp.

The container exposes nginx on port 80; `nginx.conf` declares
the SPA's history-API fallback so `/route/anything` falls back
to `/index.html`.

## Where the gateway and NoETL run

The SPA's *backend* is on a separate cluster:

- **Gateway:** GKE deployment in the `gateway` namespace,
  fronted by a Cloudflare Tunnel (`cloudflare/noetl-gke-gateway-tunnel`).
- **NoETL server + worker pool:** GKE deployment in the
  `noetl` namespace, exposed only inside the cluster.
- **Postgres:** Cloud SQL with PgBouncer in the `postgres`
  namespace.

  ⚠ NATS used to sit between the server and the worker pool and is
  **gone** — the event bus is EHDB end-to-end and there is no `nats`
  namespace on the prod cluster. Verified 2026-08-23.

For the deploy mechanism on the backend side, see the
[GKE Helm install](https://github.com/noetl/ops/wiki/automation-gcp-gke)
page on the ops wiki.

## DNS and Auth0

The production setup:

- `mestumre.dev` (apex) → the travel demo. The apex serves the same
  Pages deployment as `travel.mestumre.dev`; both resolve to the identical
  bundle.
- `travel.mestumre.dev` → Cloudflare Pages (SPA).
- `gateway.mestumre.dev` → Cloudflare Tunnel → GKE gateway
  service.
- `noetl.mestumre.dev` → the NoETL console, gated by **Cloudflare Access** in
  front of Auth0. Access is the outer gate; the app still runs its own Auth0
  session behind it.
- Auth0 application: `Allowed Callback URLs`,
  `Allowed Logout URLs`, `Allowed Web Origins`, and
  `Allowed Origins (CORS)` include **every origin the SPA is served from** —
  `https://travel.mestumre.dev` **and the apex `https://mestumre.dev`**, plus
  `https://noetl.mestumre.dev` for the console. A missing apex entry surfaces
  as a callback rejection on a login that works fine from the subdomain.
- Auth0 application's `application_type` is `Single Page
  Application` (no client secret used in the browser flow; the
  gateway has the client secret server-side).

When forking, replace `mestumre.dev` everywhere with your
domain and update the Auth0 application URLs to match.

## Local development

```bash
cp .env.example .env.local
# edit .env.local with your local NoETL / gateway URLs
npm install
npm run dev
```

Set `VITE_ALLOW_GUEST=true` in `.env.local` to skip Auth0
during local iteration. The SPA will hit a local NoETL at the
`VITE_NOETL_API_BASE_URL` you configured.

For a quick local NoETL, follow the
[kind install path](https://github.com/noetl/ops/blob/main/automation/development/noetl.yaml).

## Validation before shipping

Required checks (all passing in CI):

```bash
npm test             # vitest unit suite
npm run smoke:widgets # widget envelope round-trip harness
npm run type-check    # tsc --noEmit
npm run lint          # tsc --noEmit (same; redundant alias)
npm run build         # full build
```

The CI workflow under
[`.github/workflows/`](https://github.com/noetl/travel/tree/main/.github/workflows)
gates merges on these.

## Related

- [Architecture](architecture) — what's running where.
- [Auth and session](auth-and-session) — Auth0 + gateway
  session.
- [GKE Helm install](https://github.com/noetl/ops/wiki/automation-gcp-gke)
  — the backend cluster.
- In-repo: [`docs/deployment/travel-subdomain.md`](https://github.com/noetl/travel/blob/main/docs/deployment/travel-subdomain.md)
  — Cloudflare Pages setup runbook.
