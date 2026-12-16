---
type: Plan
title: Water Meter Production System
description: Build plan for turning the meter-reader prototype into a production system with a Rust sensor agent, a Topcoat backend, and TimescaleDB.
tags:
  - plan
  - water-meter
  - rtlamr
  - rust
  - topcoat
  - timescaledb
  - deployment
status: stable
generated:
  by: omp-agent/glm-5.3
  at: "2026-12-13T00:00:00-08:00"
verified:
  by: human:geoff
  at: "2026-12-13T00:00:00-08:00"
---

# Water Meter Production System

This plan turns the [meter-reader prototype](#prototype-context) into a production
system. It has three components: a sensor agent, a backend service, and a
TimescaleDB database. The plan is the build order for the application.

## Goals

- Read a Neptune MACH 10 R900i meter with an RTL-SDR dongle on a Raspberry Pi.
- Send each reading to a backend REST API with bearer authentication.
- Store readings in TimescaleDB on a separate host.
- Show consumption charts and meter status in a web UI.

## Non-goals

- Multi-tenant support or user accounts. One household, one meter.
- Neptune hardware. Reception stays passive RF with rtlamr.
- A mobile app or mobile-specific UI. The dashboard is reactive and works at
  small screen sizes, but no phone-specific surfaces are built.

## Decisions

| # | Decision | Why |
| --- | --- | --- |
| D1 | One repo, one Cargo workspace, three crates | One toolchain, one task file, shared types between agent and API. |
| D2 | Rust for the sensor agent | Matches the backend. The agent spawns `rtl_tcp` and `rtlamr` as child processes and parses their JSON. Rust needs no SDR libraries. |
| D3 | TimescaleDB in Docker on the database host | Runs on Postgres 17, so other relational data can share the instance. One compose file covers database and backend. |
| D4 | Static ARM binary plus systemd on the Pi | No Docker runtime on the Pi. `cross` builds an `aarch64-unknown-linux-musl` binary. |
| D5 | Bearer token on the ingest API, open UI on the LAN | The agent sends a hard-coded token. The UI renders server-side from the database, so the browser makes no API calls and needs no token. The API binds only to the home LAN. |
| D6 | Toasty ORM over `tokio-postgres` for relational access | One model layer for meters and readings. Raw SQL through `toasty::sql::query`/`statement` covers TimescaleDB specifics: `create_hypertable`, `time_bucket`, window functions. |
| D7 | Migrations run at backend startup | The backend applies `migrations/*.sql` in order and tracks them in a `schema_migrations` table. No separate migrate step in the deploy path. |
| D8 | Topcoat `tailwind` feature from day one | The `ui` components depend on it. `topcoat ui init` writes `styles.css` with the theme; Tailwind responsive prefixes (`sm:`, `lg:`) give the dashboard small-screen layouts with no extra framework. |

## Architecture

```mermaid
flowchart LR
    subgraph pi [Raspberry Pi, home subnet]
        sdr[RTL-SDR dongle]
        rtltcp[rtl_tcp]
        rtlamr[rtlamr -msgtype=r900]
        agent[meter-agent]
        sdr --- rtltcp
        rtltcp --- rtlamr
        rtlamr -- "NDJSON stdout" --> agent
    end
    subgraph server [Database host, Docker compose]
        api[meter-api, Topcoat]
        db[(TimescaleDB)]
        api --- db
    end
    agent -- "POST /api/v1/readings
    Bearer token" --> api
    browser[Browser on LAN] -- "GET /" --> api
    api -- "server-side queries" --> db
```

The agent owns the radio chain on the Pi. It spawns `rtl_tcp` and `rtlamr`,
restarts them if they exit, and parses their NDJSON output. The API writes to
the database and renders the UI. The browser only talks to page routes.

## Repository layout

New repo at `~/Projects/water-meter`, distinct from the prototype.

```
water-meter/
├── Cargo.toml              # workspace: agent, api, common
├── Makefile.toml           # cargo-make tasks (see Tasks)
├── mise.toml               # rust, cargo-make, hk, cross, topcoat-cli
├── hk.pkl                  # pre-commit: fmt, clippy, tests
├── rust-toolchain.toml
├── docker-compose.yaml     # dev: TimescaleDB only
├── deploy/
│   ├── compose.prod.yaml   # database host: TimescaleDB + meter-api
│   ├── Dockerfile          # multi-stage build for meter-api
│   ├── meter-agent.service # systemd unit for the Pi
│   └── meter-agent.env     # EnvironmentFile template
├── migrations/             # 001_meters.sql, 002_readings.sql, ...
├── crates/
│   ├── common/             # Reading payload, config types
│   ├── agent/              # meter-agent binary
│   └── api/                # meter-api binary (Topcoat)
│       ├── build.rs        # tailwind BuildConfig
│       ├── styles.css      # topcoat ui theme
│       ├── components.toml # ui component registry
│       ├── src/components/ # topcoat ui + topcoat-graph components
│       └── src/
│           ├── main.rs     # module_router!().build()
│           ├── app.rs      # dashboard page, root layout
│           ├── api.rs      # /api: auth layer, ingest, health
│           ├── db.rs       # toasty Db, migrations, raw-SQL queries
│           └── queries.rs  # usage rollups for charts
```

The sensor knowledge for this project lives in the `knowledgebase` repo, not
inside `water-meter`. The plan and the R900/rtlamr concepts are already there;
see the [prototype context](#prototype-context) section.

## Database

### Schema

`migrations/001_meters.sql`:

```sql
CREATE TABLE IF NOT EXISTS meters (
    id      serial PRIMARY KEY,
    miu_id  bigint NOT NULL UNIQUE,   -- R900 endpoint ID
    name    text NOT NULL,
    units   text NOT NULL DEFAULT 'gal',
    consumption_divisor numeric NOT NULL DEFAULT 10  -- raw units per gallon
);
```

`migrations/002_readings.sql`:

```sql
CREATE TABLE IF NOT EXISTS readings (
    time        timestamptz NOT NULL,
    meter_id    integer NOT NULL REFERENCES meters(id),
    consumption bigint NOT NULL,  -- cumulative register, raw units
    flags       jsonb NOT NULL,    -- {"no_use":..,"backflow":..,"leak":..,"leak_now":..}
    raw         jsonb NOT NULL,    -- full rtlamr message
    PRIMARY KEY (meter_id, time)
);
SELECT create_hypertable('readings', 'time',
    chunk_time_interval => INTERVAL '1 day', if_not_exists => TRUE);
```

The meter broadcasts about every 14 s, so the table grows roughly 6,000 rows per
day. Daily chunks keep queries fast without extra machinery.

### Usage rollups

The register value is cumulative. Usage per interval is the delta between
consecutive readings. `queries.rs` computes this with one CTE:

```sql
WITH deltas AS (
    SELECT time,
           consumption - lag(consumption)
               OVER (ORDER BY time) AS delta
    FROM readings
    WHERE meter_id = $1 AND time > now() - $2::interval
)
SELECT time_bucket($3::interval, time) AS bucket,
       sum(delta) AS usage
FROM deltas
GROUP BY bucket ORDER BY bucket;
```

The same shape serves hourly rate (line chart) and daily totals (bar chart).
If the UI ever slows down, add a continuous aggregate — not in v1.

## API (`crates/api`)

Topcoat 0.12 with features `ui`, `tailwind`, and the runtime for chart
tooltips. Toasty 0.12 (`postgresql` feature) is the ORM for meters and
readings. Setup commands, run once in `crates/api`:

```sh
topcoat ui init --theme neutral
topcoat ui add card button
topcoat ui add --all --registry topcoat-graph
```

`build.rs` compiles `styles.css` through `topcoat::tailwind::BuildConfig`.
That file is both the theme and the Tailwind input, so responsive utilities
work everywhere the components render.

### Routes

| Method | Path | Auth | Returns |
| --- | --- | --- | --- |
| POST | `/api/v1/readings` | Bearer token | `201` with counts, `401` on bad token |
| GET | `/api/v1/readings` | none | latest reading as JSON — for agent self-check and UI debugging |
| GET | `/api/v1/health` | none | `"ok"` — for agent and compose healthchecks |
| GET | `/` | none (LAN) | dashboard page |


### Ingest contract

`crates/common` defines the payload. One type, shared by both binaries:

```rust
#[derive(Serialize, Deserialize)]
pub struct Reading {
    pub miu_id: u64,          // R900 endpoint ID; exceeds u32, matches meters.miu_id bigint
    pub consumption: u32,      // cumulative register, raw units
    pub no_use: u8,           // 35-day no-use day bins
    pub backflow: u8,         // 0 none, 1 low, 2 high
    pub leak: u8,             // 35-day leak day bins
    pub leak_now: u8,         // 0 none, 1 low, 2 high
    pub captured_at: Option<String>, // rtlamr "Time", RFC 3339
}
```

The ingest route accepts `Json<Vec<Reading>>` so the agent can batch when its
retry queue drains. The server writes `time` as `captured_at` when present and
`now()` otherwise. Unknown `miu_id` values get `404` with a JSON error, so a
misconfigured filter fails loudly instead of writing rows silently.

### Authentication

A `#[layer]` in `src/api.rs` wraps `/api`. It reads the `Authorization` header,
requires the `Bearer` scheme, and compares the token against
`METER_API_TOKEN` with a constant-time compare (`subtle` crate). Any mismatch
returns `401` and never reaches the handler. The token is hard-coded per
environment: dev and prod use different values, each in an env file that is
never committed.

## Sensor agent (`crates/agent`)

### Process supervision

On startup the agent spawns `rtl_tcp` and `rtlamr` as child processes:

```sh
rtlamr -msgtype=r900 -format=json -filterid=$MIU_ID -server=127.0.0.1:1234
```

If either child exits, the agent restarts it with backoff. The agent parses
`rtlamr` stdout line by line and skips lines that are not valid JSON, matching
the prototype's loader behavior.

### Shipping

- Parse each R900 message into a `Reading`.
- Keep undelivered readings in a bounded in-memory queue (cap 10,000, about
  one day of outages).
- Flush the queue as one batch POST when the API answers. Retry with jittered
  backoff on network errors and 5xx responses.
- Log every delivery failure at `warn` with the queue depth.

### Modes and configuration

- `--simulate` generates a synthetic reading every 14 s and skips all SDR
  child processes. This is the dev mode; no dongle needed.
- `--msgtype r900|r900bcd` selects the consumption encoding. The prototype
  docs record that the MACH 10 can use either. Config lives in clap args with
  env fallbacks: `METER_API_URL`, `METER_API_TOKEN`, `METER_FILTER_ID`,
  `RTLSERVER` (rtl_tcp address).

## Web UI

One dashboard page at `/`, rendered server-side from `queries.rs`.

The dashboard is reactive. It targets the desktop as the primary surface, and it
keeps working at small screen sizes: the stat cards restack, the charts keep a
readable aspect, and no element overflows or scrolls sideways. A mobile app
stays out of scope; a usable phone browser view does not.

| Element | Source | Notes |
| --- | --- | --- |
| Range selector | query param `?range=24h|7d|30d` | Rendered as three links with `Href::is_current` active state. |
| Line chart, usage per hour | delta CTE, hourly buckets | `line_chart`, `integer_ticks: true`. |
| Bar chart, usage per day | delta CTE, daily buckets | `bar_chart`, shown for ranges over 24 h. |
| Stat cards | latest reading, usage today | `card` component; latest register value converted by `consumption_divisor`. |
| Status badges | latest `flags` | Leak and backflow states map to colored badges. "Leak now" is red when non-zero. |

Layout uses Tailwind responsive prefixes (`sm:`, `md:`, `lg:`). The stat-card
row is one column on small screens and a grid from `md:` up. Charts are as wide
as their container, so they scale with the viewport.

All chart components come from the `topcoat-graph` registry. The root layout
loads the runtime script and the Tailwind stylesheet so tooltips work.

## Tasks (`Makefile.toml`)

| Task | Does |
| --- | --- |
| `dev` | `docker compose up -d`, then `topcoat dev` in `crates/api` with dev env. |
| `simulate` | Runs `meter-agent --simulate` against the dev API. Run in a second terminal. |
| `check` | `cargo fmt --all -- --check`, `cargo clippy --workspace -- -D warnings`, `cargo test --workspace`. |
| `deploy` | `deploy-backend` then `deploy-agent`. |
| `deploy-backend` | Build the API image with the prod compose, `docker save` pipe over SSH, then `docker compose up -d` on the host. |
| `deploy-agent` | `cross build --release --target aarch64-unknown-linux-musl` for `meter-agent`, scp the binary and unit file to the Pi, `systemctl restart meter-agent`. |

`hk.pkl` registers `check` on `pre-commit` plus `okf fmt --check docs/` and
`okf validate docs/` when `docs/` is staged.

`mise.toml` pins: `rust` (matches `rust-toolchain.toml`), `cargo-make`, `hk`,
`cross`, and `topcoat-cli`.

## Environments

### Development

- `docker-compose.yaml` runs TimescaleDB on `localhost:5432` with a named
  volume. That is the whole compose stack.
- `cargo make dev` starts the database, then runs the API with hot reload via
  `topcoat dev`. Migrations apply on startup.
- `cargo make simulate` feeds synthetic readings through the real ingest path.
- Dev tokens live in `.envrc` (direnv) and are gitignored.

### Production

- The database host runs `deploy/compose.prod.yaml`: TimescaleDB with a
  persistent volume, plus the `meter-api` container built from `deploy/Dockerfile`
  (multi-stage: cargo build, then a distroless runtime image). The API port is
  exposed to the LAN only; the database stays on the compose network.
- The Pi runs the static `meter-agent` binary under the `meter-agent.service`
  systemd unit. The unit sets restart and reads `/etc/meter-agent.env` for the
  token, API URL, and MIU ID.
- Deploy needs SSH keys for both hosts. Targets come from env vars
  `DEPLOY_DB_HOST` and `DEPLOY_PI_HOST`.

## Phases

### Phase 0 — Scaffold

Create the repo, workspace, tooling, and an empty Topcoat app.

1. Init the repo and workspace. The sensor knowledge lives in the
   `knowledgebase` repo; do not scaffold a KB inside `water-meter`.
2. Add `mise.toml`, `Makefile.toml`, `hk.pkl`, `rust-toolchain.toml`.
3. Create the three crates; `api` renders a placeholder page.

**Accept**: `cargo make check` passes. `topcoat dev` serves the placeholder.
`okf validate docs/` passes.

### Phase 1 — Database

Schema, migrations, dev compose.

1. Write both migrations.
2. Write the startup migration runner in `db.rs`.
3. Add TimescaleDB to `docker-compose.yaml`.

**Accept**: `docker compose up -d`, then `cargo run` for the API, creates the
hypertable. `\d readings` in `psql` shows the hypertable and chunk interval.

### Phase 2 — Ingest API

Auth layer, route, and database writes.

1. Add the `Reading` type to `common`.
2. Write the bearer layer with `subtle`.
3. Write `POST /api/v1/readings` and `GET /api/v1/health`.

**Accept**: `curl` without a token gets `401`. With the token, a batch insert
returns `201` and rows appear in `readings`. An unknown `miu_id` gets `404`.

### Phase 3 — Sensor agent

Process supervision, parsing, shipping, simulator.

1. Copy three fixture lines from the prototype's `readings.ndjson` into
   `crates/agent/tests/fixtures/`.
2. Write the NDJSON parser and unit-test it against the fixtures.
3. Write child-process supervision and the retry queue.
4. Write `--simulate` mode.

**Accept**: unit tests pass. `cargo make simulate` fills the dev database
through the real ingest route with bearer auth.

### Phase 4 — Dashboard

Charts, cards, range selection.

1. Run the `topcoat ui` setup and registry commands in `crates/api`.
2. Write `queries.rs` with the delta CTE and bucket helpers.
3. Build the page: cards, line chart, bar chart, badges, range links.
4. Check the page at narrow viewports; restack cards and tune chart sizing
   with Tailwind responsive prefixes until nothing overflows.

**Accept**: with simulated data, `/` shows a rising line, daily bars, and
correct register values. A `?range=7d` request changes both charts. Tooltips
work with the runtime loaded. The page stays usable with no horizontal scroll
at 375 px width.

### Phase 5 — Deployment

Prod compose, image build, cross build, systemd.

1. Write `deploy/Dockerfile`, `deploy/compose.prod.yaml`, and the systemd unit.
2. Write `deploy-backend` and `deploy-agent` tasks.
3. Deploy to both hosts.

**Accept**: `cargo make deploy` completes without manual steps. The agent
service is `active` on the Pi. The backend health endpoint answers on the LAN.

### Phase 6 — Live cutover

Point the agent at the real dongle.

1. Install `rtl_tcp` and `rtlamr` on the Pi. Use the rtlamr release binary.
2. Set the real MIU ID and `msgtype`. Verify consumption against a manual LCD
   read, per the prototype docs.
3. Remove `--simulate` from the unit file and redeploy the agent.

**Accept**: real readings appear in the dashboard within one minute. The
register value in the UI matches the meter LCD.

## Risks

| Risk | Mitigation |
| --- | --- |
| Consumption arrives BCD-encoded; values look wrong. | `--msgtype` flag. Phase 6 verifies against the LCD. |
| Pi is 32-bit or non-aarch64. | `cross` covers `armv7` targets too; add a target to `deploy-agent` if needed. |
| Hard-coded token leaks through a committed env file. | Env files are gitignored; the API binds to the LAN only. |
| Toasty is pre-1.0; model APIs or raw-SQL helpers shift. | Pin the toasty version in `Cargo.toml`. The raw-SQL surface is small and stable. |
| Topcoat is pre-1.0; APIs shift under upgrades. | Pin the topcoat version in `Cargo.toml`. Upgrade deliberately. |
| API outages drop readings. | Bounded retry queue in the agent holds about one day. |
| Meter register resets or rolls over. | Delta CTE clamps negative deltas to zero at the query level. |

## Prototype context

The prototype at `~/Projects/meter-reader` proved the RF chain: `rtl_tcp` plus
`rtlamr -msgtype=r900` decodes the MACH 10 R900i, and a captured NDJSON file
shows real messages from nearby meters. Its sensor knowledge — meter hardware
specs, the R900 frame layout, and the decoder references — is now ported into
this knowledge base ([rtlamr](../references/rtlamr.md),
[rtl_433](../references/rtl_433.md), [R900 passive
monitoring](../concepts/r900-passive-monitoring.md)), so nothing in the plan
depends on the prototype repo. The rest of the prototype (Python plotting CLI)
is not reused.
