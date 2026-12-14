# AGENTS.md — SCOP Specification & Implementation Conformance Guide

## 1. Purpose
This repository (`sblabreu/scop-spec`) is the **single source of truth** for the **SCOP v1.0** (*Sovereign Capability & Session Handshake Protocol*) wire protocol, Solid Pod schemas, conformance vectors, and cryptographic invariants. Any AI agent or developer working in this repository—or in downstream implementation repositories (`scop-gateway-server`, `scop-client-gateway`, `scop-adapters`)—**MUST** adhere to the rules below.

---

## 2. Repository Scope (`scop-spec`)
- **Spec-Only Repository:** Do **NOT** commit application source code (Elixir, Rust, TypeScript, Flutter, etc.) into `scop-spec`. Keep implementation code in dedicated implementation repositories.
- **Permitted Artifacts:**
  - Normative protocol specifications (`SPEC.md`)
  - Architecture Decision Records (`docs/adr/NNNN-*.md`)
  - Machine-readable JSON Schemas and JSON-LD vocabularies (`schemas/*.json`)
  - Conformance test vectors (`vectors/*.json`)
  - Agent, licensing, and contributor governance (`AGENTS.md`, `CONTRIBUTING.md`, `CITATION.cff`, `LICENSE`)

---

## 3. Architectural & Security Invariants (Mandatory for All Implementations)
When generating code, SDKs, adapters, or tests that implement SCOP v1.0, agents **MUST** enforce these five invariants:

1. **Zero Central Registry / Multi-Tenant Safe Self-Sovereign Discovery:**
   - Never introduce a central or third-party directory server or intermediary lookup token.
   - Endpoint discovery **MUST** happen directly over `https://` via the Principal's WebID RDF (`<principal_webid> <https://w3id.org/scop/ns#gatekeeper> ?target` as primary precedence) or `GET /.well-known/scop` (fallback only when `scop:gatekeeper` is absent, with strict byte-identical verification of `principal_webid`).
2. **Deterministic Five-Stage Intersection & Continuous Physical Safety Precedence:**
   - Always compute negotiated endpoints in strict order: `TierResolution(InnerCircle > Business > Unknown, GuestSuppression) -> ModeFilter(currentMode) -> GuestCategoryOverlay -> LiveHardwareAndSafetyGuards -> CallerProtocols`.
   - Fail-closed physical safety guards (e.g., automotive/vehicle contexts where `motion_state` is in `["driving", "moving", "unknown"]`) **MUST** run after tier/mode matching, **MUST** suppress `webrtc-video` even for `InnerCircle` callers, and **MUST** terminate or downgrade active video mid-session within `1` second upon motion transitions (`policy_epoch` bump).
   - Privacy anti-stalking redaction: responses where `matched_tier == "Unknown"` **MUST** omit `active_mode` and `device_context`.
3. **End-to-End Cryptographic Sender Constraint (Solid-OIDC + RFC 9449 DPoP):**
   - Never trust a raw `caller_webid` string in `POST /scop/access` in any environment without validating `Authorization: DPoP <token>` (including dereferencing `<webid> solid:oidcIssuer <iss>` and verifying `cnf.jkt`) and the `DPoP` proof JWT (`typ == "dpop+jwt"`, asymmetric `alg`, `htm`, `htu`, `ath`, `|now - iat| <= 60s`, bounded single-use `jti` replay cache).
   - Never downgrade Step 3 (`POST /mcp`, WebRTC WHIP/WHEP signaling) to plain `Authorization: Bearer`: execution tokens (`session_token`, `typ: "scop-session+jwt"`) **MUST** bind `aud` to the exact endpoint URI, `scop_protocol`, `policy_epoch`, and `cnf.jkt`, requiring a fresh `DPoP` proof on every HTTP call.
   - Peer-supplied text (`intent`, `constraints`, tool descriptions) **MUST** reject control/Bidi-override characters and remain isolated from authorization logic and privileged LLM system prompts.
4. **Unlinkable Social Persona Isolation & Verified Inbound Routing:**
   - Social login and bridge plugins (`/profile/projections/<plugin>.json`) **MUST** only receive the single validated `SCOPSocialPersonaProjection` object (`projectedIdentity` and `outboundPermissions`)—never raw Solid Pod storage or Pod-wide credentials.
   - `inboundRouting.defaultTier` **MUST** be `"Unknown"`; elevating a non-WebID external social actor to `InnerCircle` or `Business` **MUST** verify both native protocol signatures (e.g., RFC 9421 / Matrix federation) and a bidirectional `<member_webid> scop:linkedSocialActor <actor_uri>` (or `as:alsoKnownAs`) back-link.
5. **Server-Enforced Zero-Trace Ephemeral Guest Roaming:**
   - Sessions tagged `device_trust: "ephemeral_guest"` **MUST** enforce `guestDevicePolicy` **server-side** at the Principal's Trusted Gatekeeper (never transmitting `suppressedTiers` vaults or unapproved projections to the borrowed host), bind RFC 8628 device authorization to `dpop_jkt` with physical/visual proximity verification (6-digit SAS or FIDO2 hybrid BLE), hold `ephemeral_dpop_jwk` non-extractably in volatile RAM on the guest client (`Cache-Control: no-store`), and support instant local and remote revocation via `DELETE /scop/guest-session`.

---

## 4. Editing & Versioning Rules for `scop-spec`
- **Additive Changes:** Backwards-compatible field additions increment the minor version (`v1.0` -> `v1.1`). Breaking wire or schema changes require a new ADR in `docs/adr/` and a major version bump (`v1.x` -> `v2.0`).
- **Schema & Vector Sync:** Any change to JSON payloads or error envelopes in `SPEC.md` **MUST** be reflected in `schemas/*.schema.json` and `vectors/*.json` in the same commit.
- **Sign-Off:** All commits to `scop-spec` **MUST** include a Developer Certificate of Origin sign-off (`git commit -s`).