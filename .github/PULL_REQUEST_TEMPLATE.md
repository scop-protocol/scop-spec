## Summary

Describe what changed and why. Reference the related Issue, Discussion, or ADR (e.g., `Fixes #12`, `ADR 0009`).

## Checklist

- [ ] **Spec-Only Scope:** No application/runtime source code (Elixir, Rust, Go, TypeScript, Python, etc.) is added.
- [ ] **Atomic Schema & Vector Sync:** If a wire payload, claim, error code, or policy field changed, the matching `schemas/*.schema.json` (plus `schemas/scop-context.json` for new URI properties) and `vectors/*.json` entries are updated in this PR.
- [ ] **ADR Included (if breaking or adding a well-known profile):** Added `docs/adr/NNNN-short-title.md` and updated `docs/adr/README.md`.
- [ ] **Validation Passing:** Verified locally or via `validate-spec` CI (Draft 2020-12 schemas, Go/RE2 regexes, vectors/JWTs, `SPEC.md` examples, `CITATION.cff`, links).
- [ ] **DCO 1.1 Sign-Off:** Every commit includes a `Signed-off-by:` trailer (`git commit -s`) assenting to OWFa 1.0 / Apache-2.0 licensing in `LICENSE`.
