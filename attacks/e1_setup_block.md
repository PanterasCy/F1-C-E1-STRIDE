# E1 Setup Blocking Attack (E1-Association DoS)

## General Description

A compromised **CU-CP** blocks the E1 association between the CU-CP and the CU-UP
from ever coming up. Without a working E1 interface the CU-CP cannot establish a
Bearer Context for an attaching UE, so **every registration fails and the whole
cell is denied service**. Needs only the compromised CU-CP (no extra UE).

## Why and How It Works

In the testbed the CU-UP initiates E1 by sending a `GNB-CU-UP E1 SETUP REQUEST`.
The compromised CU-CP drops/ignores that request instead of answering with a
`GNB-CU-UP E1 SETUP RESPONSE`, so the E1 signalling connection is never
established (the capture shows the setup failing).

N2 (NG) and F1-C come up normally, so the cell is advertised, but with no E1 the
CU-CP has no CU-UP to create bearers on. When a UE attaches, the CU-CP cannot set
up its Bearer Context and instead releases it on F1-C.

### Message flow (per attach attempt)

```
AMF  ← NG Setup Request / Response →  CU-CP            (N2 up)
CU-UP → CU-CP : GNB-CU-UP E1 SETUP REQUEST
CU-CP        : (attack) drop/ignore  →  E1 SETUP never completes
DU    ← F1 Setup Request / Response →  CU-CP            (F1-C up)
UE/DU → CU-CP : Initial UL RRC — RRC Setup Request
CU-CP → DU    : UE Context Release Command             (no bearer possible)
DU    → CU-CP : UE Context Release Complete  → attach fails (~150 ms)
```

Every attach attempt is released this way, so no UE ever reaches the connected
state and the phone shows a registration failure.

## Effect

- **Cell-wide DoS:** no UE can register while E1 setup is blocked.
- **STRIDE:** D.
