---
name: migrate-from-render-to-blitz
description: Move a Render service (web service, background worker, Postgres, environment variables, custom domain) to blitz.cloud in the EU. Use when the person wants to leave Render, hit the 15 minute sleep or the expiring free database on Render, or asks for a Render alternative in Europe. Needs the blitz MCP server.
---

# Move a Render service to blitz.cloud

Render is a trademark of its owner. This skill is not made or endorsed by Render.

## Before you start

1. The `blitz` MCP tools must be connected ([blitz MCP server](https://mcp.blitz.cloud/mcp), sign in through the browser). Call `account_status` first and finish what it lists as missing, including the account address (ask the person for the name, `address_check`, then `address_claim`).
2. Anything that needs their Render login, the person does themselves. Do not ask them to paste Render tokens into the chat. Secret values from the old host go into `env_set` and nowhere else.
3. Ask what must keep working at the same moment: custom domain, database, scheduled jobs, workers. Compare against the limits below before you start, and tell them what will not carry over.

## What carries over and what does not

| Render | On blitz.cloud |
|---|---|
| Web service from GitHub | `apps_deploy_github`. Free apps sleep after 30 minutes (Render free: 15 minutes) |
| Docker image service | `apps_deploy_image` (a private image needs a saved registry login, `registry_logins`) |
| Background worker | A background worker, no address, never sleeps. Free plan: one at a time |
| Cron job | Not available. Run the schedule inside a worker |
| Persistent disk | Up to 6 kept folders per app (`apps_keep_files`, `apps_update` `keepFolder`). Copied every night on Pro, not backed up on free |
| Environment group | Variables per app only, with `env_set` |
| Postgres | `dbs_create` postgresql 17, dump upload, no public port |
| Key Value | `dbs_create` redis (Valkey 8), starts empty (no data import for Redis) |
| Preview environments | None |
| Blueprint file | Not read. Treat it as a checklist, then rebuild each service by hand |

## Steps

1. Read the Render blueprint file in the repository, or ask the person to list their services. For each: type, start command, variables (names), disk path, plan. Write down what will not carry over.
2. Deploy each service. Web service or worker from GitHub: see the deploy-github-repo-to-blitz skill. Workers: `apps_update` `worker: true` (asks first). Render's start command goes into `startCommand` if the stack's recipe would not guess it.
3. Variables: the person pastes them to you; `env_set` each. Do not echo values. Environment groups shared by several services must be set on each app.
4. Disk: find the mount path in the blueprint file or the Render dashboard, then `apps_update` `keepFolder` (restarts the app). To move existing files, the person archives the disk and you use `files_upload_start` / `files_upload_finish` (owner of the account only).
5. Postgres: ask the person to export the database themselves in PostgreSQL's custom dump format, without ownership, using version 17 tools or older. The old connection string stays with them. Then `dbs_create`, `dbs_import_start` (exact byte size), the person sends the file to the returned upload link as the raw request body of an HTTP PUT (not a form; tell them how to do that on their computer, using only the link from the answer, and check that the upload succeeded), `dbs_import_finish`, `dbs_connect`. The database must be empty.
6. Check with `apps_get`, `logs_tail`, `dbs_tables`.
7. Domain: Pro or a Pro app. `domains_own_add`, DNS records at the person's DNS host, `domains_own_check`, `domains_own_connect`.
8. Leave Render running until traffic moved. The person deletes it, not you.

## If it goes wrong

Same order as always: `apps_diagnose`, `builds_get`, `logs_tail`. A service that needs a cron job, a second worker on the free plan or a custom domain on the free plan needs Pro or a Pro app: say so, then `checkout_pro_app` or `checkout_plan` and let the person pay on the page.

## Checklist

- [ ] Every service in the blueprint mapped, or named as not carried over (cron, previews)
- [ ] Variables set on each app
- [ ] Disk path kept, files moved if needed
- [ ] Dump loaded and tables checked
- [ ] Person told how sleep differs from what they had

## Limits you must respect (checked against the code on 2026-12-02)

Say these to the person before you promise anything. Do not work around them.

- There is no built-in cron or scheduler. A schedule has to run inside a background worker (APScheduler, node-cron, Laravel's scheduler).
- No GPUs. No wildcard custom domains (one name at a time). No preview environment per pull request.
- Free apps sleep after 30 minutes without a visit and wake only when a person opens them in a browser. Calls from other services, API clients, uptime monitors and bots polling over HTTP do not wake them. Anything that must answer around the clock needs a Pro app, or Pro with the app kept awake (`apps_update` `keepAwake`).
- Free plan: one background worker or bot at a time, stopped after 24 hours without a sign-in, deploy or dashboard visit. Pro and Pro apps keep them running.
- A domain bought elsewhere is served only with Pro or a Pro app (`domains_own_add` can add it before paying). Mail ports 587 and 465 are closed on the free plan.
- Databases have no public address. On Pro and Business a PostgreSQL database can be opened to the person's own computer through their private network (`dbs_private_access`). Not on the free plan.
- MongoDB is not offered. PostgreSQL 17, MariaDB 11.4 and Redis (served by Valkey 8) are. No pgvector, no PostGIS.
- There is no public REST API. The MCP server and the blitz command line tool are the interface.
- Environment variables reach the app when it starts and take effect on the next start.
- Never quote a price from memory. Call `plans_list` or `usage_get` and read it from there.
- Never pay or charge anything. `checkout_*` tools only return a link the person opens and pays on.
- Restart, pause, delete, removing a variable, putting a version back and moving an address ask the person first. Do not pass `confirm: true` unless the person said yes in this conversation.
- Each key or connected app can make 120 calls a minute, 20 of them changes.
