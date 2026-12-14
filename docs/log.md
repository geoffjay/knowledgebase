# Knowledge Base Update Log

## 2026-12-13
* **Plan**: Added [Water Meter Production System](plans/water-meter-production.md) — the build plan for turning the meter-reader prototype into a three-component production system (Rust sensor agent on a Pi, Topcoat backend with bearer-auth ingest, TimescaleDB host). Settled decisions: single cargo workspace, Rust agent, Docker TimescaleDB, static ARM binary with systemd, bearer token on ingest with LAN-open UI.
* **Concepts/References (ported)**: Ported the sensor knowledge from the meter-reader prototype (`~/Projects/meter-reader/docs/knowledgebase/`) into this knowledge base, so future planning and research reference it internally: [MACH 10 R900i](concepts/mach-10-r900i.md), [R900 Passive Monitoring via RTL-SDR](concepts/r900-passive-monitoring.md), [mobile data collector](concepts/mobile-data-collector.md), [rtlamr](references/rtlamr.md), [rtl_433](references/rtl_433.md). The prototype KB is superseded for these entries.
