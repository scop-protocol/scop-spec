# ADR 0001: Self-Sovereign WebID Discovery & Multi-Tenant Origin Safety

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

Conventional communication, agent-invocation, and identity-routing protocols rely on centralized directory servers, vendor relay clouds, or intermediary lookup tokens to map a person or device identifier to an active session endpoint. Central registries create single points of surveillance, censorship, metadata correlation, and service lock-in.

SCOP eliminates central registries by resolving a Principal's **Gatekeeper Node** directly from their W3C WebID or origin domain. However, in the W3C Solid ecosystem, Principals operate under two distinct hosting topologies:

1. **Single-Principal Sovereign Domains** (e.g., `https://sergio.example/profile/card#me`), where the Principal controls the entire DNS origin including `/.well-known/scop`.
2. **Multi-Tenant Solid Pod Providers** (e.g., `https://pods.community.example/alice/profile/card#me` and `https://pods.community.example/bob/profile/card#me`), where hundreds of independent Principals share a single HTTPS origin and none of them should trust a static host-root `/.well-known/scop` document to speak on their behalf.

Without a normative RDF vocabulary namespace, deterministic resolution precedence, and bidirectional `principal_webid` binding checks, an unbound `GET /.well-known/scop` endpoint on a shared host can hijack session discovery for arbitrary tenants.

## Decision

1. **Canonical SCOP RDF Namespace:** We define the SCOP vocabulary namespace IRI as `https://w3id.org/scop/ns#` (conventional prefix `scop:`), backed by a machine-readable JSON-LD context (`schemas/scop-context.json`).
2. **Primary Discovery via WebID RDF (`scop:gatekeeper`):** Calling Entities **MUST** first dereference the Principal's HTTPS WebID profile document (`text/turtle` or `application/ld+json`) and resolve `<principal_webid> scop:gatekeeper ?target`. Because the WebID document sits inside the Principal's own Solid container ACL/ACP boundary, it is authoritative on both single-tenant and multi-tenant hosts.
3. **Constrained Fallback (`GET /.well-known/scop`):** Only when the WebID RDF document does not declare a `scop:gatekeeper` triple **MAY** a Calling Entity query `GET /.well-known/scop` on the WebID's HTTPS origin (optionally passing `?webid=<percent_encoded_webid>` for multi-tenant hosts that delegate discovery dynamically).
4. **Mandatory Identity & Transport Verification:**
   - All WebIDs, discovery endpoints, and `gatekeeper_uri` values **MUST** use `https://` (TLS 1.3 or later required).
   - When consuming a `SCOPDiscoveryDocument` (`schemas/discovery.schema.json`), the Calling Entity **MUST** verify that `principal_webid` is byte-identical (RFC 3986 normalized) to the intended Principal WebID. Any mismatch **MUST** immediately abort discovery as a security violation.
   - Implementations **MUST NOT** introduce any centralized directory server or opaque third-party lookup token.

## Consequences

- **Positive:** Preserves 100% self-sovereign HTTP/DNS/WebID decentralization while preventing shared-origin privilege escalation on multi-tenant Solid Pod providers.
- **Positive:** Enables two independent teams to emit and parse `scop:gatekeeper` triples in Turtle and JSON-LD without out-of-band namespace conventions.
- **Negative / Trade-off:** Calling Entities must support parsing at least `application/ld+json` or `text/turtle` when dereferencing WebID profiles rather than relying solely on host-root JSON `.well-known` endpoints.
