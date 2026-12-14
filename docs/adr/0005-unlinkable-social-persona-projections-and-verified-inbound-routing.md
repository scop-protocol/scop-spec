# ADR 0005: Unlinkable Social Persona Projections & Cryptographically Verified Inbound Routing

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

SCOP enables a Principal to participate in external federated and social networks (such as ActivityPub, Matrix, AT Protocol, or OAuth/OIDC relying parties) via selective persona documents (`/profile/projections/<plugin>.json`) stored in their Solid Pod. To preserve genuine persona isolation and prevent unauthorized inbound privilege escalation, three threats must be addressed:

1. **Cross-Persona Correlation via Asset Origins & Open Schemas:** Hosting a pseudonymous persona's `avatarUrl` on the Principal's root WebID domain (e.g., `https://sergio.example/public/avatar.png`) or sharing static asset hostnames across personas allows external servers to link every persona back to the Principal's real WebID. Similarly, permitting `additionalProperties: true` on `projectedIdentity` risks leaking unreviewed PII attributes into bridge plugins.
2. **Plugin Over-Privilege Against Solid Pod Storage:** Granting a third-party social bridge plugin direct Solid Pod read tokens risks exposing `/profile/gatekeeper.json` (the Principal's private `InnerCircle` social graph) and sibling `/profile/projections/*.json` files.
3. **Inbound Non-WebID Handle Spoofing:** External social protocols identify actors by native handles or actor URIs (e.g., `@alice@mastodon.example`, `@alice:matrix.example`) rather than Solid WebIDs with Solid-OIDC DPoP tokens. Allowing `inboundRouting.defaultTier` to be `"InnerCircle"` or `"Business"`, or matching external profiles purely by unverified bio links, enables trivial impersonation of trusted contacts.

## Decision

1. **Strict Attribute Minimization & Asset Unlinkability:**
   - `SCOPSocialPersonaProjection.projectedIdentity` enforces `"additionalProperties": false` in `schemas/social-projection.schema.json`.
   - When persona unlinkability is desired, `avatarUrl` and media assets **SHOULD** be served from a persona-isolated proxy or content-addressed origin distinct from the Principal's root WebID hostname.
   - Social bridge plugins **MUST NOT** receive raw Solid Pod credentials; the Gatekeeper fetches `/profile/projections/<plugin>.json` and pushes **only** that single validated projection object to the isolated plugin runtime.
2. **Mandatory `Unknown` Default Tier & Bidirectional Cryptographic Actor Linkage:**
   - `inboundRouting.defaultTier` is constrained to `"const": "Unknown"`.
   - An inbound message from an external non-WebID social network **MAY** be elevated to `InnerCircle` or `Business` **if and only if** the Gatekeeper verifies **both**:
     1. **Native Protocol Authenticity:** Cryptographic verification of the external network's transport/event signature (e.g., RFC 9421 HTTP Signature against the ActivityPub actor key, or Matrix federated event + E2EE Olm/Megolm device key).
     2. **Bidirectional WebID Back-Link:** The target member's HTTPS Solid WebID RDF document (already listed in `tiers.<Tier>.members`) explicitly asserts `<member_webid> scop:linkedSocialActor <external_actor_uri>` (or `as:alsoKnownAs`), **or** the Principal explicitly maps that verified external actor URI inside the member's policy entry.

## Consequences

- **Positive:** Guarantees cryptographic equivalence between WebID trust tiers and federated social bridges while preventing cross-persona deanonymization and Pod credential leakage.
- **Negative / Trade-off:** Trusted contacts communicating over external social bridges must publish a `scop:linkedSocialActor` / `as:alsoKnownAs` triple in their WebID (or be explicitly pinned by the Principal) to bypass `Unknown` DM filtering.
