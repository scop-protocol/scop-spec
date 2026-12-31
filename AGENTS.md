# AGENTS.md — SCOP Specification & Implementation Conformance Guide

## 1. Purpose
This repository (`scop-protocol/scop-spec`) is the **single source of truth** for the **SCOP v1.1** (*Sovereign Capability & Session Handshake Protocol*) wire protocol, Solid Pod schemas, conformance vectors, and cryptographic invariants. Any AI agent or developer working in this repository—or in downstream implementation repositories (`scop-gateway-server`, `scop-client-gateway`, `scop-adapters`)—**MUST** adhere to the rules below.

---

## 2. Repository Scope (`scop-spec`)
- **Spec-Only Repository:** Do **NOT** commit application source code (Elixir, Rust, TypeScript, Flutter, etc.) into `scop-spec`. Keep implementation code in dedicated implementation repositories.
- **Permitted Artifacts:**
  - Normative protocol specifications (`SPEC.md`)
  - Architecture Decision Records (`docs/adr/NNNN-*.md` and `docs/adr/template.md`)
  - Machine-readable JSON Schemas and JSON-LD vocabularies (`schemas/*.json`)
  - Conformance test vectors (`vectors/*.json`)
  - Agent, security, licensing, CI validation, and contributor governance (`AGENTS.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CITATION.cff`, `LICENSE`, `.github/`)

---

## 3. Architectural & Security Invariants (Mandatory for All Implementations)
When generating code, SDKs, adapters, or tests that implement SCOP v1.1, agents **MUST** enforce these six invariants:

1. **Zero Central Registry / Multi-Tenant Safe Self-Sovereign Discovery:**
   - Never introduce a central or third-party directory server or intermediary lookup token.
   - Endpoint discovery **MUST** happen directly over `https://` via the Principal's WebID RDF (`<principal_webid> <https://w3id.org/scop/ns#gatekeeper> ?target` as primary precedence) or `GET /.well-known/scop` (fallback only when `scop:gatekeeper` is absent, with strict byte-identical verification of `principal_webid`).
2. **Deterministic Five-Stage Intersection & Continuous Physical Safety Precedence:**
   - Always compute negotiated endpoints in strict order: `TierResolution(InnerCircle > Business > Unknown, GuestSuppression) -> ModeFilter(currentMode) -> GuestCategoryOverlay -> LiveHardwareAndSafetyGuards -> CallerProtocols`.
   - `EmergencyOnly` mode **MUST** suppress `webrtc-video` and non-emergency physical IoT/actuation transports (`coap-*`, `mqtt-*`, `matter-*`, custom transports) even for `InnerCircle` unless explicitly overridden in `modeOverrides.EmergencyOnly`.
   - Fail-closed physical safety guards (e.g., automotive/vehicle contexts where `motion_state` is in `["driving", "moving", "unknown"]`, including split Gatekeeper + paired smartphone/vehicle telemetry gaps `> 5` seconds) **MUST** run after tier/mode matching, **MUST** suppress `webrtc-video` even for `InnerCircle` callers, and **MUST** terminate or downgrade active video mid-session within `1` second upon motion transitions (`policy_epoch` bump).
   - Privacy anti-stalking redaction: responses where `matched_tier == "Unknown"` **MUST** omit `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri`.
3. **End-to-End Cryptographic Sender Constraint & Per-Endpoint Capability Isolation (Solid-OIDC + DPoP / PoP):**
   - Never trust a raw `caller_webid` string in `POST <gatekeeper_uri>` in any environment without validating `Authorization: DPoP <token>` (including dereferencing `<webid> solid:oidcIssuer <iss>` and verifying `cnf.jkt`) and the `DPoP` proof JWT (`typ == "dpop+jwt"`, asymmetric `alg`, `htm`, `htu`, `ath`, `|now - iat| <= 60s`, bounded single-use `jti` replay cache).
   - Never downgrade Step 3 (HTTP/MCP, WebRTC WHIP/WHEP, CoAP ACE-OAuth, MQTT v5 `SCOP-DPOP-1`, Matter Controller bridges, or custom extension profiles) to plain `Authorization: Bearer` or cleartext transports (`http://`, `ws://`, `coap://`, `mqtt://`): execution tokens (`session_token`, `typ: "scop-session+jwt"`) **MUST** bind `aud` to the exact encrypted `endpoints[i].uri`, `scop_protocol`, `policy_epoch`, and `cnf.jkt`, partitioning `permitted_tools` strictly per endpoint/plugin and keeping Matter fabric NOC private keys inside the Gatekeeper/Controller boundary.
   - Peer-supplied and policy capability text (`intent`, `constraints`, `allowedTools`, `permitted_tools`, tool descriptions) **MUST** reject control/Bidi-override characters and remain isolated from authorization logic and privileged LLM system prompts.
