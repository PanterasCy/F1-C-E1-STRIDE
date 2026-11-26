# Packet Captures

In keeping with the responsible-disclosure stance of this repository, we do **not**
include any capture that would show *how* the packets are modified or how the attack
is carried out. We provide only the **minimum** needed to confirm that **PDCP
security was enabled** during the user-plane relay — i.e. that the protection the
compromised CU-CP defeats was genuinely active — via the two small control-plane
captures below, which carry the negotiated PDCP ciphering and integrity algorithms.

## `cucp-relay/` — PDCP security configuration of the CU-CP relay (§6.3)

These two control-plane captures show only that the user-plane relay was run with
PDCP protection active — **NEA2 ciphering and NIA2 integrity protection**. They do
not reveal any packet modification; they serve solely as evidence that the security
was enabled.

| File | Interface | Shows |
|---|---|---|
| `e1.pcap` | E1 (E1AP) | `SecurityInformation` with `cipheringAlgorithm: c-128-NEA2` and `integrityProtectionAlgorithm: i-128-NIA2` |
| `f1c.pcap` | F1-C (F1AP) | `securityAlgorithmConfig` with `cipheringAlgorithm: nea2` and `integrityProtAlgorithm: nia2` |

Open with Wireshark or `tshark`, e.g.:

```sh
tshark -r cucp-relay/e1.pcap  -V | grep -iE 'cipheringAlgorithm|integrityProtection'
tshark -r cucp-relay/f1c.pcap -V | grep -iE 'UE Security|nea2|nia2'
```

All captures were recorded in an isolated laboratory testbed, disconnected from any
production, commercial, or third-party network.
