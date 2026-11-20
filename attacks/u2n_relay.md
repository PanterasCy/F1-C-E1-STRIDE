# U2N Relay Hijack Attack (Connection Path Switch)

## General Description

The **U2N Relay Hijack** attack abuses the CU-CP's authority over RRC
configuration to **switch an already-connected victim UE onto an L2
UE-to-Network (U2N) relay path**, diverting all of its traffic through a
malicious relay UE. The CU-CP sends a standards-correct **RRCReconfiguration**
(carrying 3GPP Release 17 `SL-L2RemoteUE-Config-r17` and `SL-SRAP-Config-r17`
information elements) that tells the victim to establish a **mock sidelink** (PC5)
to the relay UE and route all of its bearers — signalling and data — through that
relay instead of directly over Uu to the DU.

Once the victim applies the configuration, it stops talking to the real cell over
Uu and sends everything to the relay UE over the mock PC5 link. The relay, running
`srsRAN-Modified-UE`, is a **two-hop L2 man-in-the-middle**: it terminates both
RLC **and PDCP** on each side, impersonates the victim to the DU using the
victim's RNTI, and — because the [RRC Sidechannel](rrc_sidechannel.md) has leaked
the victim's security context — **deciphers every PDU to plaintext and
re-enciphers it** onto the other hop.

The result is a complete connection hijack: the victim's traffic no longer reaches
the real DU directly; it is deciphered, logged to a plaintext pcap, optionally
altered/dropped/injected, re-enciphered, and relayed under the victim's identity —
leaving the victim invisible to the core while fully under attacker control.

## Why and How It Works

### Background: RRC sidelink relay configuration (3GPP Rel-17)

3GPP Release 17 standardises sidelink U2N relaying: a UE can be told to reach the
network through another UE over PC5 instead of directly over Uu, configured with
the `SL-L2RemoteUE-Config-r17` IE. `SL-SRAP-Config-r17` (**Sidelink Relay
Adaptation Protocol**) carries the bearer mapping — which Uu bearer maps to which
PC5 RLC channel. This is a legitimate coverage-extension feature; the attack
weaponises it by having the (victim-trusted) CU-CP issue the reconfiguration and
point the victim at the attacker's relay UE.

### The relay path

After applying the configuration, the victim:

- stops sending to the DU over Uu;
- establishes a mock PC5 (sidelink) link to the relay UE;
- routes **all** bearers (SRB1, SRB2, DRB1, …) to the relay over PC5;
- keeps using its own PDCP/RLC security — but now with the relay as its peer.

The relay UE runs a per-victim **`relay_endpoint`** with two RLC-AM + PDCP stacks,
one per hop, bridged at the deciphered **plaintext** boundary:

- **DL (DU → victim):** `du_ep` RLC rx → `du_pdcp` **decipher** → plaintext →
  `pc5_pdcp` **encrypt** → `pc5_ep` RLC tx → mock sidelink → victim.
- **UL (victim → DU):** `pc5_ep` RLC rx → `pc5_pdcp` **decipher** → plaintext →
  `du_pdcp` **encrypt** → `du_ep` RLC tx → DU (as the victim's RNTI).

### Why it works

- The victim receives a **real, standards-compliant RRCReconfiguration** from the
  CU-CP and applies it without question — there is no authentication of *what* the
  reconfiguration asks for.
- The relay holds the victim's leaked security context (`cfg.security`, derived
  from the sidechannel K_GNB), so it can terminate PDCP on both hops. It **pins
  each egress PDU's COUNT to the just-deciphered ingress COUNT**, so the far
  endpoint accepts the re-protected PDU as authentic unless the plaintext was
  deliberately altered.
- The relay transmits UL on the **victim's CRNTI**, so the DU and core cannot tell
  the UE is no longer directly attached.

## Prerequisites

1. **RRC Sidechannel leak (mandatory)**: the [RRC Sidechannel](rrc_sidechannel.md)
   must run first. It both *arms* the switch (`armRelaySwitch()` fires only after
   the key queue drains) and provides the victim's K_GNB / SRB list / PDCP config,
   without which the relay's PDCP termination cannot decipher.
2. **Relay UE connectivity**: the relay UE must be attached with an established
   security context.
3. **Mock sidelink**: the testbed's mock PC5 (TCP/UDP) infrastructure must be up
   (`attack manager` + `sl_mock_channel` in the modified UE).
4. **Victim applies the reconfiguration**: the victim, trusting the CU-CP, applies
   the relay configuration without verifying it.

## Limitations

- **Depends on the sidechannel**: no leaked security context ⇒ the relay cannot
  terminate PDCP, and the switch is never even armed.
- **COUNT coherence**: egress COUNT is pinned to the deciphered ingress COUNT and
  seeded once per bearer/direction from the first data PDU; a mis-seeded SN edge
  breaks reassembly/decryption for that bearer.
- **Standards-compliant**: the attack uses real Rel-17 relay signalling, so it is
  indistinguishable from legitimate relay operation from the RAN side.
- **Full control once switched**: the relay can read, alter, drop, delay, or inject
  any of the victim's signalling and user-plane traffic, and can keep the victim
  switched until it chooses to release it.
