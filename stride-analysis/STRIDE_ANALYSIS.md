# STRIDE Analysis of a Compromised CU-CP (F1-C & E1)

A specification-level STRIDE analysis of what an attacker who **controls the
CU-CP** can do across the two RAN interfaces the CU-CP terminates toward the DU
and the CU-UP. The attacker is a **compromised-but-authorised CU-CP** that
abuses legitimate, specification-conformant procedures (no malformed messages,
no broken crypto).

STRIDE is scored **per procedure** in the tables below. Composite attacks that
chain several procedures — and may need both interfaces or an auxiliary rogue
UE — are **not procedures** and are therefore not scored as rows; they are
described as derived chains in **§3**.

> Scope & ethics: this is a defensive consequence analysis. It characterises
> what legitimate procedures permit; it is not a construction or deployment
> guide. Any validation must be in an isolated, authorised testbed.

## Attacker model

In control of the CU-CP, the attacker holds the position of a legitimate,
authenticated endpoint of **E1** (→CU-UP) and **F1-C** (→DU). Having compromised
its host, it may also run arbitrary code on the CU-CP alongside the network
function. Since transport security terminates at this endpoint, it observes all
E1 and F1-C signalling in plaintext. It can initiate and answer any E1AP and
F1AP procedure the CU-CP participates in, in any order and at any rate, and
choose any valid value for their information elements. It can keep state across
procedures and across both interfaces, and thus combine procedures on E1 and
F1-C within a single attack. Because the CU-CP establishes the security context
of the served UEs, it also holds the key material provisioned for user-plane
protection.

We restrict the attacker to **specification-conformant behaviour**: only
syntactically and semantically valid messages, with no malformed input and no
reliance on implementation vulnerabilities, so that the findings hold for any
compliant implementation. The CU-CP also terminates **NG** (→AMF); we exclude it
to keep every finding attributable to E1 and F1-C.

*Deployment precondition.* The user-plane relay additionally requires the
attacker endpoint to be reachable from the F1-U segment. Interface segmentation
can prevent it even when the tunnel information is manipulable, so a relay
endpoint must sit inside the F1-U segment.

## STRIDE legend

`✓` applies · `—` not applicable.

Category meaning (consequence-based — modifying a message is *not* itself a
finding; the resulting consequence is):

- **S Spoofing** — an entity accepts an attacker action/state/identity as a legitimate entity's.
- **T Tampering** — network/entity deviates from intended behaviour through modified state/data.
- **R Repudiation** — an action cannot be reliably attributed to its performer (audit trail absent).
- **I Information Disclosure** — an information-access boundary is crossed.
- **D Denial of Service** — a service is degraded/interrupted/prevented.
- **E Elevation of Privilege** — an entity gains capabilities/authority it is not authorised to hold.

**Effect of the underlying implementation.** Every mark follows from the
3GPP-specified behaviour of the procedure, so the findings hold for any
compliant implementation. The *severity* of some effects, however, can vary
with the implementation — for example, how much a given CU-UP degrades under
sustained, high-rate tracing or other resource-consuming requests depends on
its resource limits and scheduling, even though nothing in the specification
prevents the attack itself.

---

## Findings overview (per procedure)

STRIDE is a per-procedure method, so the table scores **procedures only**, one
table for both interfaces. The composite attacks (relay, TEID switching,
radio-assisted relay) are **not procedures** and are therefore not rows; their
STRIDE categories are carried by the procedures that enable them (marked `*`),
and the attacks themselves are described as derived chains in §3. Explanations
per row follow in §1 (F1-C) and §2 (E1); the derived attacks in §3.

