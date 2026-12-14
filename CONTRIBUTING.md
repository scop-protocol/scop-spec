# Contributing to `scop-spec`

Thank you for helping evolve **SCOP** (*Sovereign Capability & Session Handshake Protocol*). Because `scop-spec` serves as the normative wire, schema, and cryptographic reference for independent implementations, all contributions follow strict open-standards governance.

---

## 1. Repository Scope Guardrails

- **Spec-Only Repository:** Do **NOT** submit application or runtime implementation code (Elixir, Rust, Go, TypeScript, Python, Swift, Kotlin, Flutter, etc.) to `scop-spec`. Keep Gatekeeper servers, client SDKs, and social bridge runtimes in dedicated implementation repositories.
- **Permitted Deliverables:**
  - Normative protocol text (`SPEC.md`)
  - Architecture Decision Records (`docs/adr/NNNN-*.md`)
  - JSON Schemas (Draft 2020-12) and JSON-LD `@context` vocabularies (`schemas/*.json`)
  - Conformance test vectors (`vectors/*.json`)
  - Governance and citation metadata (`AGENTS.md`, `CONTRIBUTING.md`, `CITATION.cff`, `LICENSE`)

---

## 2. Versioning & Architecture Decision Records (ADRs)

- **Patch Releases (`v1.0.0` -> `v1.0.1`):** Editorial clarifications, typo fixes, and additional conformance vectors that do not alter wire behavior.
- **Minor Releases (`v1.0` -> `v1.1`):** Backwards-compatible optional field additions, new transport bindings, or new social projection capabilities.
- **Major Releases (`v1.x` -> `v2.0`):** Any breaking wire format, HTTP status, cryptographic verification, or JSON Schema constraint change **MUST** be accompanied by a new Architecture Decision Record in `docs/adr/NNNN-short-title.md`.

---

## 3. Atomic Schema & Vector Synchronization

Every pull request that modifies a JSON payload, claim structure, or error code in `SPEC.md` **MUST** in the **same commit**:

1. Update the corresponding schema(s) under `schemas/*.schema.json`;
2. Update or add conformance test vectors under `vectors/*.json`; and
3. Validate that all JSON schemas conform to JSON Schema Draft 2020-12 and that every JSON example in `SPEC.md` and `vectors/*.json` passes validation.

---

## 4. Developer Certificate of Origin (DCO 1.1) & Patent Grant

All commits to `scop-spec` **MUST** include a `Signed-off-by` trailer (`git commit -s`) certifying compliance with the **Developer Certificate of Origin Version 1.1** (https://developercertificate.org/) and assenting to the repository's OWFa 1.0 / Apache-2.0 licenses in [`LICENSE`](./LICENSE):

```text
Signed-off-by: Jane Doe <jane.doe@example.org>
```
