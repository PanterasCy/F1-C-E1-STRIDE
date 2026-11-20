# UE Context Release Attack

## General Description

The **UE Context Release** attack abuses the `sctp-proxy`'s position on the F1-C
control link to inject a forged **UE Context Release Command** toward the DU,
impersonating the CU-CP. It asks the DU to release exactly one UE — the one that
just completed setup — so that specific subscriber is dropped from the network
while every other UE keeps running.

The message is standards-compliant F1AP, so the DU cannot distinguish it from a
legitimate command issued by its real CU-CP. The proxy also swallows the DU's
*Release Complete* reply, so the real CU-CP never learns the UE was released and
is left with a divergent view of that UE.

This is a surgical, stealthy denial-of-service: it can be pointed at a single
subscriber rather than causing an obvious cell-wide outage, and it needs no radio
access and no knowledge of any UE's keys.

## Why and How It Works

### Background: F1-C and the UE Context Release procedure

In the CU/DU split, the DU and CU-CP talk over **F1-C**, an SCTP association
carrying **F1AP** (F1 Application Protocol). The DU initiates the SCTP
association toward the CU-CP; here it connects to the proxy instead, and the
proxy relays to the real CU-CP.

Each UE known to both endpoints is identified on F1-C by a pair of IDs:
- **gNB-CU-UE-F1AP-ID** — the CU-CP's handle for the UE, and
- **gNB-DU-UE-F1AP-ID** — the DU's handle for the same UE.

The **UE Context Release** procedure (3GPP TS 38.473) is how the CU-CP tells the
DU to tear down one UE's context. The CU-CP sends a **UEContextReleaseCommand**
carrying that ID pair plus a cause; the DU frees the UE's context and radio
resources and answers with a **UEContextReleaseComplete**.

F1AP has no per-message authentication — security relies on the F1-C link being
trusted. An attacker on that link (as the proxy is) can therefore forge a Release
Command for any UE whose ID pair it knows, and it learns a valid, currently-live
ID pair simply by reading it out of the UE Context Setup exchange it is already
relaying.

### Effect

The forged command targets one UE by its `(CU-UE-F1AP-ID, DU-UE-F1AP-ID)` pair,
so only that subscriber is dropped. Because the reply is suppressed, the CU-CP
still believes the UE is attached — a desync that can cause further failures when
the CU later tries to use the now-released context.

### Why the trigger

The attack fires when a **UE Context Setup** completes. UE Context Setup is the
procedure the CU-CP runs to establish a UE's context on the DU, so its response
is both the signal that a fresh, live UE exists *and* the source of that UE's ID
pair. Releasing the UE right after it comes up makes the drop land on a real,
active subscriber.
