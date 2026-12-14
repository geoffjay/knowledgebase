---
type: Concept
title: R900 Passive Monitoring via RTL-SDR
description: Receiving the MACH 10 R900i's transmissions passively with a cheap RTL-SDR dongle and an open-source decoder — no Neptune hardware purchase required.
tags:
  - monitoring
  - rtl-sdr
  - amr
  - r900
  - rtlamr
  - rtl_433
  - protocol
  - reverse-engineering
status: stable
generated:
  by: omp-agent/glm-5.3
  at: "2026-08-17T00:00:00-07:00"
verified:
  by: human:geoff
  at: "2026-12-13T00:00:00-08:00"
---

# R900 Passive Monitoring via RTL-SDR

The MACH 10 R900i [endpoint](mach-10-r900i.md) is a **one-way transmitter**: it
broadcasts consumption + status in the 902–928 MHz ISM band roughly every 14
seconds (mobile messages) and every 7.5 minutes (fixed-network messages), using
frequency-hopping spread-spectrum and OOK modulation. Because it is transmit-only,
a passive receiver within RF range can capture the data — there is no pairing,
handshake, or subscription needed. The protocol is **already fully
reverse-engineered** by the open-source community, so no protocol RE work is
required.

## Why this works for the MACH 10 R900i

- The R900 radio protocol is identical across Neptune's R900 endpoint family
  (E-Coder R900i, MACH 10 R900i). The `neptune_r900.c` decoder in rtl_433
  explicitly notes it targets "E-CODER R900 and MACH10 R900".
- The MACH 10 R900i transmits every ~14 s, so a receiver left running will see a
  packet from your meter within seconds — no need to drive by with a mobile
  collector.

## Hardware needed

- **RTL-SDR dongle** (any R820T2-based stick, ~USD 25–35). NooElec Nano / RTL-SDR
  Blog V4 are common. Tuning range covers 902–928 MHz.
- **Antenna**: the stock whip works for line-of-sight / short range. For an
  in-ground pit meter the signal is attenuated; a 900 MHz antenna placed as
  close to the pit lid as practical (or an outdoor run) improves reception.
  Range is typically tens to hundreds of meters with a decent antenna.
- **Host**: anything that runs `rtl_tcp` + a decoder — Raspberry Pi, NUC, laptop.
  A Pi 3/4/5 is the most common always-on choice.

No Neptune hardware (mobile collector, gateway, or reader app) is required, and
no electrical circuit needs to be built — reception is purely passive RF.

## Software decoders (open source)

Two mature decoders exist. Both already parse the R900 frame and emit the meter
ID, consumption, and leak/backflow flags.

1. **rtlamr** (Go) — `github.com/bemasher/rtlamr`. The canonical ERT/R900
   receiver. Center frequency 912.38 MHz, data rate 32 kbaud. Supports
   `-msgtype=r900` (binary consumption) and `-msgtype=r900bcd` (BCD consumption).
   See [rtlamr](../references/rtlamr.md).
2. **rtl_433** (C) — `github.com/merbanan/rtl_433`, device `Neptune-R900`.
   Same protocol, more general SDR framework, broad hardware backend support
   (RTL-SDR, SoapySDR, etc.). See [rtl_433](../references/rtl_433.md).

## R900 frame format (decoded)

After preamble + sync (`0x55 0x55 0x55 0xA9 0x66 0x69 0x65` in rtl_433's
zero-inserted form; `0x0000E564` 32-bit preamble in rtlamr's symbol space), the
payload is 116 bits parsed as:

| Field       | Bits | Notes |
| ---         | ---  | --- |
| ID          | 32   | Meter/endpoint ID (MIU ID). Little-endian in rtl_433. |
| Unkn1       | 8    | Upper nibble unknown; lower nibble = meter type. |
| NoUse       | 6    | Day-bins of no-use in past 35 days (0–6 → 0 / 1–2 / 3–7 / 8–14 / 15–21 / 22–34 / 35+). |
| BackFlow    | 2    | Backflow past 35 days: 0 none, 1 low, 2 high. |
| Consumption | 24   | Total consumption. Units depend on meter config (US gal, ft³, m³). |
| Unkn3       | 2    | Unknown. |
| Leak        | 4    | Day-bins of leak in past 35 days (same buckets as NoUse). |
| LeakNow     | 2    | Leak past 24 h: 0 none, 1 low (intermittent), 2 high (continuous). |

rtlamr validates the packet with a Reed–Solomon (GF(32), polynomial 37, generator
2) syndrome check over 5 parity symbols; packets failing the check are dropped.

### Consumption encoding: binary vs BCD

Some R900 endpoints transmit consumption as a plain 24-bit integer (`r900`),
others as binary-coded decimal (`r900bcd`). The MACH 10 R900i can be either,
depending on the unit configuration ordered by the utility. If `r900` yields
garbage consumption, switch to `-msgtype=r900bcd`. rtl_433 emits the raw 24-bit
value; the Home Assistant community commonly divides by 10 for US-gallon
meters (tenths-of-a-gallon resolution). Confirm the divisor against a manual
LCD read before trusting it.

## Identifying your meter's ID

The transmitted `ID` is the MIU/endpoint ID, **not** the serial printed on the
meter case. To find yours:

1. Take a manual LCD reading.
2. Run the decoder without an ID filter and capture all nearby meters.
3. Match the decoded consumption value closest to your manual read — that
   packet's `ID` is your meter.

Then lock the decoder to `-filterid=<yourID>` to stream only your meter.

## Legal / ethical note

Receiving unencrypted ISM-band transmissions from your own meter with
consumer SDR hardware is legal in the US (you own the water meter's data).
rtlamr's README explicitly calls out non-malicious self-monitoring use cases
(leak detection, consumption tracking) as ethical. Do not use the data to
profile other households.

## Source

- rtlamr `r900/r900.go` and `r900bcd/r900bcd.go` (frame layout, GF(32) RS check,
  BCD conversion).
- rtl_433 `src/devices/neptune_r900.c` (PPM/OOK demod, base-6 chip mapping,
  field offsets).
- rtlamr wiki "Protocol" page (R900 Consumption Message bit table).
- rtlamr issue #29 (NoUse / BackFlow / Leak / LeakNow bucket semantics).
