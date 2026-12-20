# ADR 0004: Privacy-Minimized Responses, RFC 9457 Error Model & Bidirectional Prompt Isolation

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

Because a Principal's Gatekeeper URI is publicly discoverable from their WebID, hostile actors and automated bots can probe `POST /scop/access` at high frequency. This creates three severe privacy, interoperability, and agentic-security hazards:

1. **Physical Presence & Stalking Oracle:** Returning `active_mode` (`Traveling`, `FocusWork`, `EmergencyOnly`) or `device_context` (`device_type: "vehicle"`, `motion_state: "driving"`) to unauthenticated or `Unknown` callers exposes real-time telemetry indicating when a Principal has left their home or is driving in transit.
2. **Undefined Rejection & Empty-Intersection Semantics:** Requiring `endpoints.minItems: 1` without a standardized error envelope leaves Gatekeepers unable to represent policy denials (such as `EmergencyOnly`), rate-limit throttling, DPoP nonce challenges, or empty three-way capability intersections (`∅`).
3. **Bidirectional Indirect Prompt Injection & UI Spoofing:** Autonomous AI agents exist on **both** ends of a SCOP handshake. A malicious Calling Entity can inject control characters, Unicode bidirectional overrides (`U+202E`), or system-prompt hijacks via `intent` into a Principal's local triage agent or notification banner; conversely, a malicious Gatekeeper can embed prompt-injection instructions in `endpoints[].constraints` or open `additionalProperties` fields consumed by the Calling Entity's AI agent.

## Decision

1. **Telemetry & Hypermedia Redaction by Trust Tier:**
   - When `matched_tier == "Unknown"`, Gatekeepers **MUST** omit `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri` from `SCOPAccessResponse` (enforced structurally in `schemas/access-response.schema.json`).
   - When `matched_tier == "Business"`, Gatekeepers **SHOULD** omit `device_context` unless explicitly permitted by Principal policy.
2. **RFC 9457 Problem Details Error Envelope (`application/problem+json`):**
   - All non-`2xx` HTTP responses from SCOP handshake, MCP, and guest-session teardown endpoints **MUST** return `application/problem+json` conforming to `schemas/problem-details.schema.json` using canonical `https://w3id.org/scop/problems/<slug>` problem types (`invalid-request`, `auth-required`, `use-dpop-nonce`, `webid-mismatch`, `policy-denied`, `empty-intersection`, `epoch-revoked`, `unsupported-media-type`, `rate-limited`, `policy-unavailable`).
   - Unauthenticated / `Unknown` requests **MUST** be subject to strict per-origin/per-IP rate limiting (`429 Too Many Requests` with `Retry-After`).
3. **Bidirectional Agentic Prompt & Control-Character Isolation:**
   - Both `SCOPAccessRequest.intent` and `SCOPAccessResponse.endpoints[].constraints` **MUST** reject C0/C1 control characters (including `\r` and `\n`) and Unicode bidirectional formatting characters (`U+202A`..`U+202E`, `U+2066`..`U+2069`).
   - `device_context` and `endpoints[]` disallow `additionalProperties` (`additionalProperties: false`) so arbitrary unvalidated JSON payloads cannot smuggle instructions across trust boundaries.
   - Both Gatekeepers and Calling Entities **MUST** isolate peer-supplied display text inside structured untrusted-data delimiters and **MUST NOT** concatenate peer strings into privileged LLM system prompts or deterministic authorization checks.

## Consequences

- **Positive:** Closes physical-stalking telemetry leaks, establishes a deterministic error contract across every failure state, and hardens SCOP for native agent-to-agent deployments.
- **Negative / Trade-off:** `Unknown` callers receive an opaque `restricted_fallback` or `403` without learning *why* the Principal is currently unavailable (an intentional privacy-over-transparency trade-off).
