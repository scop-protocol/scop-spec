<div align="center">
  <a href="https://scop-protocol.github.io/"><img src="./docs/assets/scop-icon.svg" width="88" height="88" alt="SCOP — Hexagonal shield intersecting three capability rings" /></a>

  <h1>SCOP</h1>

  <p>
    <strong>Sovereign Capability &amp; Session Handshake Protocol</strong><br />
    <em>One Identity. Your Rules. Zero Central Middlemen.</em>
  </p>

  <p>
    <a href="./SPEC.md"><img src="./docs/assets/badge-version.svg" height="22" alt="Standard: v1.1" /></a>
    <a href="./schemas/scop-context.json"><img src="./docs/assets/badge-namespace.svg" height="22" alt="Vocab: w3id.org/scop/ns#" /></a>
    <a href="./schemas/"><img src="./docs/assets/badge-schemas.svg" height="22" alt="Schemas: JSON Schema 2020-12" /></a>
    <a href="./vectors/handshake-conformance-vectors.json"><img src="./docs/assets/badge-vectors.svg" height="22" alt="Conformance: 11 Test Vectors" /></a>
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

**SCOP** (*Sovereign Capability & Session Handshake Protocol*) is an open, decentralized, end-to-end proof-of-possession discovery and capability-negotiation standard (`v1.1`). It enables a **Calling Entity** (autonomous AI agent, client application, IoT/Matter/MQTT peer, or federated bridge) to negotiate a context-adapted communication, tool-execution, smart-home actuation, or social-persona session with a **Principal** (person, vehicle, home hub, or edge node) **without central registries, intermediary lookup tokens, or personal-data brokers**.

Instead of static, all-or-nothing OAuth grants or a closed transport list, every SCOP handshake computes the live intersection of three sovereign domains across a deterministic five-stage pipeline—supporting an **open, extensible `supported_protocols` namespace** (`mcp-2026-07-28`, `webrtc-*`, `coap-v1`, `mqtt-v5`, `matter-1.4`, `matrix-*`, `*-bridge`, and vendor/reverse-DNS profiles such as `com.vendor.*`):

$$
\text{Effective Endpoints} = \text{Pod Policy (Who/When)} \cap \text{Device Hardware and Safety Interlocks (Where)} \cap \text{Caller Protocols (How)}
$$

> [!IMPORTANT]
> **Continuous Safety Precedence & Anti-Stalking Privacy:** Fail-closed physical safety interlocks (such as suppressing `webrtc-video` and terminating active video within `1s` when a vehicle shifts into motion—or when a paired Android Auto smartphone telemetry heartbeat exceeds `5s`) deterministically override every caller trust tier, including `InnerCircle`. Conversely, unauthenticated or `Unknown`-tier responses omit `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri` to prevent presence stalking.

---

## Core Architectural Pillars

| # | Architectural Pillar | Wire Mechanism & Standards | Security, Safety & Privacy Guarantee |
| :-: | :--- | :--- | :--- |
| **1** | **Direct Self-Sovereign Discovery** | Principal HTTPS WebID RDF (`scop:gatekeeper`) with multi-tenant-safe `GET /.well-known/scop` fallback | Zero central directory servers or lookup tokens; strict byte-identical `principal_webid` verification blocks cross-tenant hijacking. |
| **2** | **User-Controlled Solid Pod Sovereignty** | `/profile/gatekeeper.json` & `/profile/projections/<plugin>.json` governed by W3C Solid ACP/WAC | Trust tiers, availability modes, IANA timezone schedules, guest overlays, and unlinkable social personas remain under user ownership. |
| **3** | **Five-Stage Intersection & Safety Precedence** | `Tier -> Mode -> GuestOverlay -> SafetyGuards -> CallerProtocols` ([`SPEC.md` §3](./SPEC.md)) | Physical hardware safety interlocks override all caller tiers; `EmergencyOnly` suppresses IoT actuation; `Unknown` redacts presence telemetry. |
| **4** | **Open Extensible Protocols & Sender Constraint** | Solid-OIDC + RFC 9449 DPoP + `SCOPSessionJWT` (`typ: "scop-session+jwt"`) + MQTT v5 `SCOP-DPOP-1` + Matter CASE Bridge | Open `supported_protocols` over any encrypted scheme (`https://`, `wss://`, `coaps://`, `mqtts://`) with per-endpoint `permitted_tools` isolation. |
| **5** | **Capability-Bound Hypermedia & Epoch Recovery** | Flat `@id` `*_uri` fields in [`scop-context.json`](./schemas/scop-context.json) paired with RFC 8288 `Link` headers | Universal `coaps://` `authz_info_uri`, zero URI concatenation, no `3xx` DPoP leaks, and `<1s` `409` / MQTT `0x87` `epoch_revoked` recovery. |
| **6** | **Server-Enforced Zero-Trace Guest Roaming** | `device_trust: "ephemeral_guest"`, RFC 8628 + FIDO2/SAS proximity, `DELETE <guest_session_uri>` | RAM-only keys on borrowed hosts, server-side vault & `"unclassified"` custom-protocol stripping, and one-tap remote kill-switch teardown. |

