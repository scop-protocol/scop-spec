# AGENTS.md — SCOP Specification & Implementation Conformance Guide

## 1. Purpose
This repository (`sblabreu/scop-spec`) is the **single source of truth** for the **SCOP v0.1** (*Sovereign Capability & Session Handshake Protocol*) wire protocol, Solid Pod schemas, and security invariants. Any AI agent or developer working in this repository—or in downstream implementation repositories (`scop-gateway-server`, `scop-client-gateway`, `scop-adapters`)—**MUST** adhere to the rules below.

---

## 2. Repository Scope (`scop-spec`)
- **Spec-Only Repository:** Do **NOT** commit application source code (Elixir, Rust, TypeScript, Flutter, etc.) into `scop-spec`. Keep implementation code in dedicated implementation repositories.
- **Permitted Artifacts:**
  - Normative protocol specifications (`SPEC.md`)
  - Architecture Decision Records (`docs/adr/NNNN-*.md`)
  - Machine-readable JSON Schemas and JSON-LD vocabularies (`schemas/*.json`)
  - Conformance test vectors (`vectors/*.json`)
  - Agent and contributor governance (`AGENTS.md`, `CONTRIBUTING.md`, `CITATION.cff`)

---

## 3. Architectural & Security Invariants (Mandatory for All Implementations)
When generating code, SDKs, adapters, or tests that implement SCOP v0.1, agents **MUST** enforce these five invariants:

1. **Zero Central Registry / Zero Lookup Tokens:**
   - Never introduce a central or third-party directory server or intermediary lookup token.
   - Endpoint discovery **MUST** happen directly via the Principal's WebID RDF (`scop:gatekeeper`) or `GET /.well-known/scop`[cite: 1].
2. **Three-Way Capability Intersection:**
   - Always compute negotiated endpoints as `PodPolicy(Tier, Mode) ∩ ActiveDevicePlugins(Hardware, Sensors) ∩ CallerProtocols`[cite: 1].
   - Physical safety guards (e.g., `device_type == "vehicle"` and `motion_state != "parked"`) **MUST** run after tier matching and **MUST** suppress `webrtc-video` even for `InnerCircle` callers[cite: 1].
3. **Cryptographic Sender Constraint (Solid-OIDC + DPoP):**
   - Never trust a raw `caller_webid` string in `POST /scop/access` without validating `Authorization: DPoP <token>` and the `DPoP` proof JWT (`htm`, `htu`, `ath`, `jti` replay protection)[cite: 1].
4. **Social Persona Isolation:**
   - Social login and bridge plugins (`/profile/projections/<plugin>.json`) **MUST** only receive the explicit attributes declared in `projectedIdentity` and `outboundPermissions`—never raw Solid Pod storage[cite: 1].
5. **Zero-Trace Ephemeral Guest Roaming:**
   - Sessions tagged `device_trust: "ephemeral_guest"` **MUST** hold their DPoP keypair strictly in volatile RAM, disable disk/persistent caching, enforce `guestDevicePolicy`, and purge all state on TTL expiry or session termination[cite: 1].

---

## 4. Editing & Versioning Rules for `scop-spec`
- **Additive Changes:** Backwards-compatible field additions increment the minor version (`v0.1` -> `v0.2`). Breaking wire or schema changes require a new ADR in `docs/adr/` and a major version bump.
- **Schema Sync:** Any change to JSON payloads in `SPEC.md` **MUST** be reflected in `schemas/*.schema.json` in the same commit.
- **Sign-Off:** All commits to `scop-spec` **MUST** include a Developer Certificate of Origin sign-off (`git commit -s`).