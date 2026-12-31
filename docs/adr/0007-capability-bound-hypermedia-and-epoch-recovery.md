# ADR 0007: Capability-Bound Hypermedia, RFC 8288 Link Parity & Mid-Session Epoch Recovery

- **Status:** Accepted (SCOP v1.0; amended by [ADR 0008](./0008-extensible-protocol-profiles-and-deployment-topologies.md) in SCOP v1.1)
- **Date:** 2026-12-20
- **Deciders:** SCOP Specification Editors

## Context

Early drafts of SCOP eliminated hardcoded execution paths by returning `endpoints[].uri` dynamically from capability negotiation, yet still relied on out-of-band URI conventions in several lifecycle transitions—such as `DELETE /scop/guest-session?session_id=...` for guest teardown, `/.well-known/jwks.json` for isolated verifier plugins, `/authz-info` for ACE-OAuth CoAP endpoints, and reusing `403 policy_denied` when a mid-session `policy_epoch` bump invalidated an active `session_token`.

At the same time, generic REST hypermedia envelopes (such as HAL `_links`/`_embedded`, Siren, or Hydra state graphs) introduce severe security and cryptographic hazards for a sender-constrained protocol:

1. **DPoP `htu` & Signing-Oracle Risks:** RFC 9449 strips query and fragment components when computing `htu` (`scheme + authority + path`). Query-parameterized teardown URLs (`?session_id=...`) fail to bind the specific session ID inside `htu`. Worse, unconstrained HTTP `3xx` redirects or cross-origin hypermedia links from delegated data-plane workers can trick a Calling Entity into forwarding its Solid-OIDC token or signing fresh DPoP proofs for attacker-controlled hosts.
2. **Presence & State-Graph Leakage:** Exposing generic hypermedia transition graphs to unauthenticated or `Unknown` callers leaks which capabilities, guest sessions, or lifecycle states exist on the Principal's Gatekeeper.
3. **Ambiguous `policy_epoch` Recovery:** Returning `403 policy_denied` when a vehicle shifts from `parked` to `driving` (`policy_epoch` increment) prevents autonomous AI agents and WebRTC clients from distinguishing a **recoverable context shift** (where immediate re-handshake yields downgraded audio-only or narrowed MCP tools) from a **terminal policy denial** (such as `EmergencyOnly`).

## Decision

SCOP v1.0 adopts **Capability-Bound Hypermedia**—explicit, flat, queryless `*_uri` properties paired with RFC 8288 `Link` headers and strict cryptographic origin pinning—while prohibiting generic `_links`/`_embedded` wrappers and authenticated `3xx` redirects:

1. **Privacy-Gated Flat `*_uri` Properties (Zero Client Path Concatenation):**
   - **`SCOPDiscoveryDocument` (`schemas/discovery.schema.json`):** Retains required `gatekeeper_uri` and adds optional `jwks_uri` (replacing hardcoded `/.well-known/jwks.json`) and optional `guest_device_auth_uri` (for Gatekeeper-brokered RFC 8628 bootstrap).
   - **`SCOPAccessResponse` (`schemas/access-response.schema.json`):**
     - `renegotiate_uri`: **REQUIRED** when `status == "granted_scoped"`; **MUST** be omitted when `matched_tier == "Unknown"`.
     - `guest_session_uri`: **REQUIRED** when `device_context.device_trust == "ephemeral_guest"` (and delivered simultaneously to the Principal's primary authenticator upon cross-device approval for one-tap remote `DELETE` kill-switch); **MUST** be omitted when `matched_tier == "Unknown"`.
     - `endpoints[].authz_info_uri`: **REQUIRED** when `endpoints[].protocol == "coap-v1"` (replacing hardcoded `/authz-info`). *(Amended in SCOP v1.1 by ADR 0008: required for any `endpoints[i].uri` using `coaps://`, regardless of `protocol`.)*
   - **Queryless Opaque Path Binding:** `gatekeeper_uri`, `renegotiate_uri`, `guest_session_uri`, `jwks_uri`, `guest_device_auth_uri`, and `authz_info_uri` **MUST NOT** contain query (`?`) or fragment (`#`) components, ensuring RFC 9449 DPoP `htu` cryptographically commits to the exact capability or guest-session resource.
2. **Recoverable `409 Conflict` (`epoch_revoked`) State Transition:**
   - When a Step 3 endpoint rejects a `SCOPSessionJWT` solely because `token.policy_epoch` has been superseded by a safety or mode transition, it **MUST** return `409 Conflict` (`application/problem+json`) with `error_code: "epoch_revoked"`, `type: "https://w3id.org/scop/problems/epoch-revoked"`, a required `renegotiate_uri` field in `SCOPProblemDetails`, and a matching RFC 8288 `Link` header.
   - Step 3 `401 auth_required` responses on expired `session_token` credentials **MAY** likewise include `renegotiate_uri`.
   - Calling Entities **MUST** perform at most **one** automatic re-handshake per `policy_epoch` transition to prevent retry storms, halting immediately on `403 policy_denied`.
3. **RFC 8288 `Link` Relation Types, W3C JSON-LD Context Header & Body/Header Parity:**
   - Standardize extension link relation URIs under `https://w3id.org/scop/rel/` (`gatekeeper`, `renegotiate`, `guest-session`, `guest-device-auth`, `jwks`), alongside `rel="ice-server"` (RFC 9725) and `Link: <https://w3id.org/scop/v1/schemas/scop-context.json>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"`.
   - Every `*_uri` and `uri` property is mapped with `"@type": "@id"` in `schemas/scop-context.json`, keeping wire JSON flat without inline `@context` properties.
   - **Integrity Parity Rule:** If an HTTP response carries both a `Link` header and a corresponding JSON body `*_uri` property for the same relation and their values are not byte-identical, the client **MUST** abort the transaction as a proxy/header-tampering violation.
4. **Redirect Prohibition & Control-Plane vs. Data-Plane Origin Pinning:**
   - HTTP `3xx` redirects **MUST NOT** be emitted by servers or followed by clients on any Step 2 or Step 3 endpoint (`<= 3` `https://` redirects are permitted solely during Step 1 `GET` WebID RDF discovery).
   - **Control-Plane Pinning:** `renegotiate_uri` and `guest_session_uri` **MUST** share the exact HTTPS origin (`scheme + host + port`) of the verified Step 1 `gatekeeper_uri`. Migrating a Gatekeeper to a new origin requires fresh Step 1 WebID RDF re-discovery.
   - **Data-Plane `aud` Delegation:** `endpoints[].uri` and `endpoints[].authz_info_uri` **MAY** target delegated media/IoT origins (`https://`, `wss://`, `coaps://`) because they receive only Gatekeeper-signed `SCOPSessionJWT` tokens pinned to `aud === endpoints[i].uri`—never the caller's Solid-OIDC identity token. *(Amended in SCOP v1.1 by ADR 0008: extended to any encrypted scheme, including `mqtts://` and custom encrypted transports.)*

## Consequences

- **Positive:** Eliminates all client URI string concatenation, enables deterministic sub-second recovery from safety/mode `policy_epoch` transitions (including non-JSON WHIP/WHEP SDP signaling via `Link` headers), binds exact guest-session IDs inside DPoP `htu`, and blocks cross-origin DPoP signing-oracle attacks.
- **Negative / Trade-off:** Gatekeepers must include `renegotiate_uri` on `granted_scoped` and `409 epoch_revoked` payloads and validate same-origin invariants when behind reverse proxies.