---

## Where Components Live — Reference Deployment Topologies

SCOP cleanly separates **passive policy storage** (W3C Solid Pod), **active cryptographic & safety evaluation** (Trusted Gatekeeper), **protocol & sensor execution** (Plugins), and **peripheral/client surfaces** ([`SPEC.md` §1.3](./SPEC.md)). One human WebID can coordinate multiple physical devices simultaneously via an **Always-On Front-Door Gatekeeper** that delegates `aud`-pinned `endpoints[].uri` targets to paired Phone/Car and Home Hub workers, while standalone M2M nodes can alternatively use dedicated per-device WebIDs:

| Use Case & Topology | W3C Solid Pod (Identity & Policy) | Trusted Gatekeeper Node | Required Plugins & Hardware Sensors | Local Screen / Host Surface |
| :--- | :--- | :--- | :--- | :--- |
| **1a. Android Auto (Paired Owner Phone)** | Remote Pod provider or Home NAS (`ETag` cached for offline tunnels) | **Paired Smartphone** (via personal outbound tunnel) **OR** **Always-On Cloud/Home Gatekeeper** (`>5s` missing phone heartbeat fails closed to `motion_state: "unknown"`) | **On Paired Smartphone:** Android `CarHardwareManager` speed/gear sensor, `webrtc-audio`/`video` WHIP/WHEP engine, voice-safe `mcp-*` | **Car Head-Unit** is a pure USB/Wi-Fi projection display & cabin audio peripheral holding **zero** Pod tokens or DPoP keys. |
| **1b. Native AAOS (Owned vs. Rental Car)** | Remote Pod provider or Home NAS | **Owned Car:** Enrolled vehicle Gatekeeper (`owner`)<br/>**Rental Car:** Remains **remote** on Principal's Cloud/Home Gatekeeper (`ephemeral_guest`) | **Owned Car:** Direct VHAL speed/gear + local WebRTC<br/>**Rental Car:** Remote plugins (`InnerCircle` vaults stripped server-side) | **Rental Car Screen** holds only a volatile RAM `ephemeral_dpop_jwk` (BLE/6-digit SAS approved) wiped on `DELETE <guest_session_uri>`. |
| **2. Smart Home Matter & MQTT Hub** | Home NAS or Remote Solid Pod | **LAN Home Edge Hub / Thread Border Router** (e.g., Raspberry Pi / Home Server) | **On Home Hub:** `matter-1.4` CASE Controller bridge, `mqtt-v5` (`SCOP-DPOP-1`, `mqtts://`) broker, `coap-v1` ACE bridge | Smart locks, HVAC, and solar nodes stay behind local Thread/Wi-Fi fabrics; Matter NOC private keys never leave the Hub. |
| **3. Cloud AI Agent & Unlinkable Socials** | Dedicated Solid Pod origin (`sergio.example`) | **24/7 Personal Cloud VPS / Container** (`gk.sergio.example`) | **Isolated Containers:** Stateless `mcp-2026-07-28` IANA scheduler, `activitypub-bridge` & `matrix-messaging` (single projection JSON only), `sandboxed-intake-form` | External AI agents and federated servers interact strictly with `aud`-pinned capabilities without discovering private devices or raw Pod storage. |
| **4. Borrowed Guest Kiosk / Tablet** | Remote Solid Pod (zero Pod tokens issued to guest) | **Remains Remote** on Principal's Cloud or Home Gatekeeper | **Remains Remote** (`mcp-*`, `mqtt-*`, `matter-*`, and `"unclassified"` custom protocols stripped server-side) | **Borrowed Browser/App** holds only RAM-only `ephemeral_dpop_jwk` (`Cache-Control: no-store`) with remote phone kill-switch. |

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
    HW-->>GK: Safety-Filtered Capabilities + Per-Plugin Tools (policy_epoch = 42)

    GK-->>Caller: 200 OK (endpoints[].uri + session_token + renegotiate_uri + Link)
    Caller->>GK: Execute endpoints[i].uri (DPoP / ACE-PoP / MQTT SCOP-DPOP-1)
    Note over GK,HW: Vehicle shifts Parked -> Driving (policy_epoch = 43)
    GK-->>Caller: 409 Conflict / MQTT 0x87 (epoch_revoked + renegotiate_uri)
    Caller->>GK: POST renegotiate_uri (Same-Origin Verified Re-Handshake)