| Scope | Procedure | Clause | S | T | R | I | D | E | Impl. | Cfg. | Res. |
|---|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| F1-C | F1 Setup | 8.2.3 | ✓ | — | — | ✓ | ✓ | — |  |  |  |
| F1-C | F1 Removal | 8.2.8 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Reset | 8.2.1 | — | — | — | — | ✓ | — | † |  |  |
| F1-C | gNB-DU Configuration Update | 8.2.4 | ✓ | — | — | ✓ | ✓ | — |  |  |  |
| F1-C | gNB-CU Configuration Update | 8.2.5 | ✓ | — | — | ✓ | ✓ | — |  |  |  |
| F1-C | System Information Delivery | 8.6.1 | — | — | — | ✓ | — | — |  |  |  |
| F1-C | Write-Replace Warning | 8.5.1 | ✓ | — | — | ✓ | ✓ | — |  |  |  |
| F1-C | PWS Cancel | 8.5.2 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Network Access Rate Reduction | 8.2.9 | — | ✓ | — | — | ✓ | — |  |  |  |
| F1-C | Resource Status Reporting Initiation | 8.2.10 | — | — | — | — | ✓ | — |  |  | ✓ |
| F1-C | DL RRC Message Transfer | 8.4.2 | — | — | — | ✓ | — | — | † |  |  |
| F1-C | UE Context Setup * | 8.3.1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ |  |
| F1-C | Broadcast Context Setup | 8.14.1 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Multicast Context Setup | 8.14.6 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | UE Context Modification * | 8.3.4 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | † | ✓ |  |
| F1-C | Broadcast Context Modification | 8.14.4 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Multicast Context Modification | 8.14.9 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | UE Context Release | 8.3.3 | — | — | — | ✓ | ✓ | — | † |  |  |
| F1-C | Broadcast Context Release | 8.14.2 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Multicast Context Release | 8.14.7 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Multicast Distribution Setup | 8.14.10 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Paging | 8.7.1 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Multicast Group Paging | 8.14.5 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Trace Start | 8.8.1 | — | — | — | ✓ | ✓ | — |  |  | ✓ |
| F1-C | PRS Configuration Exchange | 8.13.17 | — | — | — | — | ✓ | — |  |  |  |
| F1-C | Positioning Measurement | 8.13.3 | — | — | — | — | ✓ | — |  |  | ✓ |
| F1-C | E-CID Measurement Initiation | 8.13.12 | — | — | — | — | ✓ | — |  |  | ✓ |
| F1-C | Positioning Assistance Information Control | 8.13.1 | — | — | — | ✓ | — | — |  |  |  |
| F1-C | Positioning System Information Delivery | 8.13.20 | — | — | — | ✓ | — | — |  |  |  |
| F1-C | PDC Measurement Initiation | 8.15.1 | — | — | — | — | ✓ | — |  |  | ✓ |
| E1 | Reset | 8.2.1 | — | — | — | — | ✓ | — | † |  |  |
| E1 | gNB-CU-UP E1 Setup | 8.2.3 | — | — | — | — | ✓ | — | † |  |  |
| E1 | gNB-CU-CP E1 Setup | 8.2.4 | — | — | — | — | ✓ | — | † |  |  |
| E1 | gNB-CU-CP Configuration Update | 8.2.6 | — | — | — | — | ✓ | — |  |  |  |
| E1 | gNB-CU-UP Configuration Update | 8.2.5 | — | — | — | — | ✓ | — |  |  |  |
| E1 | E1 Release | 8.2.7 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Resource Status Reporting Initiation | 8.2.9 | — | — | — | — | ✓ | — | † |  | ✓ |
| E1 | Bearer Context Setup † | 8.3.1 | — | — | — | — | ✓ | — | † |  | ✓ |
| E1 | Bearer Context Modification * | 8.3.2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | † | ✓ |  |
| E1 | Bearer Context Modification Required | 8.3.3 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Bearer Context Release | 8.3.4 | — | — | — | — | ✓ | — | † |  |  |
| E1 | Trace Start | 8.4.1 | — | — | — | ✓ | ✓ | — |  |  | ✓ |
| E1 | IAB UP TNL Address Update * | 8.5.1 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ |  |
| E1 | IAB PSK Notification ‡ | 8.5.2 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Broadcast Bearer Context Setup † | 8.6.1.1 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Broadcast Bearer Context Modification * | 8.6.1.2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ |  |
| E1 | Broadcast Bearer Context Release | 8.6.1.4 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Multicast Bearer Context Setup | 8.6.2.1 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Multicast Bearer Context Modification * | 8.6.2.2 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✓ |  |
| E1 | Multicast Bearer Context Release | 8.6.2.4 | — | — | — | — | ✓ | — |  |  |  |
| E1 | Broadcast Bearer Context Modification Required | 8.6.1.3 | — | — | — | — | — | — |  |  |  |
| E1 | Multicast Bearer Context Modification Required | 8.6.2.3 | — | — | — | — | — | — |  |  |  |

