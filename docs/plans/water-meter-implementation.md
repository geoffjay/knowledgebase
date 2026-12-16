---
type: Plan
title: Water Meter Implementation Plan
description: Issue-level decomposition of the Water Meter Production System plan into epics, issues, dependencies, and milestones for execution in the meturr repo.
tags:
  - plan
  - water-meter
  - implementation
  - epics
status: draft
generated:
  by: omp-agent/glm-5.3
  at: "2026-12-15T00:00:00-08:00"
---

# Water Meter Implementation Plan

This plan decomposes the [Water Meter Production System](water-meter-production.md)
build plan into issues that a tracker can assign and execute. Read the source plan
first. It holds the architecture, the decisions, and the acceptance details that
this document only references.

## Scope

- The execution repo is `~/Projects/meturr`. The source plan names
  `~/Projects/water-meter`; this plan supersedes that path.
- Sensor knowledge stays in this knowledge base. The meturr repo gets no KB of
  its own.
- One household, one meter. The non-goals of the source plan apply here too.

## Structure

- **Epic** — a parent issue that groups related work. IDs run `E1` through `E8`.
- **Issue** — one unit of work with an acceptance check. IDs use an epic prefix:
  `SC` scaffold, `DB` data layer, `IN` ingest API, `AG` sensor agent, `UI`
  dashboard, `BD` backend deployment, `AD` agent deployment, `CO` live cutover.
- **Milestone** — a phase that collects epics into a deployable step. `M0`
  through `M6` match the phases of the source plan.

An issue is done when its acceptance check holds. Start an issue only when every
issue in its **Depends on** column is done. Epics close when all of their issues
close. A milestone closes when all of its epics close and its exit criteria hold.

## Milestones

| Milestone | Epics | Exit criteria |
| --- | --- | --- |
| M0 Scaffold | E1 | `cargo make check` passes. `topcoat dev` serves the placeholder page. |
| M1 Database | E2 | API startup creates the hypertable. `\d readings` in `psql` shows the chunk interval. |
| M2 Ingest API | E3 | `curl` proves the ingest contract: `401` without a token, `201` with rows written, `404` for an unknown `miu_id`. |
| M3 Sensor agent | E4 | `cargo make simulate` fills the dev database through the real ingest route with bearer auth. |
| M4 Dashboard | E5 | With simulated data, `/` shows charts and cards. The page stays usable at 375 px width. |
| M5 Deployment | E6, E7 | `cargo make deploy` completes without manual steps. The agent service is `active` on the Pi. The backend health endpoint answers on the LAN. |
| M6 Live cutover | E8 | Real readings appear in the dashboard within one minute. The register value in the UI matches the meter LCD. |

```mermaid
flowchart LR
    M0[M0 Scaffold] --> M1[M1 Database]
    M1 --> M2[M2 Ingest API]
    M2 --> M3[M3 Sensor agent]
    M1 --> M4[M4 Dashboard]
    M3 -.->|UI-5 verifies with simulated data| M4
    M3 --> M5[M5 Deployment]
    M4 --> M5
    M5 --> M6[M6 Live cutover]
```

M3 and M4 run as parallel tracks after M2. They meet at M5, because the deployed
image and the deployed agent must both be complete.

## M0 — Scaffold

### Epic E1 — Scaffold

Create the repo, the workspace, and the tooling. The `api` crate renders a
placeholder page.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| SC-1 | Init the meturr repo and the Cargo workspace. Create crates `common`, `agent`, and `api`. The `api` crate renders a placeholder page at `/`. | — | `cargo build --workspace` passes. The placeholder route answers `200`. |
| SC-2 | Add the tooling. `mise.toml` pins rust, cargo-make, hk, cross, and topcoat-cli. Add `rust-toolchain.toml`, `Makefile.toml` with `dev`, `check`, and deploy task stubs, and `hk.pkl` with the pre-commit gates. | SC-1 | `cargo make check` passes: fmt, clippy with `-D warnings`, and tests. |

## M1 — Database

### Epic E2 — Data layer

Schema, migrations, and the dev database.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| DB-1 | Write `migrations/001_meters.sql` and `002_readings.sql` per the source plan schema. Call `create_hypertable` on `readings` with daily chunks. | SC-1 | Both migrations apply cleanly to an empty TimescaleDB. |
| DB-2 | Write the startup migration runner in `db.rs`. Apply `migrations/*.sql` in order. Track applied files in a `schema_migrations` table. | DB-1 | A restart applies no migration twice. A new migration file applies on the next restart. |
| DB-3 | Add TimescaleDB to `docker-compose.yaml` for dev. Port `5432`, named volume, credentials from env. Wire the `dev` task to start it before the API. | SC-2, DB-2 | `docker compose up -d`, then the API, creates the hypertable. `\d readings` shows it. |

