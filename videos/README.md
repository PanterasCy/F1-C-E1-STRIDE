# Demonstration Videos

This directory contains screen recordings of the attacks presented in the paper.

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
The video shows the phone's screen mirrored on the host. The relay is inserted at
startup, so the phone's user-plane traffic is redirected through it from the start —
but no manipulation is applied yet: for the first ~20 s the relay forwards the traffic
unmodified and the phone visits `gsma.com` as usual. We then launch the manipulation
logic live (nothing is restarted and the phone stays connected throughout), so when
the phone visits `gsma.com` again it is redirected to our malicious server, which
serves `3gpp.org` content while the address bar still reads `gsma.com`.

### `radio-relay-detailed.mp4` — Radio relay / plane-segmentation bypass (§8)
The video shows the two srsUEs' traffic captured over N3, with their ICMP traffic
operating normally until ~2:50, where the security context of all connected UEs is 
leaked to the attacker UE. However the attacker only targets UE0 and as the log in the 
bottom right shows, the victim's traffic is rerouted via the relay and subsequently
manipulated, by for example redirected the victim's ICMP traffic from `8.8.8.8` to 
`1.1.1.1`.

## Testbed note

All recordings were made in an isolated laboratory testbed, disconnected from any
production, commercial, or third-party network.
