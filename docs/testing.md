# Testing

## The test layer

This is a static Astro site (no SSR, no server-side app code, no backend) —
there is no integration test layer. The site itself is tested by a
**Playwright smoke suite** in `tests/`, run against a built preview (the one
unit test, for the IndexNow script, is covered under "Running tests"):

- `tests/home.spec.ts` — the home page returns 200 and renders the expected
  hero heading.
- `tests/blog-index.spec.ts` — `/blog/` lists posts in strict descending
  date order, derived from the actual frontmatter on disk (not hardcoded
  slugs), so it stays correct as new posts are added.
- `tests/blog-updated-date.spec.ts` — a post's optional `updated`
  frontmatter drives both its sitemap `<lastmod>` and its BlogPosting
  `dateModified`; posts without it fall back to the publish `date`.
- `tests/utm-forwarding.spec.ts` — UTM params on the page URL get forwarded
  onto the booking CTA links (`vitals-os.com/cal/book/discovery`) on
  `/products/shipwright/` and `/contact/`, only recognized params are
  forwarded, and hrefs are left unchanged when no UTM params are present.
- `tests/linkedin-insight-tag.spec.ts` — the LinkedIn Insight Tag on `/`
  uses the correct partner ID and not a stale/wrong one.
- `tests/ga4-tag.spec.ts` — the GA4 snippet on `/` ships inline and
  unminified with the `gtag` identifier intact, defines `window.gtag`, and
  queues its `config` command as an `arguments` object rather than an Array.
  The Array/`arguments` distinction is the whole point: the 2026-08-29
  outage (see below) shipped a `config` entry that looked present but was
  Array-valued, so an assertion that merely finds a `config` entry would
  pass on the broken code.

## Running tests

```bash
npm test
```

This runs `playwright test` (see `package.json`). Per `playwright.config.ts`,
the Playwright `webServer` config runs `npm run build && npx astro preview`
on port 4321 and waits for it to be ready before running specs against
`http://localhost:4321` — you don't need to build or start a server
yourself first. Tests run against a single `chromium` project, retries are
off, and tracing is off.

On a fresh environment (e.g. a new CI runner or a machine that's never run
Playwright before), install the browser binary first:

```bash
npx playwright install --with-deps chromium
```

The IndexNow submitter has its own unit test, which `npm test` does not run:

```bash
npm run test:indexnow
```

This runs `node scripts/indexnow.test.mjs`, which checks sitemap URL
extraction and payload building in `scripts/indexnow.mjs` with plain
`node:assert`. In CI it runs from `.github/workflows/indexnow.yml` on pushes
to `main`, not on PRs.

## The `fixtures.ts` network-stubbing convention

Every spec imports `test`/`expect` from `./fixtures` (`tests/fixtures.ts`)
instead of `@playwright/test` directly:

```ts
import { test, expect } from './fixtures';
```

`fixtures.ts` extends Playwright's base `page` fixture to stub network
requests to `fonts.googleapis.com`, `fonts.gstatic.com`, `api.fontshare.com`,
and `googletagmanager.com` — returning an empty 200 response — before any
test navigates.

**Why this matters:** CI runners have real network access (unlike some
sandboxed dev environments). The GA4 snippet in
`src/layouts/BaseLayout.astro` is unconditional — it fires on every page
load, including `localhost` — so without this stub every CI run would load
the real `gtag.js` from Google Tag Manager and report Playwright's
synthetic page loads as live traffic in GA4. The stub is the only thing
preventing that. The font stubs (`fonts.googleapis.com`,
`fonts.gstatic.com`, `api.fontshare.com`) exist to avoid unnecessary real
requests, and as a side effect make runs faster and less flaky.

**LinkedIn is a separate mechanism — not this stub.** The stub's route
pattern doesn't cover LinkedIn's domains (`snap.licdn.com`,
`px.ads.linkedin.com`) at all. What keeps the LinkedIn Insight Tag quiet in
CI is the hostname guard in `src/layouts/BaseLayout.astro` (the LinkedIn
block right after the GA4 snippet):

```js
if (window.location.hostname !== 'localhost' && window.location.hostname !== '127.0.0.1') {
  // ...set _linkedin_partner_id, inject insight.min.js
}
```

Playwright's `webServer` serves the site at `http://localhost:4321`, so
that branch never runs during a test: the `insight.min.js` loader is never
injected and no LinkedIn request is made, entirely independent of
`fixtures.ts`. (The `<noscript>` tracking pixel is still present in the
HTML — which is what `tests/linkedin-insight-tag.spec.ts` asserts against —
but a JS-enabled browser never fetches it.)

## Do not "modernise" the GA4 snippet

The GA4 block in `src/layouts/BaseLayout.astro` is Google's canonical
snippet, verbatim, on a `<script is:inline>` tag. Both of those properties
are load-bearing, and breaking either one is silent — the page still renders,
no build or type error fires, and only GA4 session counts reveal it:

- **`function gtag(){dataLayer.push(arguments);}` must keep the `arguments`
  object.** GA4's command queue identifies commands by `arguments`, so the
  tidier-looking `function gtag(...args) { dataLayer.push(args) }` pushes a
  plain Array that GA4 silently ignores.
- **`is:inline` must stay.** Without it, Astro bundles the snippet into an ES
  module, renaming `gtag` (to `a`, in the real incident) and scoping it away
  from `window`, so `window.gtag` is undefined.

PR #131 did both at once and took analytics dark on every BaseLayout page
from 2026-08-29 until it was caught a month later. `tests/ga4-tag.spec.ts` is
the regression guard; it runs against the built preview, so it catches the
bundling failure mode and not just the source text.

Because `is:inline` scripts are not type-checked, the snippet needs no
`declare global { interface Window { dataLayer } }` block — `astro check` is
clean without it. If a lint rule ever demands the type, declare it in
a new `src/env.d.ts` (none exists today) rather than editing the snippet body.

**If you add a new page or a new tracking/analytics pixel:** import from
`./fixtures`, not `@playwright/test`, so this stubbing applies
automatically. If you add a new third-party domain that fires on page load
(another analytics vendor, another font CDN), add it to the route pattern
in `tests/fixtures.ts` rather than letting it leak through to the real
network in CI. That applies to GA4-style trackers that fire on `localhost`;
a tracker gated behind a hostname guard like LinkedIn's is already handled
at the `BaseLayout.astro` level and needs no `fixtures.ts` entry.

## CI wiring

`.github/workflows/ci.yml` runs on every PR into `main`, in a single
`build-lint-test` job. The relevant steps, in order:

1. **Remove broken google-chrome apt source** (`Remove broken google-chrome
   apt source (known GH Actions runner issue)`) — some GitHub Actions
   runners ship a broken `dl.google.com` apt source that breaks
   `apt-get`/Playwright's Chromium install; this step deletes those source
   list entries before installing anything. This is a workaround for a
   known runner issue, not something specific to this repo's code.
2. **Install Playwright chromium** (`npx playwright install --with-deps
   chromium`) — installs the Chromium binary and its OS-level dependencies.
3. **Playwright smoke** (`npm test`) — runs the full suite described above.

These three steps run after `npm run build` and `npm run check` (astro
check) in the same job, so a build or type error fails fast before the
browser install/test steps even run.