## M2 — Ingest API

### Epic E3 — Ingest API

Auth layer, routes, and database writes.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| IN-1 | Define the `Reading` payload in `crates/common` per the ingest contract of the source plan. | SC-1 | A unit test round-trips the rtlamr JSON shape through the type. |
| IN-2 | Add the Toasty model layer for `meters` and `readings` over `tokio-postgres`. Use `toasty::sql` for TimescaleDB specifics. Pin the toasty version. | DB-2, IN-1 | The models read and write the migrated tables. |
| IN-3 | Write the bearer auth layer as a `#[layer]` on `/api`. Require the `Bearer` scheme. Compare against `METER_API_TOKEN` with a constant-time compare (`subtle`). | SC-1 | A request with a missing or wrong token gets `401` and never reaches the handler. |
| IN-4 | Write `POST /api/v1/readings`. Accept `Json<Vec<Reading>>`. Write `time` from `captured_at`, else `now()`. Return `201` with counts. Return `404` with a JSON error for an unknown `miu_id`. | IN-2, IN-3 | `curl` proves the full contract from the milestone exit criteria. |
| IN-5 | Write `GET /api/v1/health` and `GET /api/v1/readings`. Health returns `"ok"`. The readings route returns the latest reading as JSON. | IN-2 | Both routes answer. The latest reading matches the last insert. |

## M3 — Sensor agent

### Epic E4 — Sensor agent

Process supervision, parsing, shipping, and the simulator.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| AG-1 | Copy three fixture lines from the prototype's `readings.ndjson` into `crates/agent/tests/fixtures/`. | SC-1 | The fixtures are committed. No runtime code reads the prototype repo. |
| AG-2 | Write the NDJSON parser. Parse each rtlamr line into a `Reading`. Skip lines that are not valid JSON. | AG-1, IN-1 | Unit tests pass against the fixtures. |
| AG-3 | Write the config layer with clap. Env fallbacks: `METER_API_URL`, `METER_API_TOKEN`, `METER_FILTER_ID`, `RTLSERVER`. Add `--msgtype r900\|r900bcd` and `--simulate` flags. | SC-1 | Args and env override each other in the documented order. Missing required config fails with a clear error. |
| AG-4 | Write child-process supervision. Spawn `rtl_tcp` and `rtlamr` as children. Restart either child on exit with backoff. | AG-2, AG-3 | Killing either child process restarts it. The agent keeps running. |
| AG-5 | Write the shipping queue. Bounded in-memory queue, cap 10,000. Flush as one batch POST. Retry with jittered backoff on network errors and `5xx`. Log every failure at `warn` with the queue depth. | AG-2, AG-3, IN-4 | Stop the dev API, let readings queue, restart it. The queued readings drain in one batch. |
| AG-6 | Write `--simulate` mode. Generate a synthetic reading every 14 s. Skip all SDR child processes. Add the `simulate` task to `Makefile.toml`. | AG-5, DB-3 | `cargo make simulate` fills the dev database through the real ingest route with bearer auth. |

## M4 — Dashboard

### Epic E5 — Dashboard

Charts, cards, range selection, and the responsive pass. This track starts
after M1 and does not block on M3, except for the final verification.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| UI-1 | Run the Topcoat UI setup in `crates/api`. Init the neutral theme. Add `card` and `button`. Add all `topcoat-graph` components. Wire `build.rs` to the tailwind `BuildConfig`. | SC-1 | `styles.css` and the component registry build. `topcoat dev` hot-reloads. |
| UI-2 | Write `queries.rs`. Delta CTE with `lag` over ordered time. `time_bucket` helpers for hour and day. Clamp negative deltas to zero for register rollover. | DB-2 | Seeded rows return hourly and daily usage. A rollover yields zero, not a negative spike. |
| UI-3 | Build the stat cards and status badges. Latest register value converted by `consumption_divisor`. Usage today. Leak and backflow badges from the latest flags. | UI-1, UI-2 | Cards and badges match the latest reading row. |
| UI-4 | Build the charts and the range selector. Line chart for hourly usage. Bar chart for daily usage on ranges over 24 h. `?range=24h\|7d\|30d` links with `Href::is_current`. Load the runtime script for tooltips. | UI-1, UI-2 | A `?range=7d` request changes both charts. Tooltips work. |
| UI-5 | Do the responsive layout pass. Restack the card row with `sm:`, `md:`, `lg:` prefixes. Charts scale to their container. Verify with simulated data. | UI-3, UI-4, AG-6 | At 375 px width nothing overflows or scrolls sideways. Simulated data shows a rising line, daily bars, and correct register values. |