4. **Unlinkable Social Persona Isolation & Verified Inbound Routing:**
   - Social login and bridge plugins (`/profile/projections/<plugin>.json`) **MUST** only receive the single validated `SCOPSocialPersonaProjection` object (`projectedIdentity` and `outboundPermissions`)—never raw Solid Pod storage or Pod-wide credentials.
   - `inboundRouting.defaultTier` **MUST** be `"Unknown"`; elevating a non-WebID external social actor to `InnerCircle` or `Business` **MUST** verify both native protocol signatures (e.g., RFC 9421 / Matrix federation) and a bidirectional `<member_webid> scop:linkedSocialActor <actor_uri>` (or `as:alsoKnownAs`) back-link.
5. **Server-Enforced Zero-Trace Ephemeral Guest Roaming:**
   - Sessions tagged `device_trust: "ephemeral_guest"` **MUST** enforce `guestDevicePolicy` **server-side** at the Principal's Trusted Gatekeeper (never transmitting `suppressedTiers` vaults or unapproved projections to the borrowed host, and enforcing Gatekeeper/plugin-manifest category mapping where unrecognized custom protocols evaluate fail-closed as `"unclassified"` and are stripped), bind RFC 8628 device authorization to `dpop_jkt` with physical/visual proximity verification (6-digit SAS or FIDO2 hybrid BLE), hold `ephemeral_dpop_jwk` non-extractably in volatile RAM on the guest client (`Cache-Control: no-store`), and support instant local and remote revocation via the opaque, queryless `DELETE <guest_session_uri>`.
6. **Capability-Bound Hypermedia & Zero Path Concatenation:**
   - Clients and SDKs **MUST** navigate solely via flat, queryless, schema-validated `*_uri` / `uri` fields (`gatekeeper_uri`, `jwks_uri`, `guest_device_auth_uri`, `renegotiate_uri`, `guest_session_uri`, `endpoints[].uri`, `endpoints[].authz_info_uri`) mapped as `@id` in `schemas/scop-context.json` and paired with RFC 8288 `Link` headers (`https://w3id.org/scop/rel/*`).
   - Require `authz_info_uri` whenever `endpoints[i].uri` uses `coaps://`; never construct paths (such as `/scop/guest-session`, `/.well-known/jwks.json`, or `/authz-info`) by string concatenation, never adopt generic `_links` / `_embedded` wrappers (HAL/Siren/Hydra), never emit or follow HTTP `3xx` redirects on Step 2/Step 3 authenticated calls, abort if a `Link` header disagrees with its JSON `*_uri` field, pin `renegotiate_uri` and `guest_session_uri` strictly to the Step 1 `gatekeeper_uri` origin, and return `409 Conflict` (`epoch_revoked`) with `renegotiate_uri` (or MQTT v5 `DISCONNECT 0x87` User Properties `scop-error="epoch_revoked"` + `scop-renegotiate-uri`) on superseded `policy_epoch` tokens (with at most `1` automatic client re-handshake per epoch transition).

---

## 4. Editing & Versioning Rules for `scop-spec`
- **Additive Changes:** Backwards-compatible field additions and transport bindings increment the minor version (`v1.1` -> `v1.2`). Breaking wire or schema changes require a new ADR in `docs/adr/` and a major version bump (`v1.x` -> `v2.0`).
- **Schema & Vector Sync:** Any change to JSON payloads or error envelopes in `SPEC.md` **MUST** be reflected in `schemas/*.schema.json` and `vectors/*.json` in the same commit.
- **Sign-Off:** All commits to `scop-spec` **MUST** include a Developer Certificate of Origin sign-off (`git commit -s`).
