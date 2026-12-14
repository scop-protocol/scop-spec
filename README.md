# SCOP — Sovereign Capability & Session Handshake Protocol (`v1.0`)

**SCOP** (*Sovereign Capability & Session Handshake Protocol*) is an open, decentralized, end-to-end proof-of-possession discovery and capability-negotiation standard. It enables a **Calling Entity** (autonomous AI agent, client application, M2M peer, or federated bridge) to negotiate a context-adapted communication, tool-execution, or social-persona session with a **Principal** (person, vehicle, home hub, or edge node) **without central registries, lookup tokens, or personal-data brokers**.

## Core Architectural Pillars

1. **Direct Self-Sovereign Discovery:** Zero central directories or intermediary lookup tokens. Gatekeeper endpoints resolve directly from the Principal's HTTPS WebID RDF graph (`scop:gatekeeper`) with multi-tenant-safe fallback to `GET /.well-known/scop`.
2. **User-Controlled Solid Pod Sovereignty:** Trust tiers, availability modes, IANA timezone schedules, guest device overlays, and unlinkable social persona projections reside inside the Principal's **W3C Solid Pod** under user-controlled Access Control Policies (ACP/WAC).
3. **Five-Stage Capability Intersection & Continuous Safety Precedence:** Every session evaluates:
   $$\text{Effective Endpoints} = \text{Pod Policy (Who/When)} \cap \text{Device Hardware \& Safety Interlocks (Where)} \cap \text{Caller Protocols (How)}$$
   Physical safety guards (such as suppressing and mid-call terminating video when a vehicle is in motion) deterministically override all caller trust tiers, while privacy redaction prevents unauthenticated presence stalking.
4. **End-to-End Cryptographic Proof-of-Possession:** Every authenticated handshake (`POST /scop/access`) and negotiated execution channel (`POST /mcp`, WHIP/WHEP WebRTC signaling, ACE-OAuth CoAP) enforces W3C Solid-OIDC (`solid:oidcIssuer` back-link verification) and RFC 9449 DPoP (`SCOPSessionJWT`, `typ: "scop-session+jwt"`).
5. **Server-Enforced Zero-Trace Guest Roaming:** Borrowed hardware sessions (`device_trust: "ephemeral_guest"`) combine non-extractable RAM-only keys and proximity-bound cross-device Passkey approval with server-side vault suppression and an instant remote kill-switch (`DELETE /scop/guest-session`).

---

## End-to-End Cryptographic Handshake Flow

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Calling Entity (DPoP Key K_c)
    participant Pod as Principal WebID & Solid Pod
    participant CWebID as Caller WebID RDF
    participant GK as Trusted Gatekeeper Node
    participant HW as Plugins & Safety Telemetry

    Caller->>Pod: GET Principal WebID RDF (scop:gatekeeper)
    Pod-->>Caller: 200 OK (gatekeeper_uri, solid-oidc-dpop)

    Caller->>GK: POST /scop/access (Authorization: DPoP T_oidc, DPoP: Proof_1)
    GK->>CWebID: Verify <caller_webid> solid:oidcIssuer <T_oidc.iss>
    GK->>Pod: GET /profile/gatekeeper.json (If-None-Match / bounded TTL)
    Pod-->>GK: Tiers, Mode, IANA Schedule & Guest Overlay
    GK->>HW: Probe Active Plugins & Fail-Closed Sensor State
    HW-->>GK: Safety-Filtered Capabilities (e.g., Audio-Only if Driving)

    GK-->>Caller: 200 OK (SCOPAccessResponse + DPoP-bound session_token)
    Caller->>GK: POST /mcp or WHIP/CoAP (Authorization: DPoP session_token, DPoP: Proof_2)
```

---

## Five-Stage Capability Intersection & Privacy State Machine

```mermaid
flowchart TD
    A["1. Tier Resolution (InnerCircle > Business > Unknown)"] --> B["2. Mode Filter (Available / FocusWork / Traveling / EmergencyOnly)"]
    B --> C["3. Guest Device Overlay (Server-Side Tier & Category Suppression)"]
    C --> D["4. Hardware & Fail-Closed Physical Safety Interlocks"]
    D --> E{"5. Intersect with Caller supported_protocols"}
    E -->|"Scoped Match"| F["200 granted_scoped (DPoP session_token + Scoped Endpoints)"]
    E -->|"Unknown Fallback Permitted"| G["200 restricted_fallback (sandboxed-intake-form, Telemetry Redacted)"]
    E -->|"EmergencyOnly / Empty Set"| H["403 application/problem+json (policy_denied / empty_intersection)"]
```

---

## Repository Structure

```text
scop-spec/
├── README.md                                 # Protocol overview, architecture diagrams & quick links
├── SPEC.md                                   # SCOP v1.0 normative wire, schema & security specification
├── AGENTS.md                                 # Conformance rules & invariants for AI coding agents & SDKs
├── LICENSE                                   # OWFa 1.0 (Spec/ADRs) & Apache-2.0 (Schemas/Vectors)
├── CONTRIBUTING.md                           # Developer Certificate of Origin (DCO 1.1) & ADR workflow
├── CITATION.cff                              # CFF 1.2.0 academic & standards citation metadata
├── schemas/                                  # JSON Schemas (Draft 2020-12) & JSON-LD context (Apache-2.0)
│   ├── scop-context.json                     # Canonical JSON-LD 1.1 @context (https://w3id.org/scop/ns#)
│   ├── discovery.schema.json                 # SCOPDiscoveryDocument
│   ├── access-request.schema.json            # SCOPAccessRequest
│   ├── access-response.schema.json           # SCOPAccessResponse (privacy-minimized & DPoP-bound)
│   ├── session-token-claims.schema.json      # SCOPSessionJWTClaims (typ: scop-session+jwt)
│   ├── problem-details.schema.json           # SCOPProblemDetails (RFC 9457 application/problem+json)
│   ├── gatekeeper-policy.schema.json         # SCOPGatekeeperPolicy (/profile/gatekeeper.json)
│   └── social-projection.schema.json         # SCOPSocialPersonaProjection (/profile/projections/<plugin>.json)
├── vectors/                                  # Automated conformance test suites (Apache-2.0)
│   └── handshake-conformance-vectors.json    # Positive, safety, privacy & adversarial test vectors
└── docs/
    └── adr/                                  # Foundational Architecture Decision Records (0001-0006)
        ├── README.md
        ├── 0001-self-sovereign-webid-discovery.md
        ├── 0002-end-to-end-dpop-sender-constrained-sessions.md
        ├── 0003-deterministic-three-way-intersection-and-safety-interlocks.md
        ├── 0004-privacy-minimized-responses-and-bidirectional-prompt-isolation.md
        ├── 0005-unlinkable-social-persona-projections-and-verified-inbound-routing.md
        └── 0006-server-enforced-ephemeral-guest-device-roaming.md
```

## Normative Specification, ADRs & Conformance Guide

- Read **[`SPEC.md`](./SPEC.md)** for normative endpoint contracts, `SCOPSessionJWT` claims, the five-stage intersection algebra, Solid Pod schemas, and server-enforced Ephemeral Guest Device Roaming.
- Read **[`docs/adr/README.md`](./docs/adr/README.md)** for the architectural rationale behind SCOP v1.0's cryptographic, safety, and privacy guarantees.
- Read **[`AGENTS.md`](./AGENTS.md)** before implementing a SCOP-compliant Gatekeeper, client SDK, or social bridge adapter.

## Licensing & Royalty-Free Patent Non-Assertion

- The **SCOP Specification & ADRs** (`SPEC.md` and `docs/`) are published under the **Open Web Foundation Final Specification Agreement 1.0 (OWFa 1.0)** (Copyright and Royalty-Free Patent Grants) so anyone worldwide can implement SCOP without licensing fees or patent lock-in.
- Machine-readable JSON Schemas, JSON-LD contexts, and conformance vectors under `schemas/` and `vectors/` are dual-licensed under **OWFa 1.0** and **Apache-2.0** (see [`LICENSE`](./LICENSE)).