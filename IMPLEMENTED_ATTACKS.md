# Implemented Attacks

The attacks we implement and validate in an isolated testbed fall into two groups:
those a compromised CU-CP mounts **directly from a single legitimate procedure**,
and those that **chain several procedures** (and, in some cases, an additional
attacker-controlled UE). The STRIDE rationale for every finding these build on is
in [`stride-analysis/STRIDE_ANALYSIS.md`](stride-analysis/STRIDE_ANALYSIS.md).

Clauses follow TS 38.473 (F1AP) and TS 37.483 (E1AP), Release 19. The exploit code
is withheld (see the [top-level README](README.md)).

## 1. Single-procedure attacks

Each abuses one legitimate E1AP/F1AP procedure directly.

| Attack | Interface → procedure (clause) | Effect | STRIDE |
|---|---|---|:--:|
| Reset flooding | F1-C → Reset (8.2.1); E1 → Reset (8.2.1) | cell-wide DoS | D |
| Context Release | F1-C → UE Context Release (8.3.3); E1 → Bearer Context Release (8.3.4) | targeted-UE DoS | D |
| E1 Setup blocking | E1 → gNB-CU-UP E1 Setup (8.2.3) | cell-wide DoS | D |
| CU-UP resource exhaustion | E1 → Bearer Context Setup (8.3.1) | CU-UP crash | D |
| Endpoint black-holing | F1-C → UE Context Modification (8.3.4, uplink); E1 → Bearer Context Modification (8.3.2, downlink) | targeted-UE DoS | D |
| Security-context misconfiguration | E1 → Bearer Context Modification (8.3.2) | targeted-UE DoS | D |
| Bearer-context suspension | E1 → Bearer Context Modification (8.3.2) | targeted-UE DoS | D |
| RRC security-context side-channel | F1-C → DL RRC Message Transfer (8.4.2) | information disclosure | I, R |
| E1 resource-reporting flood* | E1 → Resource Status Reporting (8.2.9) | interface DoS | D |

\*Analytically estimated, not conclusively validated.

## 2. Chained-procedure attacks

Each combines several procedures (across E1 and F1-C), and the radio-assisted ones
additionally use one attacker-controlled UE.

| Attack | Procedures chained | Effect | STRIDE |
|---|---|---|:--:|
| User-plane relay (F1-U MitM) | F1-C UE Context Setup/Modification (8.3.1/8.3.4) + E1 Bearer Context Modification (8.3.2) | full bidirectional MitM | S T R I D E |
| GTP switch-TEID (connection hijack) | F1-C UE Context Modification (8.3.4) + E1 Bearer Context Modification (8.3.2) | connection takeover | S I D |
| U2N relay (one extra UE) | RRC side-channel (8.4.2) + F1-C DL RRC Message Transfer (8.4.2, RRCReconfiguration) | single-UE user-plane MitM | S T R I D E |
| UE eavesdropping | RRC side-channel (8.4.2) + Uu radio | passive intercept | I, R |
| Uplink traffic injection | RRC side-channel (8.4.2) + Uu radio | UE impersonation / charging fraud | S, R, D, E |
| Downlink signalling injection | RRC side-channel (8.4.2) + Uu radio | forced re-registration | S, T, R, D, E |

## Summary

Across both groups, **18 implementations** were validated (10 over F1-C, 8 over
E1), collapsing to **14 distinct attacks** once the four realized on both
interfaces (Reset, Context Release, endpoint black-holing, and the user-plane
relay) are counted once. The E1 resource-reporting flood was only estimated and is
excluded from that count.
