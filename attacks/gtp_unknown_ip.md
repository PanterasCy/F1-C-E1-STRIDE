# GTP Unknown-IP Attack

## General Description

The **GTP Unknown-IP** attack abuses the `sctp-proxy`'s position on the F1-C
control link to black-hole a UE's user plane by pointing its F1-U uplink tunnel at
a host that is **not** the CU-UP. After a UE's bearer is set up, the proxy injects
a forged **UE Context Modification Request** toward the DU whose uplink GTP tunnel
carries an unrelated transport address (`8.8.8.8`) — and, incidentally, a bogus
TEID (`0xEFBEADDE`), since the injected bearer reuses the same tunnel builder as
the [GTP Unknown-TEID](gtp_unknown_teid.md) attack.

The DU re-points the bearer and starts sending the UE's uplink GTP-U to `8.8.8.8`,
which has no idea what to do with it, so the traffic is black-holed. The result is
a user-plane denial-of-service for that bearer while the control plane still looks
healthy — the UE stays "connected" but its uplink goes nowhere.

The difference from [GTP Unknown-TEID](gtp_unknown_teid.md) is *where* the loss
happens: there the packets still reach the real CU-UP and are dropped as an
unknown tunnel; here they never reach the CU-UP at all because the destination
address itself is wrong.

## Why and How It Works

### Background: F1-U tunnels and where they are negotiated

In the CU/DU split, user data for a UE flows over **F1-U** as GTP-U tunnels
between the DU and the CU-UP. Each tunnel endpoint is a `(transport-layer address,
GTP-TEID)` pair. These endpoints are negotiated on **F1-C** (the SCTP/F1AP control
link): a **UE Context Modification Request** (CU-CP → DU) can carry a
`DRBs-ToBeModified` list with new **UL UP TNL Information** — the address/TEID the
DU must send the bearer's **uplink** user data to.

Because F1AP has no per-message authentication, an attacker on F1-C can inject
such a request and the DU will faithfully apply whatever transport address it is
given.

### Effect

By setting the uplink transport address to `8.8.8.8`, the DU is told to send this
bearer's uplink GTP-U to an arbitrary external host instead of the CU-UP. That
host silently drops the unexpected GTP-U, so the UE's uplink data is lost. Only
the uplink leg is touched, and only for the modified bearer; the control plane
completes normally, which makes the failure harder to diagnose.
