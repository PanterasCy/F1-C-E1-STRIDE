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
- **`pcaps/`** — control-plane captures confirming the user-plane relay ran with
  NEA2 ciphering and NIA2 integrity protection enabled. See
  [`pcaps/README.md`](pcaps/README.md).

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

In keeping with this repository's responsible-disclosure stance, we do **not** ship
any capture that would reveal *how* the packets are modified. We provide only the
**minimum** needed to confirm that **PDCP security was enabled** during the
user-plane relay (§6.3): [`pcaps/cucp-relay/`](pcaps) holds the small E1 and F1-C
control-plane captures carrying the negotiated PDCP algorithms —
**NEA2 ciphering and NIA2 integrity protection** — which show only that the
protection the compromised CU-CP defeats was genuinely active. See
[`pcaps/README.md`](pcaps/README.md).

## Findings and attacks

- **92 findings** across the 50 procedures the CU-CP participates in:
  **51 on F1-C** and **41 on E1**.
- **18 attacks** implemented and validated in an isolated, open-source 5G testbed
  (**10 over F1-C** and **8 over E1**). Attacks realized on both interfaces, such as
  the F1-C and E1 Context Release, are counted separately, since each abuses a
  distinct procedure.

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
