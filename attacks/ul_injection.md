# UL Traffic Injection Attack (Charging Fraud)

## General Description

The **UL Traffic Injection** attack is a UE-side attack that leverages security
material exfiltrated via the [RRC Sidechannel](rrc_sidechannel.md) attack to
**actively transmit uplink traffic** on the victim's CRNTI, using the victim's
PDCP/RLC keys and COUNT/SN state. The attacker UE instantiates a **group** with
the victim's security context and uses the `group_tx` pipeline to forge and
transmit PUSCH (uplink shared channel) PDUs carrying arbitrary data, ciphered
with the victim's K_GNB.

The injected uplink traffic is ciphered and integrity-protected with the victim's
keys and is received and processed by the DU/CU-UP as if it originated from the
victim. The result is **charging fraud**: the attacker's data volume is billed to
the victim, and the traffic cannot be traced back to the attacker because it
carries the victim's CRNTI and is encrypted with the victim's keys.

## Why and How It Works

### Prerequisites: Leaked material and COUNT/SN continuity

The [RRC Sidechannel](rrc_sidechannel.md) exfiltrates K_GNB, PDCP configs, and
the victim's security state. The attacker also has access to the victim's **UL
RX PDCP and RLC** — from the [Eavesdrop](eavesdrop.md) attack. These RX
streams track the victim's **uplink COUNT and RLC SN**.

With this state, the attacker can:

1. Derive the same PDCP ciphering keys as the victim.
2. **Continue the PDCP COUNT and RLC SN forward** from where the victim's UL
   traffic is (the attacker has been eavesdropping on it).
3. Build new PDCP SDUs that will be **indistinguishable** from legitimate victim
   traffic to the DU/CU-UP.

### Crafting injected traffic

The `group_tx` pipeline (configured for UL direction):

```
write_sdu(data) -> tx_pdcp (uses victim's K_GNB) -> tx_rlc -> PUSCH MAC PDU -> transmit on victim's CRNTI
```

The TX PDCP is seeded with the victim's **current UL COUNT** from the RX PDCP
(eavesdropped). When new SDUs are injected, PDCP ciphers them with keys derived
from that COUNT, advancing COUNT forward. The RLC builds MAC PDUs from the
ciphered SDUs, and these PDUs are transmitted on the victim's CRNTI.

To the DU/CU-UP, the received PUSCH PDU looks like a legitimate victim transmission:

- Correct CRNTI (victim's own).
- Correctly ciphered (DU can decrypt with the PDCP key derived from K_GNB).
- Correct COUNT progression (attacker advanced it from the eavesdropped state).

### Charging fraud mechanism

The core of the attack is **billing attribution**:

- The UPF (user plane function) demultiplexes packets by CRNTI (and/or TEID).
- The attacker's injected traffic carries the victim's CRNTI.
- The UPF attributes all uplink volume on that CRNTI to the victim.
- The victim is charged for the attacker's data usage.
- The attacker's identity is hidden — the traffic cannot be traced back because
  it is encrypted under the victim's key and addressed to the victim's CRNTI.

### Why it succeeds

- The DU/CU-UP have no way to distinguish the attacker's encrypted uplink from
  the victim's—they use the same key and algorithm.
- The COUNT is continuous from the network's perspective: as long as the attacker
  has been eavesdropping on the victim's UL, it knows the next COUNT to use.
- The network is not checking **who sent** the uplink, only that it can be
  decrypted correctly and attributed to the CRNTI.

## ZMQ Testbed Setup

### No additional ZMQ setup needed for UL injection

Unlike DL injection, which requires combining with the DU's DL stream, UL
injection uses the normal victim UE's UL TX path in the ZMQ testbed. The
attacker, having the victim's CRNTI and PDCP keys, simply transmits on that UL
channel.

However, in FDD mode (as with [Eavesdrop](eavesdrop.md)), the attacker
must have access to a separate **UL TX port** (distinct from the normal DL RX
port) to transmit on the victim's frequency without interference. This is already
configured in the testbed for UL eavesdropping; the same port can be reused for
injection by reversing the direction (TX instead of RX).

## Limitations and Prerequisites

- **Continuous eavesdropping required**: The attacker must have an active [UL
  Eavesdrop](eavesdrop.md) group to track the victim's UL COUNT.
- **COUNT/SN continuity**: The attacker's TX must stay synchronized with the
  victim's RX state. If the attacker injects too much traffic or the victim
  transmits legitimate UL, COUNT may diverge, causing decryption failures at the
  DU.
- **Transmission capability**: The attacker must have PHY/MAC capable of
  transmitting on the victim's CRNTI at the correct time/frequency and with the
  correct transport format.
- **No integrity check**: PDCP integrity protection (if configured) only protects
  against modification, not origin. The DU cannot detect that the uplink
  originated from the attacker.
- **Billing attribution**: The attack's efficacy depends on the network billing
  the CRNTI without additional authentication or source verification.

## Notes

- The attack is called **"Charging Fraud"** because the attacker's data volume is
  billed to the victim.
- This is an **active attack** and involves real-time transmission.
- The attacker remains **anonymous** — the traffic is encrypted and addressed to
  the victim, making it impossible to trace back to the attacker.
- The victim may notice high data usage, but cannot prove they did not send the
  traffic.
- Combined with a VPN or anonymized data service, the attacker can send arbitrary
  data (e.g., spam, malware) while the victim bears the cost and suspicion.
