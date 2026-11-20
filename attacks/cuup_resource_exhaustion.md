# CU-UP Resource Exhaustion Attack (Bearer Context Setup Flood)

## General Description

A compromised **CU-CP** repeatedly asks the CU-UP to set up bearer contexts. The
CU-UP allocates resources for every request and never releases them, so its memory
grows until the container is killed, which takes down the user plane for the whole
CU-UP. Needs only the compromised CU-CP (no extra UE).

## Why and How It Works

Each `BEARER CONTEXT SETUP REQUEST` makes the CU-UP allocate state for the
requested bearer(s). Sending these in a loop accumulates allocations that are never
freed. The same effect applies to the Broadcast and Multicast setup variants and to
the setup functionality of Bearer Context Modification.

### Message flow

```
CU-CP → CU-UP : BEARER CONTEXT SETUP REQUEST    (repeat, e.g. one per second)
CU-UP → CU-CP : BEARER CONTEXT SETUP RESPONSE   (allocates resources, never freed)
...
CU-UP : memory limit exceeded → container crash
```

Nothing in the specification caps the number or rate of these requests, so the only
limit is the target's own memory.

## Effect

- **Component crash (CU-UP):** breaks the F1-U user-plane path for every served UE.
- **Measured:** memory rises **linearly** with each Bearer Context Setup. In a run
  with the CU-UP container memory capped about 1 GB above its idle state and
  requests sent at 1 s intervals, the container crashed once the cap was exceeded,
  while a concurrent 10 Mbps F1-U flow stayed steady until the crash. The exact
  time-to-crash depends on the CU-UP's memory limit and the request rate.
- **STRIDE:** D (severity is implementation-specific).
