# Demonstration Videos

Screen recordings of the attacks implemented and validated in our isolated 5G
testbed. Each clip is an unedited capture of the attack running end to end: the
compromised **CU-CP** issues only specification-conformant E1AP/F1AP procedures,
and the recording shows the resulting effect on the victim and on the
user/operator traces.

The STRIDE rationale and the per-attack summary are in
[`../stride-analysis/STRIDE_ANALYSIS.md`](../stride-analysis/STRIDE_ANALYSIS.md).
As with the rest of this artifact, the exploit code itself is **withheld** (see the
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
The video shows the two srsUEs' traffic captured over N3, with their ICMP traffic
operating normally until ~1:37, where the first UE Context Release is issued
targeting UE0. As the capture shows, only the victim (UE0) loses connectivity, for
~14–15 s, while the other UE is unaffected. The remainder of the video repeats the
procedure several times to sustain the targeted DoS.

### `f1-reset-detailed.mp4` — Cell-wide DoS via F1 Reset (§6.2, DS2)
The video shows the two srsUEs' traffic captured over N3, with their ICMP traffic
operating normally until ~1:40, where the first F1 Reset is issued. As the capture
shows, both UEs lose connectivity simultaneously for ~14–15 s. The remainder of the
video repeats the procedure several times to sustain the cell-wide DoS.

### `Res_Ex.mp4` — CU-UP Resource Exhaustion (§6.2, DS3)
The video shows the COTS UE's screen mirrored on the host, receiving a steady 10 Mbps
downlink flow as described in the paper, alongside a dashboard of CU-UP resource
utilization and F1-U throughput. Roughly 25 s in, we launch the attack and start
issuing Bearer Context Setup requests that allocate resources for bearers serving no
real UE, until ~20 s later the CU-UP crashes and all service drops. This is a faster
variation of the run described in the paper: here we allocate more resources per
request, so the CU-UP is exhausted sooner than the paper's ~57 s canonical run (~18 MB
per request, contexts never released, until the container's memory cap is reached).

### `cucp-relay.mp4` — CU-CP relay / F1-U MitM (§6.3)
The video shows the phone's screen mirrored on the host. For the first ~20 s we see
normal operation: the phone connects to our 5G network and visits `gsma.com` as usual.
We then clear the browsing cache, put the phone in airplane mode, and restart the
network; roughly 1 min in, the phone visits `gsma.com` again and we launch the attack,
so instead of the real site it is redirected to our malicious server, which serves
`3gpp.org` content while the address bar still reads `gsma.com`.

### `radio-relay-detailed.mp4` — Radio relay / plane-segmentation bypass (§8)
The video again shows the two UEs from the first attacks operating normally, sending
ICMP traffic. At 3:41 the CU-CP reconfigures the victim (UE0) to route its traffic
through the attacker UE (UE1), whose throughput immediately jumps as it begins carrying
the victim's traffic. At the same time the CU-CP delivers the victim's keys to the
attacker UE, and the victim's ICMP traffic is seen redirected from `8.8.8.8` to
`1.1.1.1` as the attacker UE decrypts and rewrites it.

## Testbed note

All recordings were made in an isolated laboratory testbed, disconnected from any
production, commercial, or third-party network.