The composite attacks (bidirectional user-plane relay, GTP TEID switching,
UE-based eavesdropping/injection, U2N relay) are **not procedures** and are
therefore **not scored as rows**. They are chains of the `*`-marked procedures
above; their STRIDE categories follow from those procedures and the attacks are
described in §3.

\* The procedure forwards or provisions a user-plane tunnel endpoint or key;
abusing one redirects or exposes a single direction of the user plane (uplink
via F1-C, downlink via E1). Chaining them yields the composite relay (§3), which
can decrypt, modify, inject, and drop traffic in both directions.
‡ Supplying a PSK the attacker knows lets the IAB relay complete IPsec, so the
conditional T/R/I of IAB PSK Notification are counted with IAB UP TNL Address Update.

**Clause** column: the defining 3GPP clause for each procedure — F1-C
procedures are in TS 38.473 (F1AP) and E1 procedures in TS 37.483 (E1AP),
clause numbering as of **Rel-19**. A slash lists the two clauses of a paired
procedure (e.g. the gNB-CU and gNB-DU variants of Configuration Update). Some
procedures exist only from a later release than others (for example F1 Removal
is Rel-19, not Rel-18), so the table follows the latest release for a single
consistent numbering.

**Impl.** column: `†` marks procedures exercised by an attack that was
implemented and validated in a testbed — the Reset and resource-based DoS, the
RRC side-channel and context manipulation, the user-plane relay, GTP TEID
switching, UE-based eavesdropping and injection, and the U2N relay.

**Cfg.** column: `✓` marks procedures whose attack **feasibility depends on the
network configuration**, rather than following unconditionally from the
specification. These are the user-plane relay procedures, namely UE Context
Setup/Modification, Bearer Context Modification (and its broadcast/multicast
variants), and IAB UP TNL Address Update, whose relay role requires the
compromised CU-CP to reach the F1-U endpoints. Correct midhaul segmentation
removes that reachability. Even then the boundary is broken through the U2N
relay (§3), which needs an attacker-controlled UE instead.

**Res.** column: `✓` marks procedures whose attack **consumes resources at its
target, so its impact is implementation-specific**. These are the resource-based
denial-of-service procedures, namely Resource Status Reporting, Trace Start, the
positioning and PDC measurement procedures, and Bearer Context Setup. Nothing in
the specification prevents the attack, but how badly it degrades a given target
depends on that target's resource limits and scheduling.

---

## Implemented attacks (distinct from findings)

A **finding** is a single (procedure, STRIDE category) cell in the table above,
of which there are many. An **attack** is a concrete exploit built from one or
more findings and realized in a testbed. The two counts differ because several
attacks reuse the same procedure (many ride Bearer Context Modification), some
attacks chain several procedures (the user-plane relay, GTP TEID switching, the
U2N relay), and some act at the Uu radio layer and abuse no E1/F1AP procedure at
all (eavesdropping, traffic injection). The `†` marks in the findings table
therefore tag the **procedures** these attacks exercise, not the attacks
themselves.

Across the two testbeds, **18 attack implementations were validated** (10 over
F1-C, 8 over E1), which collapse to **14 distinct attacks** once the four
realized on both interfaces (Reset DoS, Context Release DoS, endpoint
black-holing, and the user-plane relay) are counted once. One further mechanism
(E1 interface exhaustion via Resource Status Reporting) was only analytically
estimated, **not conclusively validated**, and is excluded.

The 14 split by **attacker model**: **8 need only the compromised CU-CP**, while
**6 additionally require an attacker-controlled UE** (or radio equipment). This
matters because the paper's core threat model is the compromised CU-CP alone —
the second group is a stronger attacker and belongs to the real-world /
segmentation-defeating discussion.

### Group A — the compromised CU-CP alone (no extra UE): 8 distinct, 12 implementations

