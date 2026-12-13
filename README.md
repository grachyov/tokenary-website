# tokenary website

The static website for [tokenary.io](https://tokenary.io), hosted on Cloudflare
Workers Static Assets.

## Development

Use a Node.js version supported by the pinned Cloudflare CLI (`cf`), such as
Node 24.22 or a later 24.x release. Run these commands to install dependencies
and start the Worker locally.

```sh
npm ci
npm run dev
```

Run the route smoke tests in another terminal.

```sh
npm run smoke -- http://127.0.0.1:8787
```

`cloudflare.config.ts` defines the Worker, its domain, and the `ASSETS` binding.
`cf` uses Wrangler to bundle the JavaScript Worker. `wrangler.config.ts` points
the bundler at the repository root, so add new project files to `.assetsignore`
to keep them out of the public site.

- `npm run build` writes the Worker and assets to `.cloudflare/output/v1/`.
- `npm run check` builds and validates a deployment without uploading it.
- `npm run types` regenerates `.cloudflare/types/index.d.ts` without a build.
- `npm run startup` profiles Worker startup locally.

## Crawler and agent discovery

The homepage includes a canonical URL, English language declaration, description,
and JSON-LD limited to facts already visible on the page. `/llms.txt` provides a
concise public overview of Big Wallet as Tokenary's successor. `/robots.txt`
allows all crawlers, including AI training crawlers, and advertises `/sitemap.xml`,
which lists only the canonical homepage. These static resources are served
identically to browsers and crawlers. `llms.txt` is supplementary guidance, not a
guarantee of indexing or AI citations.

The homepage and `/index.html` advertise `/llms.txt` with an HTTP `Link` header
using `rel="describedby"`. Its App Store metadata links point directly to raw
source files. The blank and extension utility pages include `noindex` in their
HTML templates, covering their direct URLs and all aliases without blocking
crawling or changing app behavior. The marketing homepage remains indexable.

When Big Wallet's App Store metadata changes, manually review the overview against
the [English name and subtitle](https://github.com/lil-org/big-wallet/blob/main/app-store-connect/localizations/app-info/en-US.strings),
[English description](https://github.com/lil-org/big-wallet/blob/main/app-store-connect/localizations/version/en-US.strings),
and [live App Store listing](https://apps.apple.com/app/id6478607925). Confirm the
platforms, compatible wallet connections, networks, Keychain wording, and linked
support destination. Attribute current capabilities to Big Wallet; avoid adding
prices, ratings, versions, unsupported features, or security guarantees. Keep
homepage structured data consistent with its visible content, then rerun the
smoke checks and deployment dry run.

At deployment, verify the edge-served `robots.txt` matches the repository file.
Cloudflare can supply or augment robots responses independently of the Worker.
If conflicting controls are enabled, turn off managed robots restrictions and
set Search, Agent, and Training crawler policies to **Allow (do not block)**.
Also check individual AI crawler Block or Charge rules. Preserve unrelated
security settings. See Cloudflare's [managed robots documentation](https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/)
and [AI crawler policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/).

## Deployment

Sign in with `npx cf auth login` or set `CLOUDFLARE_API_TOKEN` in the environment.
Keep the token out of configuration files and version control.

```sh
npm run check
npm run preview
npm run smoke -- https://migration-tokenary-io.lil-org.workers.dev
npm run deploy
npm run smoke -- https://tokenary.io --production
```

During DNS propagation, set `SMOKE_RESOLVE_IP` to test a known Cloudflare edge
address while keeping the request host and TLS server name unchanged.

```sh
SMOKE_RESOLVE_IP="$(dig +short @1.1.1.1 tokenary.io A | head -n1)" \
  npm run smoke -- https://tokenary.io --production
```

`npm run preview` uploads a version under the `migration` alias without moving
production traffic. `npm run deploy` deploys to the `tokenary.io` custom domain.

In [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/),
set **Settings > Build > Deploy command** to `npm run deploy` for `main`.
Leave the build command empty because `cf deploy` builds the project. Keep
non-production branch builds disabled. Retain `wrangler.jsonc` for the existing
deploy command until Workers Builds has successfully deployed with `cf`, then
remove it.

## Routing

Static files are served directly by Workers Static Assets. `src/worker.js`
preserves the former Amplify aliases and redirects:

- The Apple association path, `/t-app-configuration`, `/privacy`, `/blank/*`,
  and `/extension/*` serve their corresponding repository assets.
- `/support/*`, `/twitter/*`, `/macos/*`, `/get/*`, `/github/*`, and
  `/guide-ios/*` preserve the existing external redirects and query strings.
  `/x` remains an exact-only redirect.
- Unknown extensionless paths gain a trailing slash; remaining unknown paths
  return the homepage body with status `404`.

A zone-level Cloudflare redirect rule sends HTTP and `www` requests directly to
the canonical HTTPS apex. A configuration rule disables automatic Real User
Monitoring script injection for these hostnames so Cloudflare serves the tracked
HTML bytes unchanged.

## Rollback

Before removing the previous origin, remove the canonical redirect rule, detach
the Worker custom domain, and restore the captured apex and `www` CloudFront
records in Cloudflare. If DNS delegation itself must be rolled back, restore the
captured Porkbun nameservers first and restore the previous DS record only after
Porkbun is authoritative again.

After Amplify has been deleted, choose a known good version from Cloudflare's
deployment history. Replace `<VERSION_ID>` with its ID to restore all traffic to
that version.

```sh
npx cf workers deployments list
npx cf workers deployments create --strategy percentage \
  --versions '[{"version_id":"<VERSION_ID>","percentage":100}]'
```
