---
type: Reference
title: rtlamr (bemasher/rtlamr)
description: Open-source RTL-SDR receiver for Itron ERT / Neptune R900 smart meters in the 900 MHz ISM band. The primary decoder for this project.
tags:
  - reference
  - open-source
  - rtl-sdr
  - decoder
  - r900
  - ert
status: stable
generated:
  by: omp-agent/glm-5.3
  at: "2026-08-17T00:00:00-07:00"
verified:
  by: human:geoff
  at: "2026-12-13T00:00:00-08:00"
---

# rtlamr

**Repo:** <https://github.com/bemasher/rtlamr> (AGPL-3.0, Go).

An rtl-sdr receiver for Itron ERT-compatible smart meters in the 900 MHz ISM
band. The `r900` and `r900bcd` message types decode Neptune R900 endpoints
including the MACH 10 R900i.

## Relevant to this project

- Decodes the R900 Consumption Message: ID, consumption, NoUse, BackFlow, Leak,
  LeakNow.
- R900 config: center frequency 912.38 MHz, data rate 32 768 baud, 32-bit
  preamble, 116-bit packet.
- Reed–Solomon (GF(32)) checksum validation; corrupt packets are discarded.
- `r900bcd` variant converts BCD-encoded consumption to an integer.

## Usage sketch

```bash
# Terminal A — expose the dongle over TCP
rtl_tcp

# Terminal B — decode, filter to your meter's MIU ID
rtlamr -msgtype=r900 -format=json -filterid=<MIU_ID>
# If consumption looks wrong, try BCD encoding:
rtlamr -msgtype=r900bcd -format=json -filterid=<MIU_ID>
```

## Links

- Protocol reference: <https://github.com/bemasher/rtlamr/wiki/Protocol>
- R900 field semantics (leak/no-use bins): <https://github.com/bemasher/rtlamr/issues/29>
- Source for R900 parser: `r900/r900.go`, `r900bcd/r900bcd.go`.
