# GTP Unknown-TEID Attack

## General Description

The **GTP Unknown-TEID** attack abuses the `sctp-proxy`'s position on the F1-C
control link to break a UE's user plane by pointing its F1-U uplink tunnel at a
**TEID the CU-UP does not recognise**. After a UE's bearer is set up, the proxy
injects a forged **UE Context Modification Request** toward the DU that keeps the
CU-UP's real address but replaces the GTP-U tunnel identifier (TEID) with a bogus
value (`0xEFBEADDE`).

The DU dutifully re-points the bearer and starts sending uplink GTP-U to the
CU-UP tagged with that unknown TEID. The CU-UP has no tunnel matching it and
drops every packet, so the UE's uplink data is lost while the control plane still
appears healthy.

Unlike pointing the tunnel at a wrong IP, the packets still arrive at the correct
CU-UP host — they are just discarded there as belonging to no known bearer, which
can look like a CU-UP-side fault rather than an on-path attack.

## Why and How It Works

### Background: F1-U tunnels and the TEID

In the CU/DU split, user data for a UE flows over **F1-U** as GTP-U tunnels
between the DU and the CU-UP. Each tunnel endpoint is identified by a
`(transport-layer address, GTP-TEID)` pair. The **TEID** (Tunnel Endpoint
Identifier) is how the receiver demultiplexes an incoming GTP-U packet to the
right bearer; a packet whose TEID matches no installed tunnel is discarded.

These endpoints are negotiated on **F1-C** (the SCTP/F1AP control link) inside
the UE Context Setup / Modification procedures. A **UE Context Modification
Request** (CU-CP → DU) can carry a `DRBs-ToBeModified` list with new **UL UP TNL
Information** — the address/TEID the DU should use for the bearer's uplink.
Because F1AP has no per-message authentication, an attacker on F1-C can inject
such a request and the DU will apply it.

### Effect

By setting the uplink TEID to a value the CU-UP never allocated, the DU is made
to send well-formed GTP-U to the correct CU-UP address but with an identifier
that matches no bearer. The CU-UP drops it, black-holing the UE's uplink. The
control plane completes normally, so the failure is subtle.
