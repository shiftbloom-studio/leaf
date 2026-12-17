# CLAUDE.md

## What this is

leaf is a pastebin on one Cloudflare Worker: server-side syntax highlighting (highlight.js), anonymous pastes with short lifetimes, token holders get longer retention and an API. Hosted publicly at leaf.shiftbloom.studio, MIT, self-hostable.

## Stack

TypeScript, esbuild bundle, Cloudflare Workers + R2 (paste text and highlighted HTML) + D1 (metadata, hashed tokens, anon usage) + rate limiting bindings + hourly Cron + Turnstile. Vitest. Node 26 (`engines >=26`, `.node-version`).

## Layout

- `src/index.ts` routing, API, Turnstile check, cron cleanup; `src/highlight.ts` server-side highlighting; `src/html.ts` pages; `src/util.ts` pure helpers.
- `src/detect-client.ts` language detector built separately for the browser (`npm run build:client` writes `src/generated/detect.txt`, served as `/assets/detect.js`); `src/client.ts` browser script.
- `src/brand.ts`, `bloom.ts`, `assets.ts`, `legal.ts`, `posthog.ts`, `og.png` (bundled as bytes).
- `migrations/` D1 (`0001_init.sql`, `0002_anon_usage.sql`); `test/` Vitest.

## Commands

```sh
npm install
cp .dev.vars.example .dev.vars
npx wrangler d1 migrations apply leaf-db --local
npm run dev            # build:client + wrangler dev
npm run typecheck      # build:client + tsc
npm test               # vitest
npm run check          # build:client, tsc, vitest, esbuild bundle to dist/
npm run db:migrate     # remote
npm run deploy
```

CI (PRs): `npm ci --ignore-scripts`, typecheck, test, build, `wrangler deploy --dry-run`.

## Deploy

Production uses Workers Builds (no GitHub-held token): build command `npm run check`; the deploy command writes the D1 id from a build variable into a copy of `wrangler.jsonc` and runs `wrangler deploy --keep-vars`, so dashboard vars (imprint, Turnstile) survive. `wrangler.jsonc` holds only placeholders. Never commit real IDs, tokens or operator details.

## Conventions

- Conventional Commits (history uses them; CONTRIBUTING asks for short imperative subjects), squash merge, English, Node 26.
- Run `npm run check` before a PR. New behaviour gets a test in `test/`.
- Schema changes: new numbered file in `migrations/`; never edit an applied migration.
- UI follows brand book v2 (see README "Design"); no dark mode.
- No account IDs, tokens or personal domains in code or config; use placeholders.

## Gotchas

- `src/generated/detect.txt` is build output: run `build:client` (done by dev/typecheck/check) before anything that imports it.
- `workers_dev` and `preview_urls` are off on purpose (they bypass the zone WAF).
- Burn-after-read pastes ask before consuming so link previews cannot use them up.
- Raw text is served `text/plain` with `nosniff` and a sandboxing CSP; keep it that way.
- Named tokens (`leaf_…`) are created by an admin tool (field) or by hand SQL; only SHA-256 hashes are stored.
- Rate-limit bindings and the Turnstile secret are needed for a safe public instance.
