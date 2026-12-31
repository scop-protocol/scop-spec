# Contributing to `scop-spec`

Thank you for helping evolve **SCOP** (*Sovereign Capability & Session Handshake Protocol*). Because `scop-spec` serves as the normative wire, schema, and cryptographic reference for independent implementations, all contributions follow strict open-standards governance.

---

## 1. Repository Scope Guardrails

- **Spec-Only Repository:** Do **NOT** submit application or runtime implementation code (Elixir, Rust, Go, TypeScript, Python, Swift, Kotlin, Flutter, etc.) to `scop-spec`. Keep Gatekeeper servers, client SDKs, and social bridge runtimes in dedicated implementation repositories.
- **Permitted Deliverables:**
  - Normative protocol text (`SPEC.md`)
  - Architecture Decision Records (`docs/adr/NNNN-*.md` and `docs/adr/template.md`)
  - Official specification visual assets (`docs/assets/*.svg`)
  - JSON Schemas (Draft 2020-12) and JSON-LD `@context` vocabularies (`schemas/*.json`)
  - Conformance test vectors (`vectors/*.json`)
  - Governance, security, citation, and CI validation metadata (`AGENTS.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CITATION.cff`, `LICENSE`, `.github/`)

---

## 2. Step-by-Step Contribution Workflow

1. **Open an Issue or Discussion first** (skip only for trivial typo/editorial fixes):
   - Use the appropriate form under [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) (*Specification Clarification*, *Protocol Profile Proposal*, or *Conformance Bug*).
   - For security, cryptographic, or safety-interlock vulnerabilities, follow [`SECURITY.md`](./SECURITY.md) privately instead of filing a public issue.
2. **Fork and create a branch** from `main` (e.g., `docs/clarify-dpop-nonce`, `feat/profile-ros2`, `fix/vec-03-schema`).
3. **Draft an ADR when required** (see Section 4):
   - Pick the next sequential 4-digit number (currently `0009` after [`ADR 0008`](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)).
   - Copy [`docs/adr/template.md`](./docs/adr/template.md) to `docs/adr/NNNN-short-title.md` and add a row to [`docs/adr/README.md`](./docs/adr/README.md).
4. **Update `SPEC.md`, `schemas/`, `vectors/`, and `AGENTS.md` atomically** (Section 5).
5. **Run the validation checks locally** (Section 5) before pushing.
6. **Sign off every commit with DCO 1.1** (`git commit -s`, Section 6).
7. **Open a Pull Request** targeting `main` and complete the checklist in [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md). All checks in the `validate-spec` workflow must pass.

---

## 3. Proposing New Protocol Profiles (`supported_protocols`)

SCOP v1.1 defines an open `supported_protocols` namespace (`^[a-z0-9][a-z0-9._-]*$`, `1..64` chars):

- **Vendor or Experimental Profiles (No PR Required):** Use collision-free reverse-DNS naming (`com.vendor.<profile>`, `org.example.<profile>`) or experimental prefixes (`x-<vendor>-<profile>`). Follow the mandatory four-point security contract in [`SPEC.md` §2.5](./SPEC.md) (encrypted transport only, asymmetric PoP + `aud` pinning, partitioned `permitted_tools` with text hygiene, and `policy_epoch` revocation + fail-closed `"unclassified"` guest stripping).
- **Well-Known SCOP Profiles (PR Required):** To standardize a vendor-neutral `<family>-<version>` profile in `SPEC.md` (e.g., like `mqtt-v5` or `matter-1.4`), open a **Protocol Profile Proposal** issue first, then submit a PR containing:
  1. Normative execution binding section in `SPEC.md` §2.4;
  2. Normative Stage 2 (`EmergencyOnly`) and Stage 3 (`ephemeral_guest` category) rules in `SPEC.md` §3.1;
  3. An ADR in `docs/adr/NNNN-*.md` documenting security and transport trade-offs; and
  4. At least one positive (and, if applicable, guest-suppression) conformance vector in `vectors/handshake-conformance-vectors.json`.

---

## 4. Versioning & Architecture Decision Records (ADRs)

- **Patch Releases (`v1.1.0` -> `v1.1.1`):** Editorial clarifications, typo fixes, regex portability fixes, and additional conformance vectors that do not alter wire behavior.
- **Minor Releases (`v1.1` -> `v1.2`):** Backwards-compatible optional field additions, new well-known transport bindings, or new social projection capabilities.
- **Major Releases (`v1.x` -> `v2.0`):** Any breaking wire format, HTTP status, cryptographic verification, or JSON Schema constraint change **MUST** be accompanied by a new Architecture Decision Record in `docs/adr/NNNN-short-title.md`.

---

## 5. Atomic Schema & Vector Synchronization + Local Validation

Every pull request that modifies a JSON payload, claim structure, or error code in `SPEC.md` **MUST** in the **same commit**:

1. Update the corresponding schema(s) under `schemas/*.schema.json` (and `schemas/scop-context.json` if adding a URI property);
2. Update or add conformance test vectors under `vectors/*.json` (including valid decoded sample JWTs matching `schemas/session-token-claims.schema.json`); and
3. Ensure all automated checks in [`.github/workflows/validate-spec.yml`](./.github/workflows/validate-spec.yml) pass:
   - Draft 2020-12 validity for every `schemas/*.schema.json` and JSON-LD `@context` validity for `schemas/scop-context.json`;
   - Cross-engine regex portability (both Python `re` and Go RE2 `regexp.Compile`—avoid double-escaped `\\uXXXX` or lookaheads);
   - Validation of `policy_fixture`, all `request` / `invalid_request` / `expected_response` entries, and decoded `session_token` JWTs in `vectors/*.json`;
   - Validation of all fenced ` ```json ` examples in `SPEC.md`;
   - `CITATION.cff` CFF 1.2.0 metadata validation;
   - Relative Markdown link integrity; and
   - DCO `Signed-off-by` trailers on every non-merge commit.

To verify locally (requires Python 3.12+ and Go for RE2 checks):

```bash
python3 -m pip install --user jsonschema pyyaml
# Then inspect or run the checks from .github/workflows/validate-spec.yml
```

*(If you have [`act`](https://github.com/nektos/act) installed, you can run `act pull_request -W .github/workflows/validate-spec.yml` directly.)*

---

## 6. Developer Certificate of Origin (DCO 1.1) & Patent Grant

All commits to `scop-spec` **MUST** include a `Signed-off-by` trailer (`git commit -s`) certifying compliance with the **Developer Certificate of Origin Version 1.1** (https://developercertificate.org/) and assenting to the repository's **OWFa 1.0** / **Apache-2.0** licensing in [`LICENSE`](./LICENSE):

```text
Signed-off-by: Jane Doe <jane.doe@example.org>
```

The `validate-spec` CI check enforces this trailer on pull requests.

---

## 7. Governance & Editorial Review

- Changes are reviewed by the **SCOP Specification Editors** for strict adherence to the six invariants in [`AGENTS.md`](./AGENTS.md), backwards compatibility, and cross-repo alignment with the showcase site (`scop-protocol/scop-protocol.github.io`) and reference implementations.
- Minor and patch changes merge once `validate-spec` passes, review threads are resolved, and at least one maintainer approves.
- Breaking changes (`v2.0`) require an accepted ADR and explicit community review via Issues/Discussions before merging.
- Participation in this repository is governed by our [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).
