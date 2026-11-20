# E1 Resource Reporting Flood (Interface Exhaustion — Estimated Only)

> **Status: analytically estimated, NOT conclusively validated.** The resource
> reporting mechanism is not implemented in the testbed, so unlike the other attacks
> here its denial of service was estimated from message sizes rather than measured
> end to end. It is documented for completeness and is **excluded** from the count of
> validated attacks.

## General Description

A compromised **CU-CP** activates a large number of E1 Resource Status Reporting
sessions at the highest periodicity, so the CU-UP floods the E1 interface with
Resource Status Report messages. The excess signalling consumes E1 bandwidth and can
degrade or deny legitimate control-plane traffic. Needs only the compromised CU-CP.

## Why and How It Works

Resource Status Reporting lets the CU-CP ask the CU-UP to report load periodically.
Requesting the maximum number of reporting IDs at the maximum rate turns this into a
signalling flood.

### Message flow

```
CU-CP → CU-UP : RESOURCE STATUS REPORTING INITIATION  (many IDs, max periodicity)
CU-UP → CU-CP : RESOURCE STATUS REPORT                (flood on the E1 interface)
```

## Effect (estimated)

Simulating the protocol stack on the codebase's own ASN.1/E1 encoding, a single
Resource Status Report is about 1040-1104 bits. Activating all 4095 IDs at the
maximum 2 reports/s gives roughly:

```
min: 1040 bit × 4095 × 2 /s ≈ 8.5 Mbps
max: 1104 bit × 4095 × 2 /s ≈ 9.0 Mbps
```

of added E1 load per CU-UP. Across many UEs and multiple CU-UPs sharing E1
signalling bandwidth, and with Trace reporting (which has no session-count limit)
added on top, this can plausibly congest the interface to the point of failure. This
is an estimate; the end-to-end DoS was **not** confirmed in the testbed.

- **STRIDE:** D (estimated).
