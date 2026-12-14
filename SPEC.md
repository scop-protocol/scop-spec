# SCOP v0.1 — Sovereign Capability & Session Handshake Protocol Specification

**Status:** Draft Standard (`v0.1`)  
**Repository:** `https://github.com/sblabreu/scop-spec`

---

## 1. Terminology & System Actors

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, and **MAY** in this document are to be interpreted as described in RFC 2119.

- **Principal:** The person, vehicle, home hub, or M2M node being contacted. A Principal owns a persistent **WebID** (e.g., `https://sergio.example/profile/card#me`) and a **Solid Pod** storing policy and projection documents.
- **Gatekeeper Node:** A self-hosted or device-resident runtime that fetches the Principal's Pod policy, discovers local hardware/social plugins, evaluates live device telemetry, authenticates callers, and issues scoped session tokens.
- **Calling Entity:** Any AI agent, client application, or federated bridge initiating contact or requesting tool execution.

---

## 2. Wire Endpoints & Handshake

### 2.1 Step 1: Direct Self-Sovereign Discovery (`GET /.well-known/scop` or WebID RDF)
A Calling Entity **MUST** discover the Principal's Gatekeeper endpoint directly from the Principal's WebID document (via the `scop:gatekeeper` predicate in `text/turtle` or `application/ld+json`) or by querying `GET /.well-known/scop` on the Principal's host. Implementations **MUST NOT** depend on a centralized address registration server or third-party lookup token.

**Discovery Response (`200 OK`, `application/json`):**
```json
{
  "principal_webid": "[https://sergio.example/profile/card#me](https://sergio.example/profile/card#me)",
  "gatekeeper_uri": "[https://gk.sergio.example/scop/access](https://gk.sergio.example/scop/access)",
  "supported_auth": ["solid-oidc-dpop"]
}
```

### 2.2 Step 2: Three-Way Capability Handshake (`POST /scop/access`)
The Gatekeeper evaluates incoming requests by intersecting three constraints:
1. **Pod Policy (`Who` & `When`):** Caller trust tier (`InnerCircle`, `Business`, `Unknown`) and the Principal's active mode (`Available`, `FocusWork`, `Traveling`, `EmergencyOnly`).
2. **Device Context (`Where` & `Safety`):** Installed plugins and live host sensor states (e.g., vehicle gear state, work-hours schedule, guest device trust level).
3. **Caller Capabilities (`How`):** Protocols declared in `supported_protocols`.

**Request Headers:**
- `Content-Type: application/json`
- `Authorization: DPoP <solid_oidc_access_token>` *(REQUIRED in production)*
- `DPoP: <dpop_proof_jwt>` *(REQUIRED in production)*

**Request Body (`SCOPAccessRequest`):**
```json
{
  "caller_webid": "[https://alice.example/profile/card#me](https://alice.example/profile/card#me)",
  "intent": "family_check_in",
  "supported_protocols": ["mcp-2026-07-28", "webrtc-video", "webrtc-audio"]
}
```

**Response Body — Context-Adapted Grant (`200 OK`):**
```json
{
  "status": "granted_scoped",
  "matched_tier": "InnerCircle",
  "active_mode": "Available",
  "device_context": {
    "device_type": "vehicle",
    "motion_state": "driving"
  },
  "expires_in": 300,
  "endpoints": [
    {
      "protocol": "webrtc-audio",
      "uri": "[https://gk.sergio.example/rtc/audio](https://gk.sergio.example/rtc/audio)",
      "bearer_token": "<SCOPED_RTC_JWT>"
    }
  ]
}
```
*(In the example above, `webrtc-video` **MUST** be suppressed while `motion_state == "driving"` and **MAY** be included when `motion_state == "parked"`.)*

**Response Body — Restricted Fallback (`200 OK`):**
```json
{
  "status": "restricted_fallback",
  "matched_tier": "Unknown",
  "active_mode": "FocusWork",
  "endpoints": [
    {
      "protocol": "sandboxed-intake-form",
      "uri": "[https://gk.sergio.example/intake/public](https://gk.sergio.example/intake/public)"
    }
  ]
}
```

### 2.3 Step 3: Stateless Scoped MCP Execution (`POST /mcp`)
When `mcp-2026-07-28` is negotiated, tool calls **MUST** execute over stateless HTTP with sender-scoped bearer tokens:
- **Headers:** `Authorization: Bearer <SCOPED_MCP_JWT>` and `MCP-Protocol-Version: 2026-07-28`.
- **`tools/list`:** The server **MUST** filter returned tool definitions strictly to `claims["permitted_tools"]`.
- **`tools/call`:** If `params.name` is not present in `claims["permitted_tools"]`, the server **MUST** reject the request with JSON-RPC error `-32003` (HTTP `403 Forbidden`) prior to executing business logic.

