# ADR 0003: Deterministic Three-Way Capability Intersection, Runtime Safety Interlocks & IANA Scheduling

- **Status:** Accepted (SCOP v1.0)
- **Date:** 2026-12-14
- **Deciders:** SCOP Specification Editors

## Context

SCOP's core authorization invariant computes effective capabilities as the intersection of **Pod Policy (`Who/When`)**, **Device Hardware & Sensors (`Where/Safety`)**, and **Caller Capabilities (`How`)**. For independent Gatekeeper implementations to make identical authorization and physical-safety decisions, four ambiguities must be eliminated:

1. **Mode Transfer Function:** Declaring `currentMode` (`Available`, `FocusWork`, `Traveling`, `EmergencyOnly`) without a deterministic channel/tool filtering function causes divergent behavior during high-stakes modes such as `EmergencyOnly`.
2. **Mid-Session State Transitions & Sensor Ambiguity:** A caller who negotiates `webrtc-video` while a vehicle is `parked` must not retain an active 300-second video stream if the vehicle begins `driving` 10 seconds later, nor may stale or conflicting CAN-bus/GNSS telemetry fail open.
3. **Wall-Clock Timezone & DST Drift:** Free-text schedule strings using legacy 3-letter abbreviations (such as `"Tue-Thu 14:00-17:00 WET"`) break across Daylight Saving Time transitions (e.g., Portugal switching between `WET` UTC+0 and `WEST` UTC+1), collide globally (`CST`, `IST`), and conflate handshake-time access gating with calendar-slot booking constraints.
4. **Offline Solid Pod Staleness:** Vehicle and home-hub Gatekeepers operating during WAN outages face a trade-off between honoring indefinitely stale policies (keeping revoked members active) and failing hard on local networks.

## Decision

1. **Five-Stage Deterministic Evaluation Pipeline:** Gatekeepers **MUST** evaluate every `POST <gatekeeper_uri>` (or `POST <renegotiate_uri>`) request in strict order:
   1. **Tier Resolution:** Match authenticated `webid` with strict first-match precedence `InnerCircle > Business > Unknown`. If operating under `device_trust == "ephemeral_guest"` and the matched tier is listed in `guestDevicePolicy.suppressedTiers`, downgrade the effective tier to `Unknown`.
   2. **Mode Filtering (`currentMode` + optional `modeOverrides`):** Apply normative mode restrictions (`FocusWork` and `Traveling` suppress `webrtc-*` for `Business`/`Unknown`; `EmergencyOnly` denies all channels/tools for `Business`/`Unknown` and suppresses `webrtc-video` for `InnerCircle`), intersected with any explicit `modeOverrides[currentMode]` in `/profile/gatekeeper.json`.
   3. **Guest Overlay (`ephemeral_guest`):** Intersect channels against the normative protocol-category map (`mcp_tools`, `transport`, `messaging`, `social_bridge`, `intake`) permitted by `guestDevicePolicy.permittedCategories` and `allowedSocialProjections`.
   4. **Hardware & Fail-Closed Physical Safety Guard:** Intersect with active local plugins and apply non-bypassable safety interlocks. Any automotive or high-velocity driving context where `motion_state` is `"driving"`, `"moving"`, or `"unknown"` (conflicting or stale `> 5s` sensor telemetry) **MUST** suppress `webrtc-video` regardless of tier.
   5. **Caller Protocol Intersection:** Intersect remaining channels with `request.supported_protocols`. If empty (`∅`), check whether `Unknown` fallback (`sandboxed-intake-form`) is permitted and supported; otherwise reject with `403 Forbidden` (`application/problem+json`).
2. **Continuous Runtime Safety Enforcement (`policy_epoch`):** Physical safety guards and `EmergencyOnly` transitions apply continuously—not only at handshake time. On a `parked -> driving` transition, the Gatekeeper **MUST** immediately terminate or mute active `webrtc-video` RTP tracks (or renegotiate SDP to audio-only) and increment `policy_epoch` to invalidate affected `session_token` grants.
3. **Structured IANA Time Zone `schedulingWindow`:** Schedule constraints in `/profile/gatekeeper.json` **MUST** use structured objects specifying an IANA Time Zone Database ID (`timezone`, e.g., `"Europe/Lisbon"`), `days` (`MON`..`SUN`), `startLocalTime`, `endLocalTime` (`HH:MM`), and explicit `enforcementScope` (`"handshake"`, `"calendar_slots"`, or `"both"`).
4. **Bounded Offline Pod Caching:** Gatekeepers **MUST** revalidate `/profile/gatekeeper.json` via `ETag`/`If-None-Match` and enforce `maxOfflinePolicyStalenessSeconds` (default `300s`, max `3600s`). Beyond this window, `Business` and `Unknown` requests fail closed (`503 Service Unavailable`), while `InnerCircle` degrades strictly to safety-filtered voice/emergency channels.

## Consequences

- **Positive:** Guarantees bit-exact policy decisions across clean-room implementations and eliminates DST bugs, stale-revocation windows, and mid-session driving distractions.
- **Negative / Trade-off:** Gatekeeper media and MCP subsystems must track an atomic in-memory `policy_epoch` counter (and active WebRTC peer handles) rather than relying solely on unrevocable wall-clock JWT `exp` claims.
