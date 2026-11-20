# E1 Re-Key DoS Attack (Security-Context Misconfiguration)

## General Description

A compromised **CU-CP** sends a single E1 Bearer Context Modification that re-keys
the bearer's PDCP security context at the CU-UP, so the CU-UP protects the user
plane with keys the UE does not share. The GTP-U tunnel keeps flowing, but the UE
can no longer decrypt its downlink (nor have its uplink accepted), so its goodput
collapses. Needs only the compromised CU-CP (no extra UE).

## Why and How It Works

The CU-CP provisions the user-plane security material over E1. A `BEARER CONTEXT
MODIFICATION REQUEST` that installs an arbitrary, invalid set of keys (with the
ciphering algorithm set to NEA2 and the integrity algorithm to NIA2) desynchronizes
the PDCP security context between the UE and the CU-UP.

### Message flow

```
CU-CP → CU-UP : BEARER CONTEXT MODIFICATION REQUEST   (invalid keys; NEA2 / NIA2)
CU-UP → CU-CP : BEARER CONTEXT MODIFICATION RESPONSE
                (CU-UP now ciphers/deciphers with keys the UE does not hold)
```

Because the break is in the **security context** and not in the tunnel, F1-U
GTP-U traffic continues at full rate on the wire while the goodput delivered to the
UE drops to zero. This makes the attack invisible to wire-rate monitoring.

## Effect

- **Targeted-UE DoS, hidden on the wire:** UE downlink goodput collapses to zero at
  the single re-key, while F1-U throughput is unchanged.
- **STRIDE:** D.
