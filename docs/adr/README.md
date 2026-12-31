# SCOP Architecture Decision Records (ADRs)

This directory records the foundational architectural, cryptographic, extensibility, and privacy design decisions governing **SCOP v1.0–v1.1** (*Sovereign Capability & Session Handshake Protocol*).

| ADR | Title | Status |
| :--- | :--- | :---: |
| [ADR 0001](./0001-self-sovereign-webid-discovery.md) | Self-Sovereign WebID Discovery & Multi-Tenant Origin Safety | Accepted (`v1.0`) |
| [ADR 0002](./0002-end-to-end-dpop-sender-constrained-sessions.md) | End-to-End Solid-OIDC + DPoP Sender-Constrained Sessions | Accepted (`v1.0`) |
| [ADR 0003](./0003-deterministic-three-way-intersection-and-safety-interlocks.md) | Deterministic Three-Way Capability Intersection, Runtime Safety Interlocks & IANA Scheduling | Accepted (`v1.0`) |
| [ADR 0004](./0004-privacy-minimized-responses-and-bidirectional-prompt-isolation.md) | Privacy-Minimized Responses, RFC 9457 Error Model & Bidirectional Prompt Isolation | Accepted (`v1.0`) |
| [ADR 0005](./0005-unlinkable-social-persona-projections-and-verified-inbound-routing.md) | Unlinkable Social Persona Projections & Cryptographically Verified Inbound Routing | Accepted (`v1.0`) |
| [ADR 0006](./0006-server-enforced-ephemeral-guest-device-roaming.md) | Server-Enforced Ephemeral Guest Device Roaming & Remote Kill-Switch | Accepted (`v1.0`) |
| [ADR 0007](./0007-capability-bound-hypermedia-and-epoch-recovery.md) | Capability-Bound Hypermedia, RFC 8288 Link Parity & Mid-Session Epoch Recovery | Accepted (`v1.0`; amended `v1.1`) |
| [ADR 0008](./0008-extensible-protocol-profiles-and-deployment-topologies.md) | Extensible Protocol Profiles, Wire-Interoperable IoT Bindings & Reference Deployment Topologies | Accepted (`v1.1`) |

To propose a new architectural or breaking change, copy [`template.md`](./template.md) to `NNNN-short-title.md` and follow [`CONTRIBUTING.md`](../../CONTRIBUTING.md).
