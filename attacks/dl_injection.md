# DL Traffic Injection Attack (Deputy DU)

## General Description

The **DL Traffic Injection** attack (also called the "Deputy DU" attack) is a
UE-side attack that leverages security material exfiltrated via the [RRC
Sidechannel](rrc_sidechannel.md) attack to **actively transmit downlink traffic**
impersonating the gNB/DU. The attacker UE instantiates a **group** with the
victim's security context and uses the `group_dl_tx` pipeline to craft and
transmit DL-SCH (downlink shared channel) PDUs on the victim's CRNTI, using the
victim's PDCP/RLC keys and COUNT/SN state.

The injected traffic is ciphered and integrity-protected with the victim's keys,
making it indistinguishable from legitimate DU-originated traffic. The attack
allows the attacker to:

- Send forged RRC messages to the victim (e.g., RRCRelease, RRCReconfiguration).
- Forge higher-layer signalling (NAS, etc.) addressed to the victim.
- Disrupt or hijack the victim's connection.

## Why and How It Works

### Prerequisites: Leaked material and COUNT/SN continuity

The [RRC Sidechannel](rrc_sidechannel.md) exfiltrates K_GNB, PDCP configs, and
the victim's DL RLC/PDCP state. Crucially, the attacker also has access to the
victim's **DL RX PDCP and RLC** — from the [Eavesdrop](eavesdrop.md)
attack. These RX streams track the victim's **downlink COUNT and RLC SN**.

With this state, the attacker can:

1. Derive the same PDCP ciphering keys as the victim.
2. **Continue the PDCP COUNT and RLC SN forward** from where the victim's DL
   traffic is (the attacker has been eavesdropping on it).
3. Build new PDCP SDUs that will be **indistinguishable** from legitimate DU
   traffic to the victim's receiver.

### Crafting injected traffic

The `group_dl_tx` pipeline implements a "Deputy DU":

```
send_rrc(pdu) -> tx_pdcp (uses victim's K_GNB) -> tx_rlc -> DL-SCH MAC PDU -> transmit on victim's CRNTI
```

The TX PDCP is seeded with the victim's **current DL COUNT** from the RX PDCP
(eavesdropped). When new SDUs are injected, PDCP ciphers them with keys derived
from that COUNT, advancing COUNT forward. The RLC builds MAC PDUs from the
ciphered SDUs, and these PDUs are transmitted on the victim's CRNTI.

To the victim, the received DL PDU looks like a legitimate gNB transmission:

- Correct CRNTI (victim's own).
- Correctly ciphered (victim can decrypt with its K_GNB).
- Correct COUNT progression (attacker advanced it from the eavesdropped state).

### Why it succeeds

- The victim has no way to distinguish the attacker's PDCP-encrypted traffic from
  the DU's—they use the same key and algorithm.
- The COUNT is continuous from the victim's perspective: as long as the attacker
  has been eavesdropping on the victim's DL, it knows the next COUNT to use.
- The victim is not checking **who sent** the DL, only that it can be decrypted
  correctly.

## ZMQ Testbed Setup

### Combining attacker TX with DU DL

For the injected DL traffic to reach the victim in the ZMQ testbed, the attacker
UE's **TX output must be combined** with the DU's DL stream on a ZMQ sink that
delivers to the victim. This is necessary because:

- The DU is transmitting downlink continuously to multiple UEs.
- The attacker's injected DL must merge with the DU's legitimate DL so the victim
  sees both on its RX.
- In real RF, both signals would be on the same frequency and the victim's PHY
  would receive them together. In ZMQ, they must be explicitly combined.

### Current GRC implementation

In the testbed's GNU Radio flowgraph
srsran/config/multi_ue_scenario.py, the
attacker UE (`srsue-zmq-2`) exposes a dedicated DL-injection source
(`req_source_0_0_0`, ZMQ `srsue-zmq-2:2303`). That source is summed with the DU's
downlink in the per-victim adder blocks (`add_xx_1` / `add_xx_2`), whose other
input is the DU DL (`vxx_0_1`). Each adder's output drives a victim UE's **RX**
sink (`rep_sink_0` / `rep_sink_0_0`):

```python
# Per victim: DU DL + attacker DL injection -> victim RX
vxx_0_1           -> add_xx_1[0]   # DU downlink
req_source_0_0_0  -> add_xx_1[1]   # attacker DL injection (srsue-zmq-2:2303)
add_xx_1          -> rep_sink_0    # combined DL -> victim RX
```

So the victim receives the DU's legitimate downlink and the attacker's injected
downlink combined on its RX, exactly as the two signals would overlap on one
carrier in real RF.

## Limitations and Prerequisites

- **Continuous eavesdropping required**: The attacker must have an active [DL
  Eavesdrop](eavesdrop.md) group to track the victim's DL COUNT.
- **COUNT/SN continuity**: The attacker's TX must stay in sync with the victim's
  RX state. If the attacker injects too many PDUs or the victim receives other
  legitimate DL, COUNT may diverge.
- **Transmission capability**: The attacker must have PHY/MAC capable of
  transmitting on the victim's CRNTI at the correct time/frequency.
- **No integrity check**: PDCP has integrity protection (if configured), but it
  only protects against modification, not origin. The victim cannot detect that
  the message originated from the attacker rather than the DU.
- **GRC setup**: The attacker UE's DL TX must be combined with the DU's DL stream
  via an adder in the GRC setup, as currently implemented in `multi_ue_scenario.py`.

## Notes

- The attack is called **"Deputy DU"** because the attacker UE acts as an
  auxiliary downlink transmitter for the DU.
- This is an **active attack** (unlike eavesdropping), and transmissions are
  real-time.
- The victim perceives the forged messages as legitimate gNB traffic.
- Combined with forged RRCRelease or RRCReconfiguration, this enables
  **connection hijacking or disruption**.
