# Plan: marketing-site-node-26

Repo: app-vitals/marketing-site

## Goal

CI, the IndexNow workflow, local development and the Vercel build all run on Node 26.

## Technical design

| Pin | From | To |
|---|---|---|
| `.github/workflows/ci.yml` `node-version` | 24 | 26 |
| `.github/workflows/indexnow.yml` `node-version` | 20 (end-of-life) | 26 |
| `.nvmrc` | 24 | 26 |
| `package.json` `engines.node` | 24.x | 26.x |

- `package-lock.json` records the root `engines.node`, so refresh it in the same PR. No dependency version changes.
- `engines.node` overrides the Node version in Vercel project settings, and Vercel supports 26.x
  (https://vercel.com/docs/functions/runtimes/node-js/node-js-versions).
- The four pins move together so that CI tests the version production builds with.
- The site is a static Astro build with no SSR, so Node affects only build and tooling.

Checked while planning, on Node 26.15.1 with `engines.node` set to `26.x`: `npm ci`, `npm run build`,
`npm run check` (0 errors) and `npm run test:indexnow` passed. The Playwright smoke suite was not run.

## Tasks

| Task | Title | Depends on | Blocks | HITL |
|---|---|---|---|---|
| marketing-site-node-26-1.1 | build: move all Node pins to 26 | — | — | |

## Dependency Map

```
[START]
  └─ marketing-site-node-26-1.1: build: move all Node pins to 26 (no deps)
```

## Breaking Change Safety

No published interface changes. Safe to deploy standalone: yes. Rollback is a revert of the one PR.

The IndexNow workflow runs only on push to `main`, so PR CI does not exercise it.
