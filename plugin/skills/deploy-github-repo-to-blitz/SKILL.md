---
name: deploy-github-repo-to-blitz
description: Put a GitHub repository online on blitz.cloud (EU hosting, free plan) and return its live address. Use when the person says deploy, host or put online this repo, wants a bot, API or web app from GitHub running, asks for EU or free hosting for a GitHub project, or when a deploy to blitz.cloud failed and needs diagnosing. Needs the blitz MCP server.
---

# Deploy a GitHub repository to blitz.cloud

Uses the `blitz` MCP tools. No Dockerfile is needed for common stacks (Node.js, Next.js, Nuxt, Astro, Vite, Bun, Flask, FastAPI, Django, Streamlit, Gradio, PHP and Laravel 9+, Go, Spring Boot, Quarkus, static sites). Anything else gets a Dockerfile written for it and tested by a real build; a Dockerfile in the repository is used as it is.

## Before you start

1. If the `blitz` tools are missing, ask the person to connect the [blitz MCP server](https://mcp.blitz.cloud/mcp) as a remote HTTP server in their assistant and to sign in. The [setup guide](https://blitz.cloud/docs/ai-assistants/) shows how for each assistant. Signing in is a browser step. Never ask for or invent an API key.
2. Call `account_status` first. It says which account you act for, its plan, and every step still missing (confirmed email, account address, GitHub for private repositories), each with the tool or link for it.
3. Account address missing: ask the person for the name they want, check it with `address_check`, and claim it with `address_claim` only after they chose. Never pick it for them. The address is public and can be renamed once every 14 days.

## Steps

1. Is the repository private? Call `github_status` with `repo`. If it is not reachable, call `github_connect` and give the person the link exactly as returned; they connect GitHub in the browser. Then call `github_status` again. Public repositories need no connection (but then pushes do not redeploy by themselves).
2. Monorepo or several Dockerfiles: `apps_branches` and `apps_dockerfiles` list them. Pass `folder`, `branch` or `dockerfile` to the deploy.
3. Ask for the app name and the address label if the person has not given them (`address_check` with `forApp: true` checks a label). Then call `apps_deploy_github` with `repo` (owner/name), `name`, `address` and, when needed, `branch`, `folder`, `dockerfile`, `startCommand`, `env`. It answers at once while the build runs for several minutes.
4. Secrets and settings: `env_set` (one name and value per call, 64 at most, values up to 4096 characters). Never write secrets into files or the repository. A new value takes effect on the next start; `apps_restart` (asks first) applies it now.
5. Database: `dbs_create` (engine postgresql, mariadb or redis), then `dbs_connect` with the database and the app. That gives the app its DATABASE_URL and restarts it. An app has one database and a database serves one app.
6. Follow the build: `builds_list`, then `builds_get` for the log. When it is done, `apps_get` shows status and address. Read the app's own output with `logs_tail` (add previous output after a crash).
7. Report the live address, the build result and the last log lines. Say once what happens when nobody visits (free apps sleep after 30 minutes).
8. Later pushes to the branch deploy by themselves when GitHub is connected. Turn that off with `apps_update` `deployOnPush: false` and use `builds_start` to deploy on request.

## Bots and workers

A bot or worker has no web page. Deploy it, then `apps_update` with `worker: true` (this asks first, because the address goes away). On the free plan one worker runs at a time and stops after 24 hours without account activity. A Pro app keeps one app running; `checkout_pro_app` returns the payment link. Hand that link on as it comes. Nothing is bought until the person pays on that page.

## When the build or start fails

1. `apps_diagnose` returns the stage (build, start, release), what went wrong in plain words and numbered steps. Relay them.
2. A step that changes the app: `apps_fix_step` with its index (asks first). A step that changes code: tell the person what to change in the repository; do not edit it unless they asked.
3. Port problems: the app must listen on `PORT` (usually 8080) or the Dockerfile's EXPOSE port. Change it with `apps_update` `port`.
4. A new version that does not answer on its port within ten minutes is rolled back by itself. `apps_versions` and `apps_rollback` (asks first) put an earlier version back; the database and settings stay as they are.

## Checklist before you say done

- [ ] `apps_get` shows the app running and the address answers
- [ ] Secrets are in `env_set`, not in the repository
- [ ] A database is connected if the app needs one
- [ ] The person knows what sleeping means for their app, and what a Pro app would change
- [ ] Nothing was deleted, restarted or paid without their yes

## Limits you must respect (checked against the code on 2026-12-02)

Say these to the person before you promise anything. Do not work around them.

- There is no built-in cron or scheduler. A schedule has to run inside a background worker (APScheduler, node-cron, Laravel schedule:work).
- No GPUs. No wildcard custom domains (one name at a time). No preview environment per pull request.
- Free apps sleep after 30 minutes without a visit and wake only when a person opens them in a browser. Calls from other services, API clients, uptime monitors and bots polling over HTTP do not wake them. Anything that must answer around the clock needs a Pro app, or Pro with the app kept awake (`apps_update` `keepAwake`).
- Free plan: one background worker or bot at a time, stopped after 24 hours without a sign-in, deploy or dashboard visit. Pro and Pro apps keep them running.
- A domain bought elsewhere is served only with Pro or a Pro app (`domains_own_add` can register it before paying). Mail ports 587 and 465 are closed on the free plan.
- Databases have no public address. On Pro and Business a PostgreSQL database can be opened to the person's own computer through their private network (`dbs_private_access`). Not on the free plan.
- MongoDB is not offered. PostgreSQL 17, MariaDB 11.4 and Redis (served by Valkey 8) are. No pgvector, no PostGIS.
- There is no public REST API. The MCP server and the blitz command line tool are the interface.
- Environment variables reach the app when it starts and take effect on the next start.
- Never quote a price from memory. Call `plans_list` or `usage_get` and read it from there.
- Never pay or charge anything. `checkout_*` tools only return a link the person opens and pays on.
- Restart, pause, delete, removing a variable, putting a version back and moving an address ask the person first. Do not pass `confirm: true` unless the person said yes in this conversation.
- Each key or connected app can make 120 calls a minute, 20 of them changes.