## M5 — Deployment

### Epic E6 — Backend deployment

Prod image, prod compose, and the backend deploy task.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| BD-1 | Write `deploy/Dockerfile`. Multi-stage cargo build, then a distroless runtime image for `meter-api`. | UI-5, SC-2 | The image builds and the container answers `/api/v1/health` on the compose network. |
| BD-2 | Write `deploy/compose.prod.yaml`. TimescaleDB with a persistent volume plus the `meter-api` container. The API port is exposed to the LAN only. The database stays on the compose network. | BD-1 | `docker compose -f compose.prod.yaml` brings up both services. |
| BD-3 | Write the `deploy-backend` task. Build the image, `docker save` piped over SSH, then `compose up -d` on the host. Target from `DEPLOY_DB_HOST`. | BD-2, SC-2 | The task deploys without manual steps. The health endpoint answers on the LAN. |

### Epic E7 — Agent deployment

Cross build, systemd unit, and the agent deploy task.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| AD-1 | Add the cross build for `meter-agent`. Target `aarch64-unknown-linux-musl`, release profile. | AG-6 | `file` reports a static aarch64 binary. It runs on the Pi. |
| AD-2 | Write the systemd unit. `meter-agent.service` with restart policy. `EnvironmentFile` at `/etc/meter-agent/env`. Ship `deploy/meter-agent.env` as the template. | AD-1 | `systemd-analyze verify` passes on the unit. |
| AD-3 | Write the `deploy-agent` task. SCP the binary and unit file to the Pi, then `systemctl restart meter-agent`. Target from `DEPLOY_PI_HOST`. | AD-2, SC-2 | The task deploys without manual steps. The service reaches `active`. |
| AD-4 | Run the first production deploy of both hosts. Deploy the backend and the agent with `--simulate` still enabled on the agent unit. | BD-3, AD-3 | The agent service is `active` on the Pi. The backend health endpoint answers on the LAN. |

## M6 — Live cutover

### Epic E8 — Live cutover

Point the agent at the real dongle and prove the numbers.

| ID | Issue | Depends on | Acceptance |
| --- | --- | --- | --- |
| CO-1 | Install the radio tools on the Pi. `rtl_tcp` and the rtlamr release binary. | AD-4 | Both binaries run on the Pi. `rtl_tcp` sees the dongle. |
| CO-2 | Configure the real meter. Set the real MIU ID and `msgtype` in the agent env. Verify decoded consumption against a manual LCD read, per the prototype docs. | CO-1 | The decoded register value matches the meter LCD. |
| CO-3 | Cut the unit over to live RF. Remove `--simulate` from the unit file. Redeploy the agent. | CO-2, AD-3 | The unit runs without `--simulate`. The `rtlamr` child is up. |
| CO-4 | Verify live data end to end. | CO-3 | Real readings appear in the dashboard within one minute. The register value in the UI matches the meter LCD. |

## Tracking conventions

- Keep the IDs when porting to a tracker. Map each epic to a parent issue and
  each issue to a child. Dependencies become blocked-by links, one per entry in
  the **Depends on** column.
- Each issue carries its acceptance check into the tracker as the definition of
  done.
- Milestones M0 through M6 map to tracker milestones in the same order. The
  two tracks in M5 (E6 and E7) can proceed in parallel.

## Tracker

The tracker is the GitHub project
[Meturr](https://github.com/users/geoffjay/projects/7) over the
[meturr repo](https://github.com/geoffjay/meturr). Ported on 2026-12-16:

- Epics E1–E8 are issues #37–#44, labeled `epic`, with each child issue attached
  as a sub-issue.
- Issues SC-1 through CO-4 are #5–#36, in ID order. Each carries its acceptance
  check as the definition of done.
- Dependencies are `blocked by` links between the issues, one per entry in the
  **Depends on** columns, plus epic-level links between E1–E8.
- Milestones M0–M6 are repo milestones 1–7 in the same order. The `M0`–`M6`
  labels mirror them on every issue.
- Linear is not used for this project. GitHub is the single tracker.
