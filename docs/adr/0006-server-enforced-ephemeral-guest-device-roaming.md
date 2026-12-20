# ADR 0006: Server-Enforced Ephemeral Guest Device Roaming & Remote Kill-Switch

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

Principals occasionally need temporary access to scoped messaging or social projections from borrowed or untrusted hardware (e.g., an airport kiosk, hotel workstation, conference terminal, or friend's tablet) without typing passwords or leaving forensic credentials behind.

Three critical security flaws arise if guest roaming is modeled purely as a client-side discipline:

1. **Untrusted-Host Enforcement Inversion:** An untrusted borrowed host cannot be trusted to enforce `guestDevicePolicy` (`suppressedTiers`, `allowedSocialProjections`, vault suppression) against itself. If the borrowed device receives a general Solid-OIDC Pod token, compromised client software can ignore `guestDevicePolicy` and exfiltrate `InnerCircle` vaults directly.
2. **RFC 8628 QR Phishing / Session Fixation:** Standard OAuth 2.0 Device Authorization Grant (RFC 8628) lacks physical proximity verification. A remote attacker can initiate a device flow bound to the attacker's keypair and trick the Principal into scanning a phished `verification_uri_complete` QR code.
3. **Connectivity-Loss Teardown Failure & Forensic Residuals:** If a borrowed kiosk loses Wi-Fi, crashes, or is physically taken before local logout, purely client-side RAM wiping or stateless long-lived JWTs leave the session active. Furthermore, modern browsers and OSes retain residual artifacts in disk caches, `bfcache`, session-restore files, swap partitions, and crash dumps unless explicit cryptographic and HTTP cache-control mitigations are mandated.

## Decision

1. **Strict Trust-Boundary Separation (Server-Side `guestDevicePolicy` Enforcement):**
   - SCOP separates the **Borrowed Guest Client** (untrusted hardware) from the Principal's **Trusted Gatekeeper / Authorization Server** (Principal-controlled cloud or home node).
   - The Borrowed Guest Client **NEVER** receives raw Solid Pod storage tokens. Instead, the Trusted Gatekeeper enforces `guestDevicePolicy` **server-side**: `InnerCircle` (and any other `suppressedTiers`) member lists, vaults, and non-allowlisted `/profile/projections/*.json` documents are withheld prior to network transmission.
2. **Proximity- & DPoP-Bound Cross-Device Authorization:**
   - The Borrowed Guest Client generates a non-extractable EC P-256 keypair in volatile RAM (`ephemeral_dpop_jwk`) and binds `dpop_jkt = thumbprint(ephemeral_dpop_jwk)` at the initial RFC 8628 Device Authorization Request (RFC 9449 §10).
   - Approval on the Principal's primary Passkey authenticator **MUST** require proximity or visual channel binding: either FIDO2/WebAuthn hybrid BLE proximity transport or manual confirmation of a dynamic 6-digit Short Authentication String (SAS) rendered locally on the guest screen (forbidding one-tap blind `verification_uri_complete` grants).
   - Issued `ephemeral_guest` access tokens use short rolling lifetimes (`<= 120` seconds) renewable only up to `guestDevicePolicy.maxSessionTtlSeconds` (`30..3600s`), ensuring network loss fails closed within at most two minutes.
3. **Normative `DELETE <guest_session_uri>` Local & Remote Kill-Switch:**
   - Hosted on the **Trusted Gatekeeper** at an opaque, queryless path-bound `guest_session_uri` delivered to both the Borrowed Guest Client and the Principal's primary authenticator during cross-device approval (see [ADR 0007](./0007-capability-bound-hypermedia-and-epoch-recovery.md)), `DELETE <guest_session_uri>` accepts authentication from **either** the guest's `ephemeral_dpop_jwk` **or** owner-level Solid-OIDC DPoP from the Principal's primary authenticator (`dpop.payload.htu === guest_session_uri`).
   - Upon invocation, the Trusted Gatekeeper immediately revokes the server-side guest session (`policy_epoch` bump / `jkt` denylist) and returns `204 No Content` with `Cache-Control: no-store` and `Clear-Site-Data: "cache", "cookies", "storage", "executionContexts"`.
4. **Client Forensic Mitigations & Honest Threat Disclosure:**
   - Browser/WebView guest clients **MUST** generate WebCrypto keys with `extractable: false`, forbid `IndexedDB`/`localStorage`/`sessionStorage`, and disable `bfcache`. Native guest clients **MUST** lock secret pages (`mlock`/`VirtualLock`), exclude them from core dumps (`MADV_DONTDUMP`), clear touched clipboard buffers, and zeroize memory (`explicit_bzero`) on teardown, screen lock, or visibility loss.
   - `SPEC.md` explicitly discloses that physical hardware keyloggers, DMA attacks, or kernel-compromised guest hosts remain bounded by server-side `suppressedTiers` rather than client-side guarantees.

## Consequences

- **Positive:** Transforms Ephemeral Guest Roaming from an aspirational client guideline into a cryptographically sound, server-enforced zero-trust capability model with an instant remote kill-switch.
- **Negative / Trade-off:** Requires the Principal's Trusted Gatekeeper to maintain lightweight server-side state for active `ephemeral_guest` sessions (`session_id`, `jkt`, cumulative `maxSessionTtlSeconds` deadline).
