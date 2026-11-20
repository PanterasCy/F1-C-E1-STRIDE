# F1 Reset Attack

## General Description

The **F1 Reset** attack abuses the `sctp-proxy`'s position on the F1-C control
link to inject a forged **F1AP Reset** message toward the DU, impersonating the
CU-CP. A single Reset with reset type *"F1 interface, reset all"* forces the DU
to release **all** UE contexts on the F1 interface at once, disconnecting every
attached UE.

The message is standards-compliant F1AP — the DU cannot distinguish it from a
legitimate Reset originated by its real CU-CP — so the attack is a pure
control-plane denial-of-service that requires no radio access and no knowledge
of any UE's keys.

The injection is triggered opportunistically: the proxy waits until it observes
a UE Context Setup completing (a proxy for "a UE just became active"), then
schedules the Reset. The reset is sent to the DU, and the DU's reset
acknowledgement is swallowed by the proxy so the real CU-CP never learns the
exchange happened.

## Why and How It Works

### Background: F1-C and the Reset procedure

In the CU/DU split, the DU and CU-CP talk over **F1-C**, an SCTP association
carrying **F1AP** (F1 Application Protocol). The DU initiates the SCTP
association toward the CU-CP; here it connects to the proxy instead, and the
proxy relays to the real CU-CP.

The **Reset** procedure (3GPP TS 38.473) lets either endpoint tell the peer to
release resources and re-align state after a failure. A Reset can target either:
- a specific list of UE associations (partial reset), or
- the **entire F1 interface** (`ResetType = f1_Interface`, `ResetAll`), which
  tells the DU to drop **every** UE context it holds for that CU.

The recipient must comply and answer with a **Reset Acknowledge**
(`successfulOutcome`). There is no per-message authentication in F1AP itself —
security relies on the F1-C link being trusted. An attacker sitting on that link
(as the proxy does) can therefore mint a Reset that the DU treats as genuine.

### Effect

By setting `ResetType = f1_Interface / reset_all`, one injected message makes the
DU tear down all its UE contexts. Every UE served through that DU loses its
connection and must re-establish from scratch — a full RAN-side outage from a
single packet.

### Why the trigger

The attack registers on the **UE Context Setup** procedure and fires when a UE
Context Setup **response** passes through the proxy. UE Context Setup is the
procedure the CU-CP runs to establish a UE's context/bearers on the DU, so its
completion is a reliable signal that there is at least one live UE worth
disrupting. This makes the reset land when it will do the most damage rather than
firing blindly at startup.