```

---

## Five-Stage Capability Intersection & Privacy State Machine

```mermaid
flowchart TD
    A["1. Tier Resolution (InnerCircle > Business > Unknown)"] --> B["2. Mode Filter (Available / FocusWork / Traveling / EmergencyOnly)"]
    B --> C["3. Guest Device Overlay (Server-Side Tier, Category & Unclassified Suppression)"]
    C --> D["4. Hardware & Fail-Closed Physical Safety Interlocks (>5s Telemetry Guard)"]
    D --> E{"5. Intersect with Extensible Caller supported_protocols"}
    E -->|"Scoped Match"| F["200 granted_scoped (Per-Endpoint permitted_tools + renegotiate_uri + Link)"]
    E -->|"Unknown Fallback Permitted"| G["200 restricted_fallback (sandboxed-intake-form, Telemetry & *_uri Redacted)"]
    E -->|"EmergencyOnly / Empty Set"| H["403 application/problem+json (policy_denied / empty_intersection)"]
```

---

## Normative Artifacts & Quick Reference

### Specification, Governance & Conformance

| Artifact | Purpose |
| :--- | :--- |
| **[`SPEC.md`](./SPEC.md)** | Normative SCOP v1.1 wire protocol, reference deployment topologies, extensible `supported_protocols` (`mqtt-v5`, `matter-1.4`, custom profiles), hypermedia & RFC 8288 `Link` contracts, `SCOPSessionJWT` claims, and guest roaming lifecycle. |
| **[`AGENTS.md`](./AGENTS.md)** | Six mandatory architectural & security invariants for Gatekeepers, client SDKs, IoT/social adapters, and AI coding agents. |
| **[`vectors/handshake-conformance-vectors.json`](./vectors/handshake-conformance-vectors.json)** | `11` automated conformance test vectors covering discovery, DPoP validation, automotive safety suppression, epoch revocation (`409`), extensible `mqtts://` & `matter-1.4` grants, guest custom-protocol stripping, privacy redaction, and adversarial inputs. |
| **[`docs/adr/README.md`](./docs/adr/README.md)** | Foundational Architecture Decision Records (`ADR 0001`–`0008`) documenting cryptographic, safety, extensibility, topology, privacy, and hypermedia rationale. |

### Machine-Readable Schemas ([`schemas/`](./schemas/))

| Schema / Context | Wire / Pod Object |
| :--- | :--- |
| **[`scop-context.json`](./schemas/scop-context.json)** | Canonical JSON-LD 1.1 `@context` (`https://w3id.org/scop/ns#`) mapping all flat `*_uri` / `uri` fields to `@id`. |
| **[`discovery.schema.json`](./schemas/discovery.schema.json)** | `SCOPDiscoveryDocument` (`gatekeeper_uri`, `jwks_uri`, `guest_device_auth_uri`). |
| **[`access-request.schema.json`](./schemas/access-request.schema.json)** | `SCOPAccessRequest` (`POST <gatekeeper_uri>` extensible `supported_protocols` & Bidi/control-char text guards). |
| **[`access-response.schema.json`](./schemas/access-response.schema.json)** | `SCOPAccessResponse` (encrypted `endpoints[].uri`, universal `coaps://` `authz_info_uri`, per-endpoint `permitted_tools`, `renegotiate_uri`, `guest_session_uri`). |
| **[`session-token-claims.schema.json`](./schemas/session-token-claims.schema.json)** | `SCOPSessionJWTClaims` (`typ: "scop-session+jwt"`, encrypted endpoint `aud`, `scop_protocol`, `policy_epoch`, `cnf.jkt`). |
| **[`problem-details.schema.json`](./schemas/problem-details.schema.json)** | `SCOPProblemDetails` (RFC 9457 `application/problem+json` + `409 epoch_revoked` `renegotiate_uri` recovery). |
| **[`gatekeeper-policy.schema.json`](./schemas/gatekeeper-policy.schema.json)** | `SCOPGatekeeperPolicy` (`/profile/gatekeeper.json` tiers, modes, IANA `schedulingWindow`, `guestDevicePolicy`). |
| **[`social-projection.schema.json`](./schemas/social-projection.schema.json)** | `SCOPSocialPersonaProjection` (`/profile/projections/<plugin>.json` isolated persona & verified inbound routing). |

### Permanent Identifiers (`https://w3id.org/scop/`)

| Identifier | Resolves to |
| :--- | :--- |
| `https://w3id.org/scop/ns` | JSON-LD context (`Accept: application/ld+json` / `application/json`), otherwise [`SPEC.md` §1.1](./SPEC.md) (`303`) |
| `https://w3id.org/scop/v1/schemas/<file>.json` | Current v1 JSON Schemas on GitHub Pages |
| `https://w3id.org/scop/v1.x.y/schemas/<file>.json` | Immutable per-release schemas (e.g. `v1.1.0`) |
| `https://w3id.org/scop/rel/*`, `https://w3id.org/scop/problems/*` | Link relation / problem type sections of [`SPEC.md`](./SPEC.md) (`303`) |

