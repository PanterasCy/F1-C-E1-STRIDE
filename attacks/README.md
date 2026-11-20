# Implemented Attacks

Each document describes one attack: what it does, the E1AP/F1AP message flow it
abuses, and the effect observed in the testbed. The exploit code is withheld (see
the [top-level README](../README.md)).

The **18 validated implementations** collapse to **14 distinct attacks**, since
four are realized on both E1 and F1-C. One further mechanism (E1 Resource
Reporting Flood) was only analytically estimated and is marked as such.

## Denial of service (compromised CU-CP alone)

| Document | Attack |
|---|---|
| [f1_reset.md](f1_reset.md) | F1 Reset — cell-wide DoS |
| [e1_reset_flood.md](e1_reset_flood.md) | E1 Reset flooding — cell-wide DoS |
| [ue_release.md](ue_release.md) | UE Context Release — targeted-UE DoS |
| [e1_bearer_context_release.md](e1_bearer_context_release.md) | E1 Bearer Context Release — targeted-UE DoS |
| [e1_setup_block.md](e1_setup_block.md) | E1 Setup blocking — E1-association DoS |
| [cuup_resource_exhaustion.md](cuup_resource_exhaustion.md) | CU-UP resource exhaustion (Bearer Context Setup flood) |
| [gtp_unknown_ip.md](gtp_unknown_ip.md) | F1-U uplink black-holing (unknown IP) |
| [gtp_unknown_teid.md](gtp_unknown_teid.md) | F1-U uplink black-holing (unknown TEID) |
| [e1_downlink_blackhole.md](e1_downlink_blackhole.md) | E1 downlink black-holing (endpoint misconfiguration) |
| [e1_rekey_dos.md](e1_rekey_dos.md) | E1 re-key DoS (security-context misconfiguration) |
| [e1_force_suspend_dos.md](e1_force_suspend_dos.md) | E1 force-suspend DoS (bearer suspension) |
| [e1_resource_reporting_flood.md](e1_resource_reporting_flood.md) | E1 resource-reporting flood (estimated only) |

## Seizing the user plane (man-in-the-middle)

| Document | Attack |
|---|---|
| [gtp_proxy.md](gtp_proxy.md) | F1-U relay via tunnel redirection — tampering MitM |
| [gtp_switch_teid.md](gtp_switch_teid.md) | GTP switch-TEID — connection hijack |

## Radio-assisted (adds one attacker-controlled UE)

| Document | Attack |
|---|---|
| [rrc_sidechannel.md](rrc_sidechannel.md) | RRC side-channel — security-context exfiltration |
| [eavesdrop.md](eavesdrop.md) | UE eavesdropping — uplink/downlink PDCP decryption |
| [ul_injection.md](ul_injection.md) | Uplink traffic injection — charging fraud |
| [dl_injection.md](dl_injection.md) | Downlink traffic injection |
| [u2n_relay.md](u2n_relay.md) | U2N relay hijack — single-UE user-plane MitM |

For the STRIDE rationale behind each finding these attacks build on, see
[`../stride-analysis/STRIDE_ANALYSIS.md`](../stride-analysis/STRIDE_ANALYSIS.md).