| # | Attack | Scope / effect | Interface → procedure abused | STRIDE |
|---|---|---|---|:-:|
| 1 | Reset DoS | cell-wide | F1-C → Reset; E1 → Reset | D |
| 2 | Context Release DoS | targeted UE | F1-C → UE Context Release; E1 → Bearer Context Release | D |
| 3 | E1 Setup blocking | cell-wide | E1 → gNB-CU-UP / gNB-CU-CP E1 Setup | D |
| 4 | CU-UP resource exhaustion | component crash | E1 → Bearer Context Setup (flood) | D |
| 5 | Endpoint black-holing | targeted UE | F1-C → UE Context Modification (UL); E1 → Bearer Context Modification (DL) | D |
| 6 | Security-context misconfiguration | targeted UE | E1 → Bearer Context Modification (keys) | D |
| 7 | Bearer context suspension | targeted UE | E1 → Bearer Context Modification (status) | D |
| 8 | User-plane relay (F1-U MitM) | full MitM | F1-C → UE Context Setup/Mod. (UL) + E1 → Bearer Context Modification (DL) | S T R I D E |

Rows 1, 2, 5, 8 are implemented on both interfaces (2 implementations each), so
this group is **12 implementations, 8 distinct attacks**.

### Group B — additionally require an attacker-controlled UE: 6 distinct, 6 implementations

| # | Attack | Scope / effect | Interface → procedure abused | STRIDE | Extra UE for |
|---|---|---|---|:-:|---|
| 9 | U2N relay | full MitM | F1-C → DL RRC Message Transfer (RRCReconfiguration) | S T R I D E | attacker-controlled relay UE the victim is steered onto |
| 10 | GTP TEID switching | charging fraud | F1-C → UE Context Modification + E1 → Bearer Context Modification | S I D | malicious UE whose traffic is billed to the victim |
| 11 | RRC security-context side-channel | context exfiltration | F1-C → DL RRC Message Transfer (RRCSetup) | I R | attacker UE that receives the leaked context |
| 12 | Eavesdropping | passive intercept | Uu (radio) | I R | attacker UE/receiver |
| 13 | Uplink traffic injection | UE impersonation | Uu (overshadowing) | S R D E | attacker radio |
| 14 | Downlink signaling injection | forced re-registration | Uu (forged RRCRelease) | S T R D E | attacker radio |

All six are single-interface, so this group is **6 implementations, 6 distinct
attacks**. Together: 12 + 6 = **18 implementations**, 8 + 6 = **14 distinct**.

---

## 1. F1-C (F1AP) — per-procedure findings

**F1 Setup — S, I, D.** The CU-CP can reject the DU's `F1 SETUP REQUEST`, or
omit/alter the *Cells to be Activated List*, preventing the DU or specific
cells from operating (**DU-/cell-wide DoS**). It can manipulate SIB content it
supplies: changing the *PLMN Identity* makes UEs select the wrong operator
(**Spoofing** + cell DoS), and arbitrary bytes can be embedded in syntactically
valid SIB fields (e.g. SIB5 `lateNonCriticalExtension`) to broadcast CU-CP-held
secrets over the air (**Information Disclosure**). Duplicate *Physical Cell
Identity* causes PCI confusion and radio-link failure (cell DoS).

**F1 Removal — D.** Repeatedly tearing down the F1-C instance forces constant
re-establishment, disrupting all UEs on the DU (**DU-wide DoS**).

**Reset — D.** Repeated `RESET` releases the radio resources of targeted (or
all) UE contexts, forcing re-access (**UE-specific and DU-wide DoS**).

**gNB-CU/gNB-DU Configuration Update — S, I, D.** Carries the same SIB-based
Spoofing/Information-Disclosure/DoS vectors as F1 Setup (same IEs). Adds *Cells
to be Deactivated* / *Cells to be Barred* (cell DoS) and removal of the sole TNL
association, cutting F1-C transport (**DU-wide DoS**).

**System Information Delivery — I.** Triggers broadcast of CU-CP-crafted SIBs,
realising the SIB covert-exfiltration channel over the radio interface.

**Write-Replace Warning — S, I, D.** Broadcast fraudulent public warnings
attributed to a trusted authority (**Spoofing**); alter an existing warning's
area/content to mislead (cell DoS); hide data inside a test warning disguised as
a legitimate public-warning broadcast (**Information Disclosure**).

**PWS Cancel — D.** Cancel all warning broadcasts in controlled cells, denying
the emergency public-warning service (cell DoS).

