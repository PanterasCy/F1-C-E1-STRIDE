# Breaking the 5G Control–User Plane Boundary — Analysis Artifact

This repository is the companion artifact for the paper on a compromised 5G
Central Unit–Control Plane (CU-CP). It contains the detailed security analysis
behind the paper and a description of every attack we implement and validate.

A compromised CU-CP terminates only the control-plane interfaces **E1** (toward
the CU-UP) and **F1-C** (toward the DU), and carries no user-plane traffic
itself. Yet through those interfaces it governs where the user-plane tunnels
terminate and which keys protect them. We apply **STRIDE** to every E1AP and F1AP
procedure in which the CU-CP participates, restricting the attacker to
specification-conformant messages so that the findings hold for **any
3GPP-compliant implementation**, not a specific product or bug.

## Contents

- **`stride-analysis/STRIDE_ANALYSIS.md`** — the full per-procedure STRIDE
  analysis of E1 (E1AP) and F1-C (F1AP), with the rationale for every mark and
  the derived (composite) attacks.
- **`stride-analysis/stride_stats.py`** — script that reproduces the finding
  counts from the analysis.
- **`IMPLEMENTED_ATTACKS.md`** — the implemented and validated attacks, split into
  those mounted directly from a single procedure and those that chain several
  procedures, each with the abused E1AP/F1AP procedure and the observed effect.
- **`videos/`** — screen recordings of five attacks running end to end in the
  testbed, each mapped to the paper section that describes it. See
  [`videos/README.md`](videos/README.md).
- **`pcaps.zip`** — the per-interface packet captures (N3, F1-U, F1-C, E1) recorded
  while the attacks run, one folder per attack (see below).

## Demonstration videos

The [`videos/`](videos) directory contains unedited recordings of five attacks,
mapped to their paper sections:

| Video | Attack | Paper section |
|---|---|---|
| `ue-release-detailed.mp4` | Targeted DoS via UE Context Release | §6.2 |
| `f1-reset-detailed.mp4` | Cell-wide DoS via F1 Reset | §6.2 |
| `Res_Ex.mp4` | CU-UP Resource Exhaustion | §6.2 |
| `cucp-relay.mp4` | CU-CP relay / F1-U MitM | §6.3 |
| `radio-relay-detailed.mp4` | Radio relay (plane-segmentation bypass) | §8 |

Full descriptions are in [`videos/README.md`](videos/README.md).

## Packet captures

The per-interface packet captures (N3, F1-U, F1-C, E1) recorded during each attack
are bundled in [`pcaps.zip`](pcaps.zip) (~36 MB compressed; ~1.1 GB uncompressed,
mostly highly compressible iperf traffic). The archive is organized one folder per
attack, each with a `README.md`, mapped to the paper sections:

| Folder | Attack | Paper section | Captures |
|---|---|---|---|
| `f1-reset/` | Cell-wide DoS via F1 Reset | §6.2 | core, e1, f1u |
| `ue-release/` | Targeted DoS via UE Context Release | §6.2 | e1, f1u |
| `resource-exhaustion/` | CU-UP Resource Exhaustion | §6.2 | e1, f1u |
| `cucp-relay/` | CU-CP relay / F1-U MitM (NEA2/NIA2 enabled) | §6.3 | core, e1, f1c, f1u |
| `radio-relay/` | Radio relay (plane-segmentation bypass) | §8 | packet before/after |

To extract:

```sh
unzip pcaps.zip -d pcaps
```

This creates a `pcaps/` directory with one subfolder per attack. The captures can
then be opened with Wireshark or `tshark`, e.g.:

```sh
tshark -r pcaps/resource-exhaustion/e1.pcap      # Bearer Context Setup requests
tshark -r pcaps/cucp-relay/f1u.pcap              # ciphered F1-U user plane (NEA2)
```

See the per-attack `README.md` inside each folder for details. The interfaces are:
`core.pcap` (N3), `f1u.pcap` (F1-U), `f1c.pcap` (F1-C), and `e1.pcap` (E1).

## Findings and attacks

- **92 findings** across the 50 procedures the CU-CP participates in:
  **51 on F1-C** and **41 on E1**.
- **18 attack implementations** validated in an isolated, open-source 5G testbed,
  collapsing to **14 distinct attacks** once the four realized on both interfaces
  (Reset DoS, Context Release DoS, endpoint black-holing, and the user-plane
  relay) are counted once.

## Specifications

F1-C procedures follow **TS 38.473** (F1AP) and E1 procedures **TS 37.483**
(E1AP), with clause numbering as of **Release 19**.

## Responsible disclosure

To avoid shipping a ready-to-run offensive toolkit, the **exploit and testbed
source code is not included** in this repository. The documents here describe the
attacks at the level of the abused standardized procedures and their message
flows, which is enough to understand them, reproduce the analysis, and build
defenses, without releasing weaponized code. All experiments were conducted in an
isolated laboratory testbed, disconnected from any production, commercial, or
third-party network.
