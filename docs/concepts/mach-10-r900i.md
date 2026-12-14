---
type: Concept
title: Neptune MACH 10 R900i
description: All-in-one ultrasonic water meter with an integrated R900 System endpoint — the metering device read by this project.
resource: docs/reference/PS-MACH-10-R900i-21-006448-12-21.pdf
tags:
  - device
  - meter
  - endpoint
  - neptune
  - r900
status: stable
generated:
  by: omp-agent/glm-5.3
  at: "2026-08-17T00:00:00-07:00"
verified:
  by: human:geoff
  at: "2026-12-13T00:00:00-08:00"
---

# Neptune MACH 10 R900i

An all-in-one water metering device from Neptune Technology Group that pairs the
**MACH 10 ultrasonic meter** with an **integrated R900 System endpoint** in a
single package — no separate endpoint programming or wiring. It measures
consumption and transmits readings and status flags over the network.

## Reading / connectivity

- **Two-way endpoint.** Supports AMR and AMI reading modes.
- **Network options:** R900 (AMR/AMI), LoRaWAN (AMI), Cellular (AMI).
- **Meter reading & flag interval:** every 15 minutes.
- **Compatibility / collectors:** handhelds/mobile devices with belt-clip
  transceiver (mobile RF), the [mobile data collector](mobile-data-collector.md)
  (mobile RF), R900 Gateway (fixed-network RF), and LoRaWAN gateway
  (fixed-network RF).

## Flags / conditions reported

Leak, Backflow, Tamper, Excessive Flow (forward-flow warning), Reverse Flow,
Empty Pipe, and Low Battery. These appear both in transmitted data and on the
device LCD.

## LCD display

8-digit high-resolution reading with indicators for: leak, reverse flow, forward
flow + excessive-flow warning, empty pipe, low battery, rate + units, and
cumulative units.

## Registration resolution

High resolution, 8-digit reading. Smallest unit (per meter size):

| MACH 10 size | G | ft³ | m³ |
| --- | --- | --- | --- |
| 5⁄8", 3⁄4", 1" | 0.1 | 0.01 | 0.001 |
| 1½", 2", 3", 4" | 1 | 0.1 | 0.01 |
| 6", 8", 10", 12" | 10 | 1 | 0.1 |

**Units of measure:** U.S. Gallons, Cubic Feet, Imperial Gallons, Cubic Metres.

## Sizes & operating characteristics

Available for **5⁄8"–12"** meter sizes. Accuracy: ±1.5% over the normal operating
range, ±3% at extended low flow. Example bounds (U.S. gpm):

| Size | Extended low flow (±3%) | Normal range (±1.5%) | Safe max (normal) | Safe max (fire service) |
| --- | --- | --- | --- | --- |
| 5⁄8" | 0.05 | 0.10–25 | 25 | N/A |
| 1" | 0.25 | 0.40–55 | 55 | 55 |
| 2" | 0.50 | 1.5–160 | 160 | 160 |
| 4" | 0.75 | 1.5–1250 | 1250 | 1100 |
| 8" | 4.0 | 6.0–4000 | 4000 | 4000 |
| 12" | 8.0 | 12.0–8000 | 8000 | 6500 |

## Physical / environmental

- **Power:** lithium battery with capacitor (endpoint).
- **Materials:** engineered-polymer register housing, tempered-glass lens,
  lead-free bronze maincase; installable horizontally or vertically.
- **Antennas:** internal antenna (not available on LoRaWAN or cellular);
  optional through-the-lid antenna; coax options of 18", 6', and 20'.
- **Operating temperature:** +15°F to +149°F (-10°C to +65°C).
- **Storage temperature:** -40°F to +158°F (-40°C to +70°C).
- **Operating humidity:** 100% condensing, fully submersible.

## Source

Neptune product sheet `PS-MACH-10-R900i` (24-015526 MACH10R900i 10.24). The PDF
lives in the meter-reader prototype at
`~/Projects/meter-reader/docs/reference/`. See
[references/okf-spec.md](../references/okf-spec.md) for the KB format.
