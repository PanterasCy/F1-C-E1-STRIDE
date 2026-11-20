# UE Eavesdrop Attack (UE-Side Uplink + Downlink PDCP Decryption)

## General Description

The **Eavesdrop** attack is a UE-side attack executed by the malicious
`srsRAN-Modified-UE` that leverages security material exfiltrated via the [RRC
Sidechannel](rrc_sidechannel.md) attack to passively decrypt a victim UE's
PDCP-encrypted traffic in **both directions** — downlink and uplink — at the same
time. Using the leaked K_GNB, SRB IDs, and PDCP configurations, the attacker UE
instantiates a **group**: an independent PDCP/RLC stack configured with the
victim's security context. Downlink PDCP packets addressed to the victim's CRNTI
and uplink transport blocks decoded from the victim's PUSCH are both routed through
this group and decrypted with the victim's keys and COUNT state, exposing the
plaintext application data.

The attacker receives and decrypts passively; it does not transmit on the victim's
identity or modify traffic, and the victim and network remain unaware of the
interception.

This single scenario replaces the former separate `dl_eavesdrop` and `ul_eavesdrop`
scenarios: selecting `eavesdrop` registers both the DL and UL group callbacks.

## Why and How It Works

### Prerequisites: leaked material from RRC Sidechannel

The [RRC Sidechannel](rrc_sidechannel.md) attack exfiltrates:

- K_GNB — the victim's master secret for PDCP key derivation.
- SRB IDs — the signalling radio bearer list.
- PDCP configurations per DRB — ciphering algorithm, COUNT initialization, key
  derivation parameters.
- CRNTI — the victim's radio network temporary identifier for MAC routing.
- Master Cell Group — radio configuration needed for realistic operation.

With this material the attacker reconstructs the victim's PDCP decryption state
locally. Uplink and downlink share the same PDCP security context, so one leak
covers both directions.

### Building the eavesdrop group

The modified UE processes the leaked blob and instantiates a **group** — a separate
PDCP/RLC stack with the victim's ciphering context:

1. Extract the leaked binary from the RRC Setup's `late_non_crit_ext`.
2. Deserialize to recover K_GNB, PDCP configs, SRBs, CRNTI, MCG.
3. Build a `group_cfg_t` with the victim's parameters (`group_rnti` = victim CRNTI,
   `security.k` = victim K_GNB, `bearers[]` = victim per-DRB PDCP config).
4. Call `group_manager::create_group(cfg, dl_callback, ul_callback)`.

### Downlink leg

Downlink PDCP packets addressed to the victim's CRNTI arrive at the MAC layer. The
modified UE taps the MAC/RLC layer and routes packets matching the victim's CRNTI to
the group's RLC instead of the normal UE stack. The group's RLC delivers them to
PDCP, which applies the victim's keys to decrypt:

```
incoming DL PDCP PKT (CRNTI=victim)
  -> group RLC input
  -> group PDCP (decrypt with victim K_GNB)
  -> group dl_callback -> pcap / application handler
```

### Uplink leg

The attacker's PHY receives the victim's foreign PUSCH transport blocks directly
(on the second RX antenna / eavesdrop port; see ZMQ setup below). Each
successfully-decoded (CRC-pass) transport block is a MAC PDU, which the
`group_ul_demux` parser processes:

1. Parse the MAC PDU structure (`mac_sch_pdu_nr` / `mac_sch_subpdu_nr`).
2. Extract SDU subPDUs (ignoring control elements such as C-RNTI, BSR, PHR).
3. Forward each SDU to the group's UL RLC → UL PDCP, which decrypts with the
   victim's key and reconstructed COUNT, then delivers to the `ul_callback`.

### Why it works

PDCP ciphering is link-layer and applied per-bearer. Having learned the victim's
K_GNB via the sidechannel, the attacker derives the same per-bearer keys and
replicates the victim's PDCP COUNT state. PDCP decryption needs only key material,
algorithm, and COUNT — no handshake or authentication — so once the material is
known, decryption is deterministic in both directions.

## ZMQ Testbed Setup

### The FDD frequency-overlap issue in ZMQ

In real FDD, uplink and downlink use different frequencies. In the ZMQ testbed
frequency is virtualized — all signals go to ZMQ ports — so if the attacker received
DU downlink and victim uplink on one RX port they would overlap in the time domain
and interfere. The attacker's PHY cannot cleanly decode foreign PUSCH mixed with DL.

### Solution: separate RX port for victim UL

The attacker UE uses two RX antennas/ports, isolating the two signals:

1. **Antenna 0 (DL)**: DU → attacker downlink (normal connection).
2. **Antenna 1 (UL eavesdrop)**: victim uplink only (foreign PUSCH).

This is why the malicious UE runs with `nof_antennas = 2`; the PHY arg
`foreign_ul_eavesdrop` is enabled whenever `nof_antennas > 1`, and the group's UL
leg only functions when that second antenna is present.

### Current GRC implementation

In srsran/config/multi_ue_scenario.py the
victim UEs' uplink is combined and delivered to the attacker's eavesdrop antenna,
separate from the DU downlink path, so the two never overlap on one receiver. The
port stays open and samples are always received; the mode only gates whether the
eavesdrop processing runs (dormant for `none` / non-UE scenarios).

## Notes and Limitations

- The attack is **passive** in both directions: it receives and decrypts only; no
  transmission happens on the victim's identity or CRNTI.
- The group CRNTI must exactly match the victim's so MAC-layer filtering (DL) and
  foreign-PUSCH decode (UL) target the right packets.
- PDCP COUNT state must be initialized correctly from the leaked config; a wrong
  COUNT makes decryption fail silently or produce garbage.
- Foreign PUSCH reception is not a standard UE capability; it requires the PHY
  modifications and the dedicated eavesdrop RX antenna/port.
- The victim and network remain unaware; the attack leaves no audit trail.
- The traffic-injection scenarios reuse this group's RX PDCP/RLC for PDCP COUNT /
  RLC SN continuity ([dl_injection](dl_injection.md),
  [ul_injection](ul_injection.md)).
