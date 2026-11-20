# GTP Switch-TEID Attack (Connection Hijack)

## General Description

The **GTP Switch-TEID** attack takes over a victim UE's F1-U bearer **in both
directions** so that an attacker UE fully hijacks the victim's connection. It is a
**combined attack** with two cooperating components:

- a malicious **CU-CP** that hijacks the **downlink**, and
- the **sctp-proxy** on F1-C that hijacks the **uplink**.

The attacker UE is the malicious UE (`gNB-CU/DU-UE-F1AP-ID` 2, RRC setup id
`0xDEADBEEF`); the victim is the legitimate UE (`gNB-CU/DU-UE-F1AP-ID` 0). After
the attack, the attacker's uplink is delivered to the core **as if it were the
victim's**, and the victim's downlink is delivered **to the attacker**. The
victim's own **uplink** is black-holed at the marker TEID `0xdeadbeef`, while its
**downlink** is taken over by the attacker — so the victim loses its connection in
both directions while the attacker rides it.

## Why and How It Works

### Background: F1-U tunnels and TEIDs

In the CU/DU split, user data flows over **F1-U** as GTP-U tunnels between the DU
and the CU-UP. Each endpoint is a `(transport address, GTP-TEID)` pair, and the
**TEID** is what the receiver uses to demultiplex a GTP-U packet to a bearer.

- **UL UP TNL Information** (in the **UE Context Modification Request**, CU-CP→DU)
  is the CU-UP endpoint the DU sends **uplink** to.
- **DL UP TNL Information** (in the **UE Context Modification Response**, DU→CU-CP)
  is the DU endpoint the CU-UP sends **downlink** to; the CU-CP relays it to the
  CU-UP over **E1**.

Because F1AP is unauthenticated and the CU-UP installs whatever endpoints it is
told, both directions can be re-pointed: the CU-CP can hand the CU-UP a foreign DL
endpoint over E1, and an on-path proxy can rewrite the UL TNL on F1-C.

### Effect

- **Downlink hijack:** the victim's downlink GTP-U is delivered to the attacker's
  DU tunnel, so the attacker's UE receives the victim's downlink.
- **Uplink hijack / impersonation:** the attacker's uplink is emitted under the
  victim's UL TEID, so the CU-UP/UPF attribute it to the victim's bearer.
- **Victim black-holed:** the victim's **uplink** is re-pointed at the marker TEID
  `0xdeadbeef` and discarded; its **downlink** is handed to the attacker (above)
  instead of reaching it. (The `0xdeadbeef` DL marker is applied to the
  *attacker's own* downlink, which the attacker does not need, since it is the
  victim's downlink it wants.)

> **Note:** the attacker UE also assumes the **victim's inner IP address** so the
> UPF does not reject its uplink. The UPF validates each uplink packet's source
> address against the session, so traffic sent under the victim's TEID must also
> carry the victim's source IP to be accepted. `run-experiment.sh` rewrites the
> malicious UE's `tun_srsue` address to the victim's for this scenario.