**Network Access Rate Reduction — T, D.** Set access-rate reduction to the
maximum (99) on a cell to block access (cell DoS); causing legitimate access to
be rejected is also classified **Tampering**.

**Resource Status Reporting — D.** Configure maximally populated, high-frequency
resource status updates to load the F1-C interface and DU (**DoS**).

**DL RRC Message Transfer — I.** Deliver RRC toward a target that need not be a
valid subscriber, pushing information beyond the intended network boundary
(**Information Disclosure**).

**UE Context Setup — S, T, R, I, D, E.** Establishes bearers, security and F1-U (GTP)
tunnel information. By exploiting PDCP duplication or manipulating F1-U/GTP
tunnel information, the CU-CP can **eavesdrop uplink user-plane traffic**
(Information Disclosure), cause a UE-specific DoS, and obtain user-plane access
it is not meant to have (**Elevation of Privilege**, since PDCP terminates at the
CU-UP). Bearer/config manipulation is **Tampering**. F1-C alone also enables an
**uplink MitM**: because GTP tunnel information is asymmetric, the CU-CP can point
the DU's uplink at its own endpoint, terminate PDCP, and decrypt, modify,
re-encrypt and inject uplink traffic (S, T, I, E), plus unreliable downlink
injection via an extra tunnel (T). This is the F1-C **unidirectional relay**; the
bidirectional relay additionally needs E1 (§3). **Spoofing** applies because
redirecting the DU's uplink to the attacker's endpoint impersonates the CU-UP,
and UE Context Setup already enables this, as it is the procedure that makes the
relay possible in the first place.

**Broadcast / Multicast Context Setup — D.** Abusing the MBS Service Area denies
MBS communication in targeted cells (DoS).

**UE Context Modification — S, T, R, I, D, E.** The superset of UE Context Setup
applied mid-session: modify GTP tunnel information, security configuration or
bearers to eavesdrop/inject, misroute (**Tampering**), enable services the UE is
not authorised for (e.g. sidelink/A2X — **Elevation of Privilege**), or deny
service. Also supplies injection points (e.g. *CU to DU RRC Information*) usable
with the trace mechanism for exfiltration.

**UE Context Release — I, D.** Releasing a UE's context and radio resources denies
service (**DoS**). The release command can also include an RRC container delivered
to the UE over the air, giving the CU-CP the same covert exfiltration channel as
DL RRC Message Transfer (**Information Disclosure**). Through it the CU-CP can
embed CU-CP-held data, such as a victim's user-plane keys, and push it across the
RAN boundary to an attacker-controlled receiver.

**Broadcast / Multicast Context Release — D.** Releasing MBS contexts denies MBS
service (DoS).

**Multicast Distribution Setup — D.** Abuse of F1-U multicast bearer setup → DoS.

**(Multicast Group) Paging — D.** Paging abuse → DoS.

**Trace Start — I, D.** The CU-CP can direct trace reports to an endpoint
outside the operator's security boundary and embed attacker-controlled data in
UE-associated F1AP messages, exfiltrating it without a direct cross-boundary
connection (**Information Disclosure**). Shortest collection/reporting periods
across many UEs impose a heavy DU measurement-processing load (**DoS**).

**PRS Configuration Exchange — D.** Requesting PRS transmissions that occupy up
to ~42% of the downlink time-frequency resources on arbitrary TRPs is a
**cell-wide DoS**.

**Positioning Measurement / E-CID Measurement Initiation — D.** Periodic
measurement configuration floods the DU with measurement work (**DoS**).

**Positioning Assistance Info Control / Positioning SI Delivery — I.**
Broadcasting positioning system information to UEs provides a covert channel from
the CU-CP to UEs (**Information Disclosure**).

**PDC Measurement Initiation — D.** Periodic PDC reporting at the minimum 80 ms
period across up to 65 536 UEs can force on the order of 8×10⁵ report messages
per second — a **DU-wide DoS**.

---

## 2. E1 (E1AP) — per-procedure findings