---

## Repository Structure

```text
scop-spec/
├── .github/                                  # CI validation workflow, PR template & Issue forms
│   ├── workflows/validate-spec.yml           # Draft 2020-12, RE2, JWT/vector, CFF, link & DCO checks
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
├── README.md                                 # Protocol overview, reference topologies, diagrams & schema index
├── SPEC.md                                   # SCOP v1.1 normative wire, topology, extensibility, schema & security spec
├── AGENTS.md                                 # Conformance rules & invariants for AI coding agents & SDKs
├── LICENSE                                   # OWFa 1.0 (Spec/ADRs) & Apache-2.0 (Schemas/Vectors)
├── CONTRIBUTING.md                           # Workflow, protocol-profile rules, DCO 1.1 & ADR process
├── SECURITY.md                               # Private vulnerability reporting & coordinated disclosure
├── CODE_OF_CONDUCT.md                        # Contributor Covenant v2.1
├── CITATION.cff                              # CFF 1.2.0 academic & standards citation metadata
├── schemas/                                  # JSON Schemas (Draft 2020-12) & JSON-LD context (Apache-2.0)
│   ├── scop-context.json                     # Canonical JSON-LD 1.1 @context (all *_uri mapped as @id)
│   ├── discovery.schema.json                 # SCOPDiscoveryDocument (gatekeeper_uri, jwks_uri, guest_device_auth_uri)
│   ├── access-request.schema.json            # SCOPAccessRequest (extensible supported_protocols)
│   ├── access-response.schema.json           # SCOPAccessResponse (encrypted uri, coaps:// authz_info_uri)
│   ├── session-token-claims.schema.json      # SCOPSessionJWTClaims (typ: scop-session+jwt)
│   ├── problem-details.schema.json           # SCOPProblemDetails (RFC 9457 + 409 epoch_revoked recovery)
│   ├── gatekeeper-policy.schema.json         # SCOPGatekeeperPolicy (/profile/gatekeeper.json)
│   └── social-projection.schema.json         # SCOPSocialPersonaProjection (/profile/projections/<plugin>.json)
├── vectors/                                  # Automated conformance test suites (Apache-2.0)
│   └── handshake-conformance-vectors.json    # 11 handshake, extensibility, hypermedia, safety & privacy vectors
└── docs/
    ├── assets/                               # Official SCOP hexagonal shield icon & status badges (SVG)
    └── adr/                                  # Foundational Architecture Decision Records (0001-0008)
        ├── README.md
        ├── template.md
        ├── 0001-self-sovereign-webid-discovery.md
        ├── 0002-end-to-end-dpop-sender-constrained-sessions.md
        ├── 0003-deterministic-three-way-intersection-and-safety-interlocks.md
        ├── 0004-privacy-minimized-responses-and-bidirectional-prompt-isolation.md
        ├── 0005-unlinkable-social-persona-projections-and-verified-inbound-routing.md
        ├── 0006-server-enforced-ephemeral-guest-device-roaming.md
        ├── 0007-capability-bound-hypermedia-and-epoch-recovery.md
        └── 0008-extensible-protocol-profiles-and-deployment-topologies.md
```

---

## Contributing, Security, Citation & Royalty-Free Licensing

- **Contributions & DCO Sign-Off:** See **[`CONTRIBUTING.md`](./CONTRIBUTING.md)** for the step-by-step workflow, protocol-profile extension rules, Architecture Decision Record (`ADR`) template, automated CI checks ([`validate-spec.yml`](./.github/workflows/validate-spec.yml)), and mandatory Developer Certificate of Origin sign-off (`git commit -s`).
- **Security & Conduct:** Report vulnerabilities privately per **[`SECURITY.md`](./SECURITY.md)**. Community participation follows **[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)**.
- **Academic & Standards Citation:** Machine-readable citation metadata (CFF `1.2.0`) is provided in **[`CITATION.cff`](./CITATION.cff)**.
- **Open Web Foundation & Apache-2.0 Dual Licensing:**
  - The **SCOP Specification & ADRs** ([`SPEC.md`](./SPEC.md) and [`docs/`](./docs/)) are published under the **Open Web Foundation Final Specification Agreement 1.0 (OWFa 1.0)** (Copyright and Royalty-Free Patent Non-Assertion Grants) so anyone worldwide can implement SCOP without licensing fees or patent lock-in.
  - Machine-readable JSON Schemas, JSON-LD contexts, and conformance vectors under [`schemas/`](./schemas/) and [`vectors/`](./vectors/) are dual-licensed under **OWFa 1.0** and **Apache-2.0** (see **[`LICENSE`](./LICENSE)**).