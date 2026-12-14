---
type: Concept
title: Neptune R900 Mobile Data Collector
description: Vehicle-mounted device that collects water-meter readings from R900 endpoints for Automatic Meter Reading (AMR).
resource: docs/reference/PS-MOBILE-DATA-COLLECTOR-23-0098991-04-23.pdf
tags:
  - device
  - data-collector
  - neptune
  - r900
  - amr
  - mobile
status: stable
generated:
  by: omp-agent/glm-5.3
  at: "2026-08-17T00:00:00-07:00"
verified:
  by: human:geoff
  at: "2026-12-13T00:00:00-08:00"
---

# Neptune R900 Mobile Data Collector

A rugged, portable device mounted in a vehicle that performs **Automatic Meter
Reading (AMR)** by collecting readings from Neptune R900 endpoints (such as the
[MACH 10 R900i](mach-10-r900i.md)) as the vehicle drives a route. It is part of
the Neptune R900 System and is compatible with all generations of R900 endpoints.

## Connectivity

- Connects to a mobile computing host over **Bluetooth or USB**.
- Pairs with the Neptune reading app on a phone/tablet; readings feed into
  **Neptune 360** (the head-end system).

## Mobile computing host requirements

Recommended for optimal performance:

- **Android** OS versions 11–13 (recommended manufacturers: Samsung, Google,
  Motorola).
- **Apple iOS** versions 13–16 (iPhone and iPad).

Neptune 360 (head-end system):

- Google Chrome and Microsoft Edge web browsers.
- Microsoft Edge for optimal rendering with touch-screen monitors.

## Physical specifications

- **Dimensions:** 11" W × 3.15" H × 11" L (excluding handle).
- **Weight:** ~5 lbs — small enough to fit in any vehicle.

## Electrical specifications

- **Power consumption:** < 1A.
- **Power supply:** 12V DC via vehicle power-source adapter.

## Environmental conditions

- **Operating temperature:** -4°F to +122°F (-20°C to +50°C).
- **Storage temperature:** -40°F to +185°F (-40°C to +85°C).
- **Operating humidity:** 5 to 95% non-condensing relative humidity.

## Source

Neptune product sheet `PS-MOBILE-DATA-COLLECTOR` (23-009899 MOBILE DATA
COLLECTOR 04.23). The PDF lives in the meter-reader prototype at
`~/Projects/meter-reader/docs/reference/`.
