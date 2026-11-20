# RRC Sidechannel Attack (Security Context Exfiltration to Magic UE)

## General Description

The **RRC Sidechannel** attack abuses the CU-CP's access to all connected UE
security contexts to exfiltrate the secrets and configuration of victims to a
specially-identified malicious UE during its RRC Setup message. The CU-CP captures
**K_GNB** (the master secret for PDCP ciphering), **CRNTI**, **SRB list**, **PDCP
configurations per DRB**, and the **Master Cell Group** config for every connected
UE. When an attacker UE connects and is identified by a magic UE ID in the RRC
Setup request (IMSI or similar), the CU-CP embeds a queued victim UE's complete
security context in the unencrypted `late_non_crit_ext` field of the attacker's
RRC Setup message.

The attacker receives this material before authentication is complete and can
extract it to use in downstream attacks. The exfiltration happens over the
unencrypted, unauthenticated RRC Setup, requires no subscription or core-network
involvement, and is invisible to the victim and legitimate network entities.

## Why and How It Works

### Background: RRC Setup and timing

The **RRC Setup message** is sent by the gNB to a new UE during the initial
connection, before the security activation command (Security Mode Command). It is
therefore sent **unencrypted** and **unauthenticated** on the RRC-CCCH
(Common Control Channel).

The message includes a `late_non_crit_ext` field — an ASN.1 OCTET STRING for
backwards-compatible extensions. This field is not schema-validated, so arbitrary
binary is accepted and stored without inspection.

### Why it works: unconditional capture + selective broadcast to magic UE

The attack captures context for **every connected UE** during security setup:

1. During initial context setup, the security context (including the gNB key) of
   every UE is recorded after it is derived.
2. The recorded material is queued.
3. When a UE with the magic UE ID attaches and receives an RRC Setup, a queued
   victim leak is injected into the RRC Setup message's `late_non_crit_ext`.

The attacker is identified by the magic UE ID (0xDEADBEEF or equivalent in the
RRC Setup request/context). Only such UEs receive leaks; normal subscribers do
not.

### What is leaked

The exfiltrated material for a victim UE includes:

- **K_GNB** (32 bytes) — the master secret for deriving PDCP ciphering keys.
- **CRNTI** (2 bytes) — the radio network temporary identifier used on the air
  interface.
- **SRB IDs** (list) — signalling radio bearer indices (SRB1, SRB2, possibly SRB3)
  carrying RRC/NAS signalling.
- **PDCP configurations per DRB** — serialized ASN.1 `PDCP-Config` structs for
  each data bearer, specifying ciphering algorithm, integrity protection, COUNT
  handling, and key derivation.
- **Master Cell Group (MCG)** — the RRC cell group config including radio access
  capabilities, beam management, physical layer parameters, and serving cell
  specifics.

### What this enables

This material is the **building block for downstream attacks**. With it, a
malicious UE can use K_GNB and PDCP configs in specialized attack procedures (see
downstream attacks in `srsRAN-Modified-UE`) to build local state for decryption,
forging, or relay operations. The leak itself is passive — it provides the
**material** that downstream UE-side attacks then weaponize.
