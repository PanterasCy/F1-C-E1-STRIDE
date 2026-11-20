# E1 Bearer Context Release Attack (Targeted-UE DoS)

## General Description

A compromised **CU-CP** sends an E1 `BEARER CONTEXT RELEASE` for a chosen UE, so the
CU-UP releases that UE's bearer-context resources and the connection is dissolved.
The UE loses its user plane and reconnects only after a variable delay, so repeating
the release sustains a targeted denial of service. Needs only the compromised CU-CP
(no extra UE). This is the E1 counterpart of the F1-C UE Context Release
([ue_release.md](ue_release.md)).

## Why and How It Works

The `BEARER CONTEXT RELEASE` procedure frees the resources tied to a UE's bearer
context at the CU-UP. Issued maliciously for a connected UE, it drops that UE's
connection.

### Message flow

```
CU-CP → CU-UP : BEARER CONTEXT RELEASE  (victim UE's context)
                CU-UP releases the UE's bearer context → user plane drops
UE reconnects after a variable delay → repeat the release to keep it down
```

The same effect applies to the Broadcast and Multicast variants and to the release
mechanism of Bearer Context Modification.

## Effect

- **Targeted-UE DoS:** F1-U throughput drops to 0 at the release. The UE
  auto-reconnects at irregular intervals (in the testbed, several release/reconnect
  cycles with a mean recovery of about 30 s), and throughput is 0 during each gap.
- **STRIDE:** D.
