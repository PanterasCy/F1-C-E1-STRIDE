# Breaking the 5G Control–User Plane Boundary — Analysis Artifact

This repository is the companion artifact for the paper: CU on the Other Side: Breaking the 5G Control–User Plane
Boundary


## Contents

- **`stride-analysis/STRIDE_ANALYSIS.md`** — the full per-procedure STRIDE
  analysis of E1 (E1AP) and F1-C (F1AP), with the rationale for every mark, the
  derived (composite) attacks, and the list of implemented and validated attacks.
- **`videos/`** — screen recordings of five attacks running end to end in the
  testbed, each mapped to the paper section that describes it. See
  [`videos/README.md`](videos/README.md).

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
