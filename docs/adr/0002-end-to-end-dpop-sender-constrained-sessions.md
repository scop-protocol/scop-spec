# ADR 0002: End-to-End Solid-OIDC + DPoP Sender-Constrained Sessions

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

In decentralized agent-to-principal communication, two cryptographic failure modes routinely compromise session handshakes:

1. **Identity Provider Spoofing in Decentralized OIDC:** Unlike centralized OAuth ecosystems with a single hardcoded Authorization Server, Solid allows every Principal or Calling Entity to choose their own OIDC Identity Provider (`iss`). Verifying a JWT signature against `iss`'s `/.well-known/openid-configuration` JWKS proves only that `iss` signed the token—it does **not** prove that `iss` is authorized to assert `webid: "https://alice.example/profile/card#me"`. Without dereferencing Alice's WebID RDF profile to confirm `<alice#me> solid:oidcIssuer <iss>`, any rogue IdP on the internet can mint valid tokens impersonating `InnerCircle` members.
2. **Post-Handshake Bearer Downgrade:** If a protocol enforces RFC 9449 Demonstration of Proof-of-Possession (DPoP) during capability negotiation (`POST /scop/access`) but issues plain RFC 6750 `Authorization: Bearer` JWTs for subsequent execution (`POST /mcp`, WebRTC signaling), sender constraint is lost immediately after the handshake. Any leaked token in proxy logs, middleboxes, or telemetry traces can be replayed from arbitrary hosts, and tokens lacking strict per-endpoint `aud` and `scop_protocol` claims can be replayed across sibling endpoints (`/rtc/audio` -> `/mcp`).

## Decision

1. **Unconditional W3C Solid-OIDC + RFC 9449 DPoP Verification on Handshake:**
   - Gatekeepers in **all** environments (production, staging, and local development—using ephemeral local test IdPs rather than auth-bypass flags) **MUST** validate both the Solid-OIDC token and the `DPoP` proof whenever `Authorization` is supplied or `caller_webid` is claimed.
   - Gatekeepers **MUST** dereference the claimed `webid` over HTTPS and verify the RDF triple `<webid> <http://www.w3.org/ns/solid/terms#oidcIssuer> <iss>` prior to trusting `iss`'s signing keys.
   - Gatekeepers **MUST** verify `dpop.header.typ == "dpop+jwt"`, a mutually supported asymmetric `alg` registered in the IANA JOSE Algorithms registry (matching the Gatekeeper's `supported_algs` policy, including classical, hybrid, or NIST post-quantum signature schemes), `BASE64URL(HASH(JCS(dpop.header.jwk))) === oidc_token.cnf.jkt` (using a `>= 256`-bit collision-resistant digest; SHA-256 baseline per RFC 7638), `htm`, `htu`, `ath`, `|now - iat| <= 60` seconds (enabling bounded `120s` TTL eviction on the single-use `jti` cache), and optional server-issued `DPoP-Nonce` challenges.
2. **Anonymous `Unknown` vs. Spoofed Identity Disambiguation:**
   - Requests omitting `Authorization`, `DPoP`, **and** `caller_webid` are evaluated strictly under the unauthenticated `Unknown` tier.
   - Requests asserting `caller_webid` without valid `Authorization` and `DPoP` headers **MUST** fail with `401 Unauthorized` (`WWW-Authenticate: DPoP algs="<space-delimited IANA JOSE alg identifiers>"` reflecting `supported_algs`). Requests where `caller_webid` differs from the authenticated OIDC `webid` **MUST** fail with `403 Forbidden`.
3. **End-to-End DPoP Session Tokens (`SCOPSessionJWT`):**
   - Negotiated endpoints in `SCOPAccessResponse` issue a `session_token` (`typ: "scop-session+jwt"`, signed with an IANA JOSE asymmetric signature algorithm matching `supported_algs`) containing `iss`, `sub`, exact endpoint `aud` (`endpoints[i].uri`), `scop_protocol`, `cnf.jkt` (bound to the caller's DPoP key thumbprint), `iat`, `nbf`, `exp`, `jti`, `policy_epoch`, `device_trust`, and (for MCP) `permitted_tools`.
   - Step 3 HTTP requests (`POST <endpoints[i].uri>` for MCP or WHIP/WHEP WebRTC signaling) **MUST** present `Authorization: DPoP <session_token>` alongside a fresh `DPoP` proof JWT (`ath = BASE64URL(HASH(session_token))` with `>= 256`-bit collision resistance). Plain `Authorization: Bearer` tokens are prohibited in SCOP v1.0.

## Consequences

- **Positive:** Achieves end-to-end cryptographic proof-of-possession across both negotiation and execution; stolen `session_token` strings are useless without the caller's private key, and cross-endpoint token replay is cryptographically rejected via exact `aud` + `scop_protocol` + `htu` binding.
- **Positive:** Eliminates `DEV_MODE` / non-production `caller_webid` spoofing vulnerabilities and bounds `jti` replay cache memory consumption.
- **Negative / Trade-off:** Calling Entities generate one asymmetric `DPoP` proof signature per Step 3 HTTP request in exchange for eliminating bearer-token replay.
