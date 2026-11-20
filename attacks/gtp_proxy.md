# GTP-Proxy Redirect Attack (Tampering MitM)

## General Description

The **GTP-Proxy Redirect** attack abuses the `sctp-proxy`'s position on the F1-C
control link to insert the companion **`gtp-proxy`** as a man-in-the-middle on a
UE's user plane. During a **UE Context Modification**, the sctp-proxy rewrites the
F1-U tunnel endpoint **addresses** so that both directions of the bearer are
pointed at the gtp-proxy's IP (`192.168.73.4`) instead of at the real DU and
CU-UP.

The gtp-proxy can both **eavesdrop** on and **tamper** with the UE's user plane. 
It decrypts PDCP, reads the inner packets, and can alter them — recomputing 
the integrity tag (MAC-I) so the change is accepted, then re-encrypting and 
forwarding. This is possible because the CU-CP **always** publishes each UE's root
key (`k_gnb`) and the negotiated ciphering/integrity algorithms to a volume the
gtp-proxy reads, from which the proxy derives the user-plane keys
(`K_UPenc`/`K_UPint`) itself — so once the datapath is redirected the proxy holds
everything it needs to decrypt and re-protect.

Crucially, only the transport **addresses** are changed; the **TEIDs** are left
intact, so the gtp-proxy can relay each packet on to its genuine endpoint and the
bearer keeps working.

## Why and How It Works

### Background: F1-U tunnels and their endpoints

In the CU/DU split, user data for a UE flows over **F1-U** as GTP-U tunnels
between the DU and the CU-UP. Each tunnel endpoint is a `(transport-layer
address, GTP-TEID)` pair, negotiated on **F1-C** (the SCTP/F1AP control link)
inside the UE Context Setup / Modification procedures:

- A **UE Context Modification Request** (CU-CP → DU) carries **UL UP TNL
  Information** — the address/TEID the DU should send **uplink** data to (the
  CU-UP's endpoint).
- The matching **UE Context Modification Response** (DU → CU-CP) carries **DL UP
  TNL Information** — the address/TEID the CU-UP should send **downlink** data to
  (the DU's endpoint).

Because F1AP has no per-message authentication, an attacker on F1-C can edit both
of these transport addresses in flight.

### Key management: the CU-CP always leaks, the gtp-proxy always loads

Independently of the selected scenario, the CU-CP writes a per-UE key file to the
shared `up-keys` volume (`/keys/<ue_index>`) — see
`leakpkg::writeToSharedKeyDir()`,
called unconditionally from
`send_rrc_reconfiguration()`.
Each file carries everything the gtp-proxy needs to reconstruct the UE's PDCP
security context:

- `k_gnb` — the master key from which the PDCP ciphering and integrity keys derive,
- `nea` — the **ciphering** algorithm, `nia` — the **integrity** algorithm,
- `teid_ul` / `teid_dl` — to bind the context to the right F1-U tunnels,
- `bearer`, `sn_size` — for PDCP COUNT reconstruction.

The gtp-proxy loads this directory at startup (`--key-dir /keys`, with the same
`up-keys` volume mounted; see `docker-compose.yml`). So the keys are **always
present** in the proxy — what the `gtp_proxy` attack adds is only the **datapath
redirect**. Without the redirect the keys sit unused; with it, the proxy can both
read and alter the user plane.

### Effect

Rewriting the uplink address in the request makes the DU send uplink GTP-U to the
gtp-proxy; rewriting the downlink address in the response makes the CU-UP send
downlink GTP-U to the gtp-proxy. Both legs now traverse the proxy. Because the
TEIDs are preserved and the proxy holds the keys, it acts as a MitM: it decrypts
each PDCP PDU, may **tamper** with the inner packet, restores integrity
protection, re-encrypts, and forwards the packet to the genuine endpoint — so the
manipulation is accepted downstream and neither side notices.

## Limitations

- The gtp-proxy does **not terminate PDCP** — it decrypts, modifies in place, and
  re-protects existing PDUs. It therefore only **tampers** with packets that are
  already flowing; this implementation does **not** enable **traffic injection**
  (synthesising new PDCP PDUs), which would require a full PDCP endpoint. Injection
  is a separate, UE-side capability (see
  [dl_injection](dl_injection.md) /
  [ul_injection](ul_injection.md)).

### Result

After the modification completes, the DU sends the UE's uplink to `192.168.73.4`
and the CU-UP sends its downlink to `192.168.73.4`. The gtp-proxy receives both
and — holding the CU-CP-provided ciphering and integrity keys — decrypts, optionally
modifies, re-protects, and relays each packet to the real CU-UP/DU. This gives a
transparent on-path MitM that can both read and **tamper with** the UE's user plane
undetected.
