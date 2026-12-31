# Security Policy

SCOP (*Sovereign Capability & Session Handshake Protocol*) governs cryptographic authentication, sender-constrained capability delegation, privacy minimization, and physical safety interlocks. We take specification and schema security vulnerabilities seriously.

---

## Reporting a Vulnerability

**Please do NOT report security vulnerabilities in public GitHub Issues or Discussions.**

Report specification flaws, schema validation bypasses, cryptographic weaknesses, or safety-interlock vulnerabilities privately using **GitHub Security Advisories**:

- **Report Privately:** https://github.com/scop-protocol/scop-spec/security/advisories/new

Include, where applicable:
1. Affected file(s) and section(s) (e.g., `SPEC.md` §6.1, `schemas/access-response.schema.json`, `vectors/handshake-conformance-vectors.json`);
2. A concrete attack scenario or proof-of-concept payload (e.g., invalid JSON bypassing a schema guard, DPoP `htu` confusion, cross-origin redirect or origin-pinning bypass, or safety-interlock downgrade bypass);
3. Recommended mitigation or specification clarification, if known.

---

## Scope

**In scope for `scop-spec`:**
- Weaknesses in SCOP's normative discovery, Solid-OIDC + DPoP / `SCOP-DPOP-1` PoP, `policy_epoch`, or hypermedia origin-pinning rules;
- JSON Schema Draft 2020-12 gaps that allow cleartext schemes, unvalidated control/Bidi characters, privacy-redaction leaks on `Unknown` responses, or `guestDevicePolicy` bypasses;
- Conformance vectors that assert insecure or non-conforming behavior;
- Vulnerabilities in `AGENTS.md` invariants that would steer conforming implementations into insecure defaults.

**Out of scope:**
- Bugs in downstream server, client, or adapter implementations (`scop-gateway-server`, `scop-client-gateway`, `scop-adapters`, or third-party runtimes) — please report those in their respective repositories.

---

## Coordinated Disclosure Timeline

- **Acknowledgment:** Within **72 hours** of report submission.
- **Triage & Assessment:** Within **7 days** we will confirm severity and agree on a remediation plan.
- **Remediation & Advisory:** Fixes land via a versioned spec update (plus ADR if breaking) and updated conformance vectors, accompanied by a published GitHub Security Advisory crediting the reporter unless anonymity is requested.

## Supported Versions

| Spec Version | Security Fixes |
| :--- | :---: |
| `v1.1.x` (current) | Supported |
| `v1.0.x` | Security fixes only (upgrade to `v1.1.x` recommended) |
| `< v1.0` | Unsupported |