The per-procedure analysis marks a category `✓` where it applies. The dominant
consequence is **DoS**. Procedures that carry the
**downlink** tunnel address (Bearer Context Modification, Broadcast/Multicast Bearer Context
Modification, IAB UP TNL Address Update) additionally yield a **unidirectional
downlink relay** through E1 alone. Procedures that only carry the uplink
address (Bearer Context Setup, Broadcast Bearer Context Setup) contribute to the relay
only in combination with F1-C; they show DoS only in the table, and their relay role is
counted with the bidirectional relay (§3).

**Reset — D.** Resetting bearer contexts forces their release at the CU-UP
(resource release → DoS).

**E1 Setup — D.** Rejecting/blocking E1 setup or supplying a misconfigured
endpoint prevents the E1 association from coming up (**E1-connection DoS** /
request blocking).

**gNB-CU-CP / gNB-CU-UP Configuration Update — D.** Endpoint misconfiguration
disrupts the E1 connection between CU-CP and CU-UP (**DoS**).

**E1 Release — D.** Releasing the E1 association tears down the CU-CP↔CU-UP link
(**DoS**).

**Resource Status Reporting (Initiation) — D.** Configuring many reporting
sessions with all reportable values at maximum frequency strains the CU-UP and
the E1 interface (resource exhaustion → **DoS**).

**Bearer Context Setup — D (+ relay entry).** Confirmed: resource exhaustion, UP
tunnel endpoint misconfiguration, security-context key manipulation and bearer
configuration manipulation all deny service. The CU-UP returns the **uplink**
tunnel address in its response; the CU-CP can replace it before forwarding it to
the DU — but that forwarding happens on F1-C. The uplink half of the relay is
therefore an F1-C act (§1, UE Context Setup); this procedure's relay role is
counted with the bidirectional relay (§3), not in this table.

**Bearer Context Modification — S, T, R, I, D, E.** As Setup,
mid-session. It carries the DU's **downlink** tunnel address to the CU-UP, so E1
alone lets the CU-CP insert itself into the downlink: it receives the CU-UP's
downlink traffic, decrypts it with the UP keys it already provisions, can modify,
drop or inject, re-protects it and forwards it to the DU (the downlink half of the relay; the same reasoning applies to the Multicast Bearer Context Modification variant). **S** impersonates the DU toward the CU-UP; **T** modifies/injects
with valid integrity; **I** reads plaintext downlink UP; **E** the CU-CP takes on
UP processing; **D** drop/scramble, plus the original DoS vectors; **R** injected
own traffic carries valid per-leg PDCP COUNTs and is attributed to the UE.
Combined with the uplink half via F1-C, it becomes the bidirectional relay (§3).

**Bearer Context Modification Required — D.** CU-UP-initiated variant; bearer
configuration manipulation denies service.

**Bearer Context Release — D.** Releasing a UE's bearer context prevents it from
transmitting until a new PDU session is established (**UE DoS**).

**Trace Mechanism — I, D.** The CU-CP chooses the Trace Collection Entity
address and can exfiltrate trace data to an attacker endpoint (**Information
Disclosure**); nothing in the specification limits the number or rate of
concurrent trace sessions, so sustained tracing strains the CU-UP (**DoS**).
How severe that strain is depends on the implementation's resource limits.

**IAB UP TNL Address Update — S, T, R, I, D, E.** Updating the IAB
UP tunnel address misconfigures the tunnel (**DoS**), or inserts a relay on the IAB UP path in the same way as Bearer Context
Modification (unidirectional, E1 alone).

**IAB PSK Notification — D (+ conditional T/R/I).** Misconfiguring the PSK
breaks the IAB IPsec session (key-manipulation **DoS**). The conditional T/R/I
are not a separate attack: supplying a PSK the attacker knows lets the IAB relay
above complete the IPsec handshake. They are counted with that relay.

**Broadcast Bearer Context Setup — D (+ relay entry).** Broadcast counterpart of Bearer
Context Setup (no security context). As in the unicast case, the uplink address
reaches the DU only via F1-C, so its relay role is counted in §3.

**Broadcast / Multicast Bearer Context Modification — S, T, R, I, D, E.**
Broadcast/multicast counterparts of Bearer Context Modification; they carry the
downlink address and yield a unidirectional downlink relay affecting every UE
receiving the MBS session. No security context is involved, so no key handling is
needed. The same mechanism is scored identically for the broadcast and multicast variants.

**Multicast Bearer Context Setup — D.** Unlike the unicast and Broadcast variants, the CU-UP
returns no tunnel address, so there is no relay entry point;
resource exhaustion and configuration manipulation remain.

**Broadcast / Multicast Bearer Context Release — D.** Releasing MBS bearer contexts denies the
corresponding service.

**Broadcast / Multicast Bearer Context Modification Required — no findings.**

---

## 3. Derived attacks (composite, not scored as procedures)

Having enumerated the per-procedure threats above, we build the composite
attack. The bidirectional user-plane relay below is a **chain of the procedures
scored above**, not a procedure itself, so STRIDE is not scored on it directly;
its categories follow from the `*`-marked procedures it combines. The attacker
deploys the relay to fully intercept the victim's user-plane traffic, and this
needs **no attacker-controlled UE**, as the relay already observes and rewrites
the traffic it carries.

Two further attacks additionally require an **attacker-controlled UE** and are
therefore presented in the paper rather than scored here. **GTP TEID switching**
for charging fraud reuses the tunnel-provisioning procedures to account the
attacker UE's traffic to a victim, and the **UE-to-Network (U2N) relay**
re-establishes the man-in-the-middle when the midhaul is **segmented** so that
the compromised CU-CP cannot reach the user-plane transport directly.

**Bidirectional user-plane relay — S, T, R, I, D, E.**

The CU-CP forwards tunnel addresses between the DU and the CU-UP, but each
direction travels over a different interface: the CU-UP's **uplink** address
reaches the DU via F1-C (UE Context Setup/Modification), and the DU's
**downlink** address reaches the CU-UP via E1 (Bearer Context Modification).
Rewriting either one with spec-conformant IEs and handling the redirected traffic
on the CU-CP's own host yields a **unidirectional relay** on that interface;
rewriting both at once yields the **bidirectional** relay, which is why it needs
F1-C and E1 together.

By making all of a UE's user-plane traffic transit an attacker endpoint, and
because the CU-CP derives the UP security material, the attacker can extract the
key-stream inputs (UP key, PDCP COUNT, direction, bearer ID) and **decrypt,
re-encrypt, inject, modify and drop** traffic in both directions while producing
valid integrity tags.
- **S** impersonates DU↔CU-UP; **T** modifies/injects with valid MAC; **I** reads
  plaintext UP; **D** drops/scrambles; **E** the CU-CP assumes the CU-UP's
  user-plane role.
- **R** the relay injects its own traffic with valid per-leg PDCP COUNTs, so the
  injected packets carry the UE's cryptographic provenance and are attributed to
  the UE rather than to the attacker.

---

## 4. Classification notes

- **Consequence-based scoring.** Modifying a message is not itself a finding; the
  resulting consequence is. A category is scored only where the consequence goes
  beyond what the CU-CP may legitimately do in its role.
- **Relay Repudiation.** The relay is scored S, T, R, I, D, E. Because it holds
  the UP keys and the cleartext PDCP sequence numbers, it can inject its own
  traffic with valid per-leg PDCP COUNTs; the injected packets carry the UE's
  cryptographic provenance and are attributed to the UE, so the relay repudiates
  the traffic it originates.
- **Key handling.** Key destruction or manipulation is **DoS**; reusing keys to
  decrypt user data is **Information Disclosure**.
- **Unidirectional vs. bidirectional relay.** The uplink tunnel address reaches
  the DU only via F1-C and the downlink only via E1, so each interface alone gives
  a unidirectional relay; combining both gives the bidirectional relay.
- **Bearer Context Setup variants.** Multicast Bearer Context Setup returns no UP
  tunnel address, so it has no relay entry point; the unicast and broadcast
  variants return the uplink address, whose relay role is realised through F1-C.
- **IAB and MBS** procedures are in scope on E1.
- **Notation.** `✓` = applies, `—` = not applicable.

## 5. Coverage gap

A compromised CU-CP also terminates **NG (NGAP)** toward the AMF, which is not
analysed here and is the largest remaining surface (core signalling, NAS relay,
mobility). Attack chains that additionally involve an attacker-controlled UE are
presented in the paper.

---

*Specification references: F1AP — 3GPP TS 38.473; E1AP — 3GPP TS 37.483.*
