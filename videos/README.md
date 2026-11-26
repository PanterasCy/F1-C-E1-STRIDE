# Demonstration Videos

Screen recordings of the attacks implemented and validated in our isolated 5G
testbed. Each clip is an unedited capture of the attack running end to end: the
compromised **CU-CP** issues only specification-conformant E1AP/F1AP procedures,
and the recording shows the resulting effect on the victim and on the
user/operator traces.

The STRIDE rationale behind each attack is in
[`../stride-analysis/STRIDE_ANALYSIS.md`](../stride-analysis/STRIDE_ANALYSIS.md),
and the per-attack summary is in
[`../IMPLEMENTED_ATTACKS.md`](../IMPLEMENTED_ATTACKS.md). As with the rest of this
artifact, the exploit code itself is **withheld** (see the
[top-level README](../README.md)); these videos document the attacks' effects,
not a ready-to-run toolkit.

## Index

| Video | Attack | Abused procedure(s) | Paper section |
|---|---|---|---|
| [`ue-release-detailed.mp4`](ue-release-detailed.mp4) | Targeted DoS via UE Context Release (DS1) | F1-C → UE Context Release (8.3.3) | §6.2 *Denying Service* |
| [`f1-reset-detailed.mp4`](f1-reset-detailed.mp4) | Cell-wide DoS via F1 Reset (DS2) | F1-C → Reset (8.2.1) | §6.2 *Denying Service* |
| [`Res_Ex.mp4`](Res_Ex.mp4) | Cell-wide DoS via CU-UP Resource Exhaustion (DS3) | E1 → Bearer Context Setup (8.3.1) | §6.2 *Denying Service* |
| [`cucp-relay.mp4`](cucp-relay.mp4) | CU-CP relay / F1-U MitM | F1-C UE Context Setup/Modification (8.3.1/8.3.4) + E1 Bearer Context Modification (8.3.2) | §6.3 *Seizing the User Plane* |
| [`radio-relay-detailed.mp4`](radio-relay-detailed.mp4) | Radio relay (plane-segmentation bypass) | F1-C DL RRC Message Transfer (8.4.2) + RRC side-channel | §8 *Circumventing Plane Segmentation* |

## What each video shows

### `ue-release-detailed.mp4` — Targeted DoS via UE Context Release (§6.2, DS1)
Two srsUEs (UE0, UE1) continuously ping `8.8.8.8` while the N3 interface is
monitored. The CU-CP sends a UE Context Release targeting **UE0 only**, omitting
the optional RRC Release. UE0 loses connectivity while UE1 is unaffected; because
UE0 is never notified, it keeps indicating a connection and only re-registers
after a radio-link timeout (~14 s of disruption per release). A stealthy,
single-UE denial of service.

### `f1-reset-detailed.mp4` — Cell-wide DoS via F1 Reset (§6.2, DS2)
A single, non-UE-associated F1 Reset from the CU-CP to the DU drops **all** UEs
on the DU at once. The N3 capture shows UE0 and UE1 losing connectivity
simultaneously; with no RRC Release, they recover only after a radio-link timeout
(~14.5 s each). More conspicuous than DS1, since the DU logs record the Reset.

### `Res_Ex.mp4` — CU-UP Resource Exhaustion (§6.2, DS3)
A steady 10 Mbps downlink flow runs to a COTS handset while the CU-CP sends one
Bearer Context Setup request per second, each for a bearer that serves no real
UE. CU-UP memory climbs by ~18 MB per request (contexts are never released) and,
with the container capped ~1 GB above its idle footprint, the process is
OOM-killed after ~57 requests (~57 s), dropping all service cell-wide.

### `cucp-relay.mp4` — CU-CP relay / F1-U MitM (§6.3)
The CU-CP diverts the victim's F1-U tunnels through an attacker-controlled
datapath (F1 UE Context Setup + E1 Bearer Context Modification), recomputes the
user-plane keys, then **strips TLS** by dropping the ClientHello and **rewrites
the HTTP traffic**: the phone shows `3gpp.org` content while the address bar still
reads `gsma.com`. A full bidirectional man-in-the-middle on live web browsing —
the paper's most severe finding.

### `radio-relay-detailed.mp4` — Radio relay / plane-segmentation bypass (§8)
Using the RRC side-channel plus one extra attacker-controlled UE, the CU-CP
establishes a radio relay (UE-to-Network relay) that carries a victim's user-plane traffic,
demonstrating that the control/user-plane boundary can be circumvented even where
plane segmentation is assumed. The clip shows a victim ICMP packet being rewritten
in transit (destination `8.8.8.8` → `1.1.1.1`).

## Testbed note

All recordings were made in an isolated laboratory testbed, disconnected from any
production, commercial, or third-party network.
