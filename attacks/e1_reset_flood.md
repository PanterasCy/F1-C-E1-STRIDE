# E1 Reset Flooding Attack (Cell-wide DoS)

## General Description

A compromised **CU-CP** repeatedly sends E1 `RESET` messages to the CU-UP. Each
Reset clears **all** UE bearer contexts at the CU-UP, breaking every user
connection, while the E1 interface and the wider system keep working. Flooding the
Reset continuously clears any newly established connection, so the cell stays
denied. Needs only the compromised CU-CP (no extra UE).

## Why and How It Works

The E1 `RESET` procedure tells the CU-UP to release UE contexts. Sent once it drops
all current connections; sent in a loop as fast as possible it also tears down every
reconnection attempt.

### Message flow

```
CU-CP → CU-UP : E1 RESET            (repeat as fast as possible)
                CU-UP clears ALL UE bearer contexts → every user connection breaks
                (each newly established connection is cleared again)
```

## Effect

- **Cell-wide DoS:** F1-U throughput collapses to 0 immediately after the first
  Reset. In the testbed no automatic recovery was observed even after the flood
  stopped; connectivity returned only after toggling flight mode on the UE (a fresh
  connection setup).
- **STRIDE:** D.