---

## 3. Solid Pod Schemas

### 3.1 Core Gatekeeper Policy (`/profile/gatekeeper.json`)
Stored in the Principal's Solid Pod and protected by Solid Access Control Policies (ACP/WAC):
```json
{
  "principalWebId": "[https://sergio.example/profile/card#me](https://sergio.example/profile/card#me)",
  "currentMode": "FocusWork",
  "tiers": {
    "InnerCircle": {
      "members": ["[https://alice.example/profile/card#me](https://alice.example/profile/card#me)"],
      "allowedChannels": ["mcp-2026-07-28", "webrtc-video", "webrtc-audio", "coap-v1"],
      "allowedTools": ["read_free_busy", "propose_meeting", "book_slot"]
    },
    "Business": {
      "members": ["[https://recruiter.example/profile/card#me](https://recruiter.example/profile/card#me)"],
      "allowedChannels": ["mcp-2026-07-28", "matrix-messaging"],
      "allowedTools": ["read_free_busy", "propose_meeting"],
      "schedulingWindow": "Tue-Thu 14:00-17:00 WET"
    },
    "Unknown": {
      "members": [],
      "allowedChannels": ["sandboxed-intake-form"],
      "allowedTools": []
    }
  },
  "guestDevicePolicy": {
    "maxSessionTtlSeconds": 900,
    "allowPersistentStorage": false,
    "permittedCategories": ["social_bridge", "messaging"],
    "suppressedTiers": ["InnerCircle"],
    "allowedSocialProjections": ["activitypub-bridge", "matrix-messaging"]
  }
}
```

### 3.2 Social Persona Projection (`/profile/projections/<plugin>.json`)
Enables a Principal to participate in external social networks or login adapters from a single Solid Pod without duplicating accounts or exposing full Pod storage:
```json
{
  "plugin": "activitypub-bridge",
  "enabled": true,
  "projectedIdentity": {
    "displayName": "Sergio (Tech & Protocols)",
    "handle": "@sergio@pod.example.org",
    "avatarUrl": "[https://sergio.example/public/avatar-tech.png](https://sergio.example/public/avatar-tech.png)",
    "bio": "Building decentralized agentic protocols."
  },
  "outboundPermissions": ["publish_note", "reply"],
  "inboundRouting": {
    "defaultTier": "Unknown",
    "allowDirectMessagesFrom": ["InnerCircle", "Business"]
  }
}
```

---

## 4. Ephemeral Guest Device Roaming (Zero-Trace Borrowed Device Flow)

1. **WebID Entry & Volatile Key Generation:** On an untrusted or borrowed host, the Principal supplies only their WebID. The host generates an in-memory EC P-256 keypair (`ephemeral_dpop_jwk`) held strictly in volatile RAM and **MUST NOT** persist keys, passwords, or cookies to disk.
2. **Cross-Device Passwordless Authorization:** The host initiates an OAuth 2.0 Device Authorization Grant (RFC 8628) / Solid-OIDC DPoP flow approved via Passkey or QR challenge on the Principal's primary authenticator, binding the session token to `ephemeral_dpop_jwk` with `device_trust: "ephemeral_guest"`.
3. **Policy Overlay & Zero-Trace Teardown:** The host enforces `guestDevicePolicy` (disabling persistent storage, suppressing `InnerCircle` vaults, and restricting active plugins to `allowedSocialProjections`). Upon TTL expiry (`maxSessionTtlSeconds`), screen lock, or `DELETE /scop/guest-session`, the volatile keypair and hydrated projections **MUST** be purged from memory.

---

## 5. Security & Privacy Requirements

1. **Cryptographic Caller Binding:** Production Gatekeepers **MUST** verify both the Solid-OIDC access token and the `DPoP` proof (`htm`, `htu`, `ath`, and single-use `jti` replay cache) and **MUST NOT** trust an unauthenticated `caller_webid` field in the request body.
2. **Physical Safety Precedence:** Device safety guards (such as suppressing video while a vehicle is in motion) **MUST** override trust-tier permissions.
3. **Prompt-Injection Isolation:** Free-text fields such as `intent` **MUST** be treated as untrusted input and **MUST NOT** influence tier resolution, ACP evaluation, or tool authorization.