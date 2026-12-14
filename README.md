# SCOP — Sovereign Capability & Session Handshake Protocol

**SCOP** (*Sovereign Capability & Session Handshake Protocol*) is an open, decentralized, two-phase discovery and capability-negotiation specification. It enables a **Calling Entity** (AI agent, client application, or federated service) to establish a scoped communication, tool-execution, or social-bridge session with a **Principal** (person, vehicle, home hub, or M2M node) without centralizing identity or personal data.

## Core Principles

1. **Direct Self-Sovereign Discovery:** Zero central registries or third-party lookup tokens. Gatekeeper endpoints are resolved directly from the Principal's WebID document (`scop:gatekeeper`) or `/.well-known/scop`.
2. **User-Controlled Data & Policy Sovereignty:** Trust tiers, schedule modes, guest device overlays, and outbound social persona projections live inside the Principal's **W3C Solid Pod** under user-controlled Access Control Policies (ACP/WAC).
3. **Three-Way Dynamic Capability Intersection:** Every negotiated session evaluates:
   $$\text{Effective Endpoints} = \text{Pod Policy (Who/When)} \cap \text{Device Hardware \& Sensors (Where/Safety)} \cap \text{Caller Capabilities (How)}$$

---

## Protocol Handshake & Roaming Flow

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Calling Entity (Agent / Client)
    participant Pod as Principal WebID & Solid Pod
    participant GK as Gatekeeper Node (Device / Cloud)
    participant HW as Local Plugins & Sensors

    Caller->>Pod: GET WebID RDF or /.well-known/scop
    Pod-->>Caller: 200 OK (gatekeeper_uri, supported_auth)

    Caller->>GK: POST /scop/access (Solid-OIDC + DPoP, supported_protocols)
    GK->>Pod: GET /profile/gatekeeper.json & /profile/projections/*.json
    Pod-->>GK: Trust Tiers, Active Mode & Projections
    GK->>HW: Probe Installed Plugins & Live Telemetry
    HW-->>GK: Context-Permitted Plugins (e.g., Audio-only if Driving)

    GK-->>Caller: 200 OK (SCOPAccessResponse + short-lived scoped JWT)
    Caller->>GK: POST /mcp (or WebRTC / CoAP / Social Bridge) with Bearer JWT
```

---

## Three-Way Capability Intersection Model

```mermaid
flowchart TD
    A[Pod Policy<br/>Trust Tier + Active Mode] --> D{Three-Way<br/>Intersection}
    B[Device Context<br/>Hardware + Live Sensors] --> D
    C[Caller Request<br/>supported_protocols] --> D
    D -->|Match Found| E[granted_scoped<br/>Short-lived JWT + Filtered Endpoints]
    D -->|Unknown / No Match| F[restricted_fallback<br/>sandboxed-intake-form]
```

---

## Repository Structure

```text
scop-spec/
├── README.md                 # Protocol overview, architecture diagrams & quick links
├── SPEC.md                   # SCOP v0.1 normative wire protocol & Solid Pod schemas
├── AGENTS.md                 # Implementation & conformance rules for AI coding agents
├── LICENSE                   # Open Web Foundation Agreement 1.0 (OWFa 1.0)
├── CONTRIBUTING.md           # Developer Certificate of Origin (DCO 1.1) sign-off rules
├── CITATION.cff              # Machine-readable academic & software citation metadata
├── schemas/                  # JSON Schemas & JSON-LD contexts (Apache-2.0)
│   ├── access-request.schema.json
│   ├── access-response.schema.json
│   ├── gatekeeper-policy.schema.json
│   └── social-projection.schema.json
└── docs/
    └── adr/                  # Architecture Decision Records
```

## Normative Specification & Agent Guide

- Read **[`SPEC.md`](./SPEC.md)** for normative endpoint definitions, JWT claims, Solid Pod JSON/RDF schemas, and Ephemeral Guest Device Roaming rules.
- Read **[`AGENTS.md`](./AGENTS.md)** if you are an AI coding agent or developer implementing a SCOP-compliant gateway, client SDK, or social adapter.

## Licensing & Patent Non-Assertion

- The **SCOP Specification** (`SPEC.md` and `docs/`) is published under the **Open Web Foundation Final Specification Agreement 1.0 (OWFa 1.0)** (Patent and Copyright Grants) so anyone can implement the standard royalty-free.
- Machine-readable schemas and JSON-LD contexts under `schemas/` are dual-licensed under **Apache-2.0**.