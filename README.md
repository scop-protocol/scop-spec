<div align="center">
  <a href="https://scop-protocol.github.io/"><img src="./docs/assets/scop-icon.svg" width="88" height="88" alt="SCOP — Hexagonal shield intersecting three capability rings" /></a>

  <h1>SCOP</h1>

  <p>
    <strong>Sovereign Capability &amp; Session Handshake Protocol</strong><br />
    <em>One Identity. Your Rules. Zero Central Middlemen.</em>
  </p>

  <p>
    <a href="./SPEC.md"><img src="./docs/assets/badge-version.svg" height="22" alt="Standard: v1.0" /></a>
    <a href="./schemas/scop-context.json"><img src="./docs/assets/badge-namespace.svg" height="22" alt="Vocab: w3id.org/scop/ns#" /></a>
    <a href="./schemas/"><img src="./docs/assets/badge-schemas.svg" height="22" alt="Schemas: JSON Schema 2020-12" /></a>
    <a href="./vectors/handshake-conformance-vectors.json"><img src="./docs/assets/badge-vectors.svg" height="22" alt="Conformance: 9 Test Vectors" /></a>
    <a href="./LICENSE"><img src="./docs/assets/badge-license.svg" height="22" alt="License: OWFa 1.0 &amp; Apache-2.0" /></a>
  </p>

  <p>
    <a href="https://scop-protocol.github.io/"><strong>Live&nbsp;Showcase&nbsp;&amp;&nbsp;Simulator</strong></a>&nbsp;&middot;
    <a href="./SPEC.md"><strong>Normative&nbsp;Spec</strong></a>&nbsp;&middot;
    <a href="./schemas/"><strong>JSON&nbsp;Schemas</strong></a>&nbsp;&middot;
    <a href="./vectors/handshake-conformance-vectors.json"><strong>Test&nbsp;Vectors</strong></a>&nbsp;&middot;
    <a href="./docs/adr/README.md"><strong>Architecture&nbsp;ADRs</strong></a>&nbsp;&middot;
    <a href="./AGENTS.md"><strong>Agent&nbsp;&amp;&nbsp;SDK&nbsp;Guide</strong></a>
  </p>
</div>

---

## Overview

**SCOP** (*Sovereign Capability & Session Handshake Protocol*) is an open, decentralized, end-to-end proof-of-possession discovery and capability-negotiation standard (`v1.0`). It enables a **Calling Entity** (autonomous AI agent, client application, M2M peer, or federated bridge) to negotiate a context-adapted communication, tool-execution, or social-persona session with a **Principal** (person, vehicle, home hub, or edge node) **without central registries, intermediary lookup tokens, or personal-data brokers**.

Instead of static, all-or-nothing OAuth grants, every SCOP handshake computes the live intersection of three sovereign domains across a deterministic five-stage pipeline:

$$
\text{Effective Endpoints} = \text{Pod Policy (Who/When)} \cap \text{Device Hardware and Safety Interlocks (Where)} \cap \text{Caller Protocols (How)}
$$

> [!IMPORTANT]
> **Continuous Safety Precedence & Anti-Stalking Privacy:** Fail-closed physical safety interlocks (such as suppressing `webrtc-video` and terminating active video within `1s` when a vehicle shifts into motion) deterministically override every caller trust tier—including `InnerCircle`. Conversely, unauthenticated or `Unknown`-tier responses omit `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri` to prevent presence stalking.

---

## Core Architectural Pillars

| # | Architectural Pillar | Wire Mechanism & Standards | Security, Safety & Privacy Guarantee |
| :-: | :--- | :--- | :--- |
| **1** | **Direct Self-Sovereign Discovery** | Principal HTTPS WebID RDF (`scop:gatekeeper`) with multi-tenant-safe `GET /.well-known/scop` fallback | Zero central directory servers or lookup tokens; strict byte-identical `principal_webid` verification blocks cross-tenant hijacking. |
| **2** | **User-Controlled Solid Pod Sovereignty** | `/profile/gatekeeper.json` & `/profile/projections/<plugin>.json` governed by W3C Solid ACP/WAC | Trust tiers, availability modes, IANA timezone schedules, guest overlays, and unlinkable social personas remain under user ownership. |
| **3** | **Five-Stage Intersection & Safety Precedence** | `Tier -> Mode -> GuestOverlay -> SafetyGuards -> CallerProtocols` ([`SPEC.md` §3](./SPEC.md)) | Physical hardware safety interlocks override all caller tiers; `Unknown` responses redact live telemetry and privileged hypermedia links. |
| **4** | **End-to-End Cryptographic Proof-of-Possession** | W3C Solid-OIDC (`solid:oidcIssuer`) + RFC 9449 DPoP + `SCOPSessionJWT` (`typ: "scop-session+jwt"`) | Both Step 2 (`POST <gatekeeper_uri>`) and Step 3 (`POST <endpoints[i].uri>`, WHIP/WHEP, ACE-OAuth CoAP) enforce asymmetric sender constraint. |
| **5** | **Capability-Bound Hypermedia & Epoch Recovery** | Flat `@id` `*_uri` fields in [`scop-context.json`](./schemas/scop-context.json) paired with RFC 8288 `Link` headers | Eliminates URI string concatenation, forbids `3xx` DPoP redirect leaks, and enables sub-second `409 epoch_revoked` re-negotiation via `renegotiate_uri`. |
| **6** | **Server-Enforced Zero-Trace Guest Roaming** | `device_trust: "ephemeral_guest"`, RFC 8628 + FIDO2/SAS proximity, `DELETE <guest_session_uri>` | Non-extractable RAM-only keys on borrowed hosts, server-side vault suppression (`suppressedTiers`), and instant local or remote kill-switch teardown. |

---

## End-to-End Cryptographic Handshake & Epoch Recovery Flow

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Calling Entity (DPoP Key K_c)
    participant Pod as Principal WebID & Solid Pod
    participant CWebID as Caller WebID RDF
    participant GK as Trusted Gatekeeper Node
    participant HW as Plugins & Safety Telemetry

    Caller->>Pod: GET Principal WebID RDF (scop:gatekeeper)
    Pod-->>Caller: 200 OK (gatekeeper_uri, jwks_uri, solid-oidc-dpop)

    Caller->>GK: POST gatekeeper_uri (Authorization: DPoP T_oidc, DPoP: Proof_1)
    GK->>CWebID: Verify <caller_webid> solid:oidcIssuer <T_oidc.iss>
    GK->>Pod: GET /profile/gatekeeper.json (If-None-Match / bounded TTL)
    Pod-->>GK: Tiers, Mode, IANA Schedule & Guest Overlay
    GK->>HW: Probe Active Plugins & Fail-Closed Sensor State
    HW-->>GK: Safety-Filtered Capabilities (policy_epoch = 42)

    GK-->>Caller: 200 OK (endpoints[].uri + session_token + renegotiate_uri + Link)
    Caller->>GK: POST endpoints[i].uri (Authorization: DPoP session_token, DPoP: Proof_2)
    Note over GK,HW: Vehicle shifts Parked -> Driving (policy_epoch = 43)
    GK-->>Caller: 409 Conflict (epoch_revoked + renegotiate_uri + Link)
    Caller->>GK: POST renegotiate_uri (Same-Origin Verified Re-Handshake)
```

---

## Five-Stage Capability Intersection & Privacy State Machine

```mermaid
flowchart TD
    A["1. Tier Resolution (InnerCircle > Business > Unknown)"] --> B["2. Mode Filter (Available / FocusWork / Traveling / EmergencyOnly)"]
    B --> C["3. Guest Device Overlay (Server-Side Tier & Category Suppression)"]
    C --> D["4. Hardware & Fail-Closed Physical Safety Interlocks"]
    D --> E{"5. Intersect with Caller supported_protocols"}
    E -->|"Scoped Match"| F["200 granted_scoped (DPoP session_token + renegotiate_uri + Link)"]
    E -->|"Unknown Fallback Permitted"| G["200 restricted_fallback (sandboxed-intake-form, Telemetry & *_uri Redacted)"]
    E -->|"EmergencyOnly / Empty Set"| H["403 application/problem+json (policy_denied / empty_intersection)"]
```

---

## Normative Artifacts & Quick Reference

### Specification, Governance & Conformance

| Artifact | Purpose |
| :--- | :--- |
| **[`SPEC.md`](./SPEC.md)** | Normative SCOP v1.0 wire protocol, hypermedia & RFC 8288 `Link` contracts, `SCOPSessionJWT` claims, five-stage intersection algebra, Solid Pod schemas, and guest roaming lifecycle. |
| **[`AGENTS.md`](./AGENTS.md)** | Six mandatory architectural & security invariants for Gatekeepers, client SDKs, social bridge adapters, and AI coding agents. |
| **[`vectors/handshake-conformance-vectors.json`](./vectors/handshake-conformance-vectors.json)** | `9` automated conformance test vectors covering discovery, DPoP validation, automotive safety suppression, epoch revocation (`409`), guest roaming, privacy redaction, and adversarial inputs. |
| **[`docs/adr/README.md`](./docs/adr/README.md)** | Foundational Architecture Decision Records (`ADR 0001`–`0007`) documenting cryptographic, safety, privacy, and hypermedia rationale. |

### Machine-Readable Schemas ([`schemas/`](./schemas/))

| Schema / Context | Wire / Pod Object |
| :--- | :--- |
| **[`scop-context.json`](./schemas/scop-context.json)** | Canonical JSON-LD 1.1 `@context` (`https://w3id.org/scop/ns#`) mapping all flat `*_uri` / `uri` fields to `@id`. |
| **[`discovery.schema.json`](./schemas/discovery.schema.json)** | `SCOPDiscoveryDocument` (`gatekeeper_uri`, `jwks_uri`, `guest_device_auth_uri`). |
| **[`access-request.schema.json`](./schemas/access-request.schema.json)** | `SCOPAccessRequest` (`POST <gatekeeper_uri>` request payload & Bidi/control-char text guards). |
| **[`access-response.schema.json`](./schemas/access-response.schema.json)** | `SCOPAccessResponse` (`granted_scoped` / `restricted_fallback`, `endpoints[]`, `renegotiate_uri`, `guest_session_uri`). |
| **[`session-token-claims.schema.json`](./schemas/session-token-claims.schema.json)** | `SCOPSessionJWTClaims` (`typ: "scop-session+jwt"`, endpoint `aud`, `scop_protocol`, `policy_epoch`, `cnf.jkt`). |
| **[`problem-details.schema.json`](./schemas/problem-details.schema.json)** | `SCOPProblemDetails` (RFC 9457 `application/problem+json` + `409 epoch_revoked` `renegotiate_uri` recovery). |
| **[`gatekeeper-policy.schema.json`](./schemas/gatekeeper-policy.schema.json)** | `SCOPGatekeeperPolicy` (`/profile/gatekeeper.json` tiers, modes, IANA `schedulingWindow`, `guestDevicePolicy`). |
| **[`social-projection.schema.json`](./schemas/social-projection.schema.json)** | `SCOPSocialPersonaProjection` (`/profile/projections/<plugin>.json` isolated persona & verified inbound routing). |

---

## Repository Structure

```text
scop-spec/
├── README.md                                 # Protocol overview, architecture diagrams & schema index
├── SPEC.md                                   # SCOP v1.0 normative wire, hypermedia, schema & security spec
├── AGENTS.md                                 # Conformance rules & invariants for AI coding agents & SDKs
├── LICENSE                                   # OWFa 1.0 (Spec/ADRs) & Apache-2.0 (Schemas/Vectors)
├── CONTRIBUTING.md                           # Developer Certificate of Origin (DCO 1.1) & ADR workflow
├── CITATION.cff                              # CFF 1.2.0 academic & standards citation metadata
├── schemas/                                  # JSON Schemas (Draft 2020-12) & JSON-LD context (Apache-2.0)
│   ├── scop-context.json                     # Canonical JSON-LD 1.1 @context (all *_uri mapped as @id)
│   ├── discovery.schema.json                 # SCOPDiscoveryDocument (gatekeeper_uri, jwks_uri, guest_device_auth_uri)
│   ├── access-request.schema.json            # SCOPAccessRequest
│   ├── access-response.schema.json           # SCOPAccessResponse (renegotiate_uri, guest_session_uri, authz_info_uri)
│   ├── session-token-claims.schema.json      # SCOPSessionJWTClaims (typ: scop-session+jwt)
│   ├── problem-details.schema.json           # SCOPProblemDetails (RFC 9457 + 409 epoch_revoked recovery)
│   ├── gatekeeper-policy.schema.json         # SCOPGatekeeperPolicy (/profile/gatekeeper.json)
│   └── social-projection.schema.json         # SCOPSocialPersonaProjection (/profile/projections/<plugin>.json)
├── vectors/                                  # Automated conformance test suites (Apache-2.0)
│   └── handshake-conformance-vectors.json    # 9 handshake, hypermedia, safety, privacy & adversarial vectors
└── docs/
    ├── assets/                               # Official SCOP hexagonal shield icon & status badges (SVG)
    └── adr/                                  # Foundational Architecture Decision Records (0001-0007)
        ├── README.md
        ├── 0001-self-sovereign-webid-discovery.md
        ├── 0002-end-to-end-dpop-sender-constrained-sessions.md
        ├── 0003-deterministic-three-way-intersection-and-safety-interlocks.md
        ├── 0004-privacy-minimized-responses-and-bidirectional-prompt-isolation.md
        ├── 0005-unlinkable-social-persona-projections-and-verified-inbound-routing.md
        ├── 0006-server-enforced-ephemeral-guest-device-roaming.md
        └── 0007-capability-bound-hypermedia-and-epoch-recovery.md
```

---

## Contributing, Citation & Royalty-Free Licensing

- **Contributions & DCO Sign-Off:** See **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** for the Architecture Decision Record (`ADR`) workflow, schema/vector synchronization rules, and mandatory Developer Certificate of Origin sign-off (`git commit -s`).
- **Academic & Standards Citation:** Machine-readable citation metadata (CFF `1.2.0`) is provided in **[`CITATION.cff`](./CITATION.cff)**.
- **Open Web Foundation & Apache-2.0 Dual Licensing:**
  - The **SCOP Specification & ADRs** ([`SPEC.md`](./SPEC.md) and [`docs/`](./docs/)) are published under the **Open Web Foundation Final Specification Agreement 1.0 (OWFa 1.0)** (Copyright and Royalty-Free Patent Non-Assertion Grants) so anyone worldwide can implement SCOP without licensing fees or patent lock-in.
  - Machine-readable JSON Schemas, JSON-LD contexts, and conformance vectors under [`schemas/`](./schemas/) and [`vectors/`](./vectors/) are dual-licensed under **OWFa 1.0** and **Apache-2.0** (see **[`LICENSE`](./LICENSE)**).