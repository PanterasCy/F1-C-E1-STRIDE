# E1 Force-Suspend DoS Attack (Bearer Context Suspension)

## General Description

A compromised **CU-CP** sends a single E1 Bearer Context Modification that sets the
bearer status to *suspended*, so the CU-UP stops forwarding the UE's user-plane
traffic. One E1AP message is enough to cut the UE's data path. Needs only the
compromised CU-CP (no extra UE).

## Why and How It Works

E1 Bearer Context Modification can change a bearer's activity status. Setting it to
suspended tells the CU-UP to stop the affected DRB(s) / PDU session.

### Message flow

```
CU-CP → CU-UP : BEARER CONTEXT MODIFICATION REQUEST   (bearer status = suspended)
CU-UP → CU-CP : BEARER CONTEXT MODIFICATION RESPONSE
                (CU-UP suspends the bearer; user-plane forwarding stops)
```

Unlike the resource-exhaustion flood, this is a **single-shot** message, so there is
no traffic window, only a step change at the one E1AP message.

## Effect

- **Targeted-UE DoS:** F1-U user-plane throughput for the UE drops at the single
  suspend message and stays down until the bearer is resumed.
- **STRIDE:** D.
