# E1 Downlink Traffic Black-holing Attack (Endpoint Misconfiguration)

## General Description

A compromised **CU-CP** sends an E1 `BEARER CONTEXT MODIFICATION REQUEST` that points
a UE's **downlink** F1-U tunnel at a non-existent endpoint. The CU-UP then sends that
UE's downlink to a dead address, so the downlink is black-holed while the uplink
keeps working. Needs only the compromised CU-CP (no extra UE). This is the E1 /
downlink counterpart of the F1-C uplink black-holing
([gtp_unknown_ip.md](gtp_unknown_ip.md), [gtp_unknown_teid.md](gtp_unknown_teid.md)).

## Why and How It Works

The downlink F1-U endpoint (the DU's tunnel address/TEID) is carried to the CU-UP
over E1. Replacing it with a non-existent endpoint misroutes the downlink.

### Message flow

```
CU-CP → CU-UP : BEARER CONTEXT MODIFICATION REQUEST
                (DL UP tunnel endpoint → non-existent address, e.g. 192.0.2.1)
                CU-UP sends the UE's downlink to the dead endpoint → DL black-holed
                (uplink path is untouched → uplink stays up)
```

The attack needs the victim's UE ID, PDU Session ID, and DRB ID, obtained from the
CU-CP log and the initial E1 setup capture. The same endpoint-misconfiguration
mechanism applies to the Interface Management, IAB, Trace Reporting, and MBS
procedures that carry a tunnel endpoint.

## Effect

- **Targeted-UE downlink DoS:** downlink throughput drops to 0 at the modification,
  while uplink throughput stays steady.
- **STRIDE:** D.
