---
name: migrate-from-vercel-to-blitz
description: Move a Vercel project (Next.js, Vite, Astro, Nuxt, an API) to blitz.cloud in the EU as a long-running Node.js or static app. Use when the person wants to leave Vercel, needs a database and a background process next to the app, or wants EU hosting. Checks first whether the project depends on Vercel-only features. Needs the blitz MCP server.
---

# Move a Vercel project to blitz.cloud

Vercel is a trademark of its owner. This skill is not made or endorsed by Vercel.

## Before you start

1. The `blitz` MCP tools must be connected (https://mcp.blitz.cloud/mcp, sign in through the browser). Call `account_status` first and finish what it lists as missing, including the account address (ask the person for the name, `address_check`, then `address_claim`).
2. The person runs any command that needs their Vercel login on their own machine. Do not ask them to paste Vercel tokens into the chat. Secret values from the old host go into `env_set` and nowhere else.
3. Ask what must keep working at the same moment: custom domain, database, scheduled jobs, workers. Compare against the limits below before you start, and tell them what will not carry over.

## Decide first: does it fit?

blitz.cloud runs containers, not functions. A Next.js app runs as a Node server (`next start`, or the standalone output). Stop and tell the person plainly if the project depends on any of these:

- Edge runtime, Edge middleware that needs the edge, Vercel KV, Blob or Edge Config
- Vercel Cron (no scheduler here; a worker can hold the schedule)
- Preview deployments per branch (none here)
- A global CDN in front of the pages (servers are in the EU only; the free address goes through Cloudflare, see https://blitz.cloud/eu-data/)
- ISR with a cache that must survive restarts (plan as if the cache is lost on every restart)

Static exports (Vite, Astro static, Next.js export) and ordinary Node APIs move without trouble.

## Steps

1. Look at the repository: `package.json` scripts, `next.config.*` (is `output: "standalone"` set?), `vercel.json` (crons, rewrites, regions), the environment variables the person lists (names only).
2. Deploy from GitHub: see deploy-github-repo-to-blitz. Next.js, Nuxt, Astro, Vite and Node recipes exist; custom `distDir` and Bun-managed Next.js are declined and a Dockerfile gets written. A pure static site is served as static.
3. Build-time variables. `NEXT_PUBLIC_*` and `VITE_*` are baked into the bundle at build time. After the first build, ask the person to open the pages and check those values arrived. If one is missing, tell them and decide together where it should come from.
4. Runtime variables: `env_set` each (names and values from the person). Do not echo values.
5. Database from a Vercel Marketplace partner (Neon, Supabase, Upstash): the person dumps it from there (`pg_dump -Fc --no-owner`, version 17 or older). Then `dbs_create`, `dbs_import_start` with the exact byte size, the person sends the file to the returned upload link with `curl --fail -T 'app.dump' 'UPLOAD_URL'`, `dbs_import_finish`, `dbs_connect`. Extensions beyond the contrib set (pgvector, PostGIS) are not available: check `CREATE EXTENSION` lines in the dump first.
6. Domain (Pro or a Pro app): `domains_own_add`, `domains_own_check`, `domains_own_connect`. Keep Vercel serving the domain until the new app is verified.
7. Check `apps_get`, `logs_tail`, then ask the person to open the real pages. Next.js memory use has not been measured by us: watch `apps_memory` over the first day and `apps_resize` (asks first, limited by the plan) if it runs out.

## If it goes wrong

- Build fails (often a type check): `apps_diagnose`, `builds_get`.
- Starts then dies with out of memory: `apps_memory`, then `apps_resize` or a larger plan via `checkout_plan` (link only).
- Image optimisation or server actions behave differently: say what you see in `logs_tail`; do not promise parity with Vercel.

## Checklist

- [ ] Vercel-only features named to the person before the move
- [ ] Build-time variables checked on the live pages
- [ ] Database dump loaded and tables checked
- [ ] Domain verified, Vercel still serving
- [ ] Free plan sleep explained

## Limits you must respect (checked against the code on 2026-12-02)

Say these to the person before you promise anything. Do not work around them.

- There is no built-in cron or scheduler. A schedule has to run inside a background worker (APScheduler, node-cron, Laravel schedule:work).
- No GPUs. No wildcard custom domains (one name at a time). No preview environment per pull request.
- Free apps sleep after 30 minutes without a visit and wake only when a person opens them in a browser. Webhooks, API clients, uptime monitors and bots polling over HTTP do not wake them. Anything that must answer around the clock needs a Pro app, or Pro with the app kept awake (`apps_update` `keepAwake`).
- Free plan: one background worker or bot at a time, stopped after 24 hours without a sign-in, deploy or dashboard visit. Pro and Pro apps keep them running.
- A domain bought elsewhere needs Pro or a Pro app. Mail ports 587 and 465 are closed on the free plan.
- Databases have no public address. On Pro and Business a PostgreSQL database can be opened to the person's own computer through their private network (`dbs_private_access`). Not on the free plan.
- MongoDB is not offered. PostgreSQL 17, MariaDB 11.4 and Redis (served by Valkey 8) are. No pgvector, no PostGIS.
- There is no public REST API. The MCP server and the `blitz` command are the interface.
- Environment variables reach the app when it starts and take effect on the next start.
- Never quote a price from memory. Call `plans_list` or `usage_get` and read it from there.
- Never pay or charge anything. `checkout_*` tools only return a link the person opens and pays on.
- Restart, pause, delete, removing a variable, putting a version back and moving an address ask the person first. Do not pass `confirm: true` unless the person said yes in this conversation.
- Each key or connected app can make 120 calls a minute, 20 of them changes.
