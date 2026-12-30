---
name: migrate-from-heroku-to-blitz
description: Move a Heroku app (code from GitHub, config vars, Postgres or Redis, custom domain) to blitz.cloud in the EU. Use when the person wants to leave Heroku, asks for a Heroku alternative in Europe, or has a Procfile app and a Heroku Postgres database to move. Needs the blitz MCP server.
---

# Move a Heroku app to blitz.cloud

Heroku is a trademark of its owner. This skill is not made or endorsed by Heroku.

## Before you start

1. The `blitz` MCP tools must be connected ([blitz MCP server](https://mcp.blitz.cloud/mcp), sign in through the browser). Call `account_status` first and finish what it lists as missing, including the account address (ask the person for the name, `address_check`, then `address_claim`).
2. Anything that needs their Heroku login, the person does themselves, in the Heroku dashboard or command line tool. Do not ask them to paste Heroku tokens into the chat. Secret values from the old host go into `env_set` and nowhere else.
3. Ask what must keep working at the same moment: custom domain, database, scheduled jobs, workers. Compare against the limits below before you start, and tell them what will not carry over.

## What carries over and what does not

| Heroku | On blitz.cloud |
|---|---|
| Git-push deploy from GitHub | Yes: `apps_deploy_github`, pushes to the branch deploy by themselves |
| Buildpack app without a Dockerfile | A fixed recipe for common stacks, otherwise a written Dockerfile. Buildpacks themselves are not used |
| Procfile web line | Read only for Python repositories (becomes the start command). For other stacks set `startCommand` or use a Dockerfile |
| Procfile worker line | A background worker: `apps_update` `worker: true`. Free plan runs one at a time |
| Release phase | A command before each new version: `apps_parts_set` with `releaseCommand`. Prisma projects get their migrations applied by themselves. Django: put migrate into the start command |
| Config vars | `env_set`, one at a time (64 per app). The dashboard takes a pasted block of names and values |
| Heroku Postgres | `dbs_create` postgresql, dump upload, `dbs_connect` sets DATABASE_URL |
| Heroku Redis | `dbs_create` redis (Valkey 8). Data import covers PostgreSQL and MariaDB only, so a Redis cache starts empty |
| Heroku Scheduler | Not available. Run the schedule inside a worker |
| Add-ons (logging, search, queues) | No one-to-one swap. Name each one to the person and decide together |
| Review apps and pipelines | None |
| One-off dynos (Heroku's run feature) | `apps_run`: one command, 60 seconds, no terminal, 64 KB of output |

## Steps

1. Inventory. Ask the person to look up the app's details, add-ons and running processes in Heroku and tell you the dyno types, add-ons and Procfile lines (names only). Write down what will not carry over.
2. Code. Deploy the repository with `apps_deploy_github` (see the deploy-github-repo-to-blitz skill). The app must read its port from PORT, as on Heroku.
3. Config vars. The person exports the app's config vars from Heroku. You set each name with `env_set` (names and values from the person's own paste). Do not echo values back. Restart once at the end with `apps_restart` (asks first).
4. Database. Ask the person to take a new Heroku Postgres backup and download the file. Then:
   1. `dbs_create` with engine postgresql and a name. Wait until `dbs_list` shows it online.
   2. `dbs_import_start` with the database, the file name and the exact size in bytes. It returns an upload link valid for 3 hours. The person sends the file to that link from the machine that has it, as the raw request body of an HTTP PUT (not a form); tell them how to do that on their computer, using only the link from the answer, and check that the upload succeeded. The file never passes through the chat.
   3. `dbs_import_finish` with the database and the upload value. Repeat until it says done. The database must be empty (or the person chooses to replace tables, which keeps an undo copy). The dump must come from PostgreSQL 17 or older. If it is refused, the message says why.
   4. `dbs_connect` database and app. This restarts the app.
5. Check. `apps_get`, `logs_tail`, `dbs_tables` (see that the tables arrived). Ask the person to click through the app.
6. Domain (Pro or a Pro app only). `domains_own_add` returns a TXT record and a CNAME for the person to set at their DNS host; `domains_own_check` checks it (new records can take minutes to hours); `domains_own_connect` attaches it to the app. Apex domains need CNAME flattening or ALIAS at the DNS host, otherwise connect www and forward the bare domain. Lower the TTL a day before the switch if the person can.
7. Keep Heroku running until traffic has moved. Only then should the person delete the Heroku app. You never do that for them.

## If it goes wrong

- Build fails: `apps_diagnose`, then `builds_get`.
- Starts then crashes: `logs_tail` with previous output, then `apps_get` for the stage.
- Dump refused: read the refusal text. Wrong format or non-empty database are the usual causes.
- Needs a paid feature (custom domain, an always-on app): explain it, call `checkout_pro_app` or `checkout_plan` for the link and let the person pay on that page.
- A moved app is on Pro or Business and wants help: the company moves one app and one database for free for those plans; the person writes to hallo@blitzworks.io from their account address. Check the [switching page](https://blitz.cloud/switch-provider/) before you say it, since offers change.

## Checklist

- [ ] Add-ons, Scheduler and review apps named to the person as not carried over
- [ ] Config vars set, none echoed
- [ ] Dump loaded, tables checked
- [ ] Domain verified, old host still running
- [ ] Person told what sleeps on the free plan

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
