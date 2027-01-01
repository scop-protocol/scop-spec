# SCOP v1.1 — Sovereign Capability & Session Handshake Protocol Specification

**Status:** Standard (`v1.1.0`)  
**Namespace IRI:** `https://w3id.org/scop/ns#` (`scop:`)  
**Link Relation Base IRI:** `https://w3id.org/scop/rel/`  
**Schema Base URI:** `https://w3id.org/scop/v1/schemas/`  
**Repository:** `https://github.com/scop-protocol/scop-spec`

---

## 1. Terminology, Namespaces & System Actors

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **NOT RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in BCP 14 (RFC 2119 and RFC 8174) when, and only when, they appear in all capitals.

### 1.1 Canonical Namespaces

| Prefix | Namespace IRI | Purpose |
| :--- | :--- | :--- |
| `scop:` | `https://w3id.org/scop/ns#` | SCOP RDF predicates, classes, and JSON-LD `@id` properties (`scop:gatekeeper`, `scop:linkedSocialActor`) |
| `scop-rel:` | `https://w3id.org/scop/rel/` | RFC 8288 extension link relation URIs (`gatekeeper`, `renegotiate`, `guest-session`, `guest-device-auth`, `jwks`) |
| `solid:` | `http://www.w3.org/ns/solid/terms#` | W3C Solid terms (`solid:oidcIssuer`) |
| `as:` | `https://www.w3.org/ns/activitystreams#` | W3C ActivityStreams terms (`as:alsoKnownAs`) |

**Identifier resolution (informative).** The `https://w3id.org/scop/` identifiers are permanent redirects maintained via the w3id.org service. `https://w3id.org/scop/ns` returns `303` to the JSON-LD context for `Accept: application/ld+json` or `application/json`, and to this section otherwise; `https://w3id.org/scop/v1/schemas/<file>` and `https://w3id.org/scop/v1.x.y/schemas/<file>` redirect to the published JSON Schemas (`application/json`); `https://w3id.org/scop/rel/*` and `https://w3id.org/scop/problems/*` redirect to the relevant sections of this specification. These IRIs are identifiers; the wire protocol does not require dereferencing them at runtime.

### 1.2 System Actors

- **Principal:** The person, vehicle, home hub, or M2M node being contacted. A Principal owns a persistent HTTPS **WebID** (e.g., `https://sergio.example/profile/card#me`) and a **W3C Solid Pod** storing policy and persona projection documents under user-controlled Access Control Policies (ACP/WAC).
- **Trusted Gatekeeper Node:** A Principal-controlled device-resident or self-hosted runtime that fetches the Principal's Pod policy, discovers active hardware, IoT, and social plugins, evaluates live device telemetry, authenticates callers via W3C Solid-OIDC + RFC 9449 DPoP, enforces physical safety interlocks, and issues sender-constrained, per-endpoint scoped session tokens (`SCOPSessionJWT`) and capability-bound lifecycle URIs.
- **Plugins & Hardware Telemetry Adapters:** Modular execution and sensor runtimes co-located with or delegated by the Trusted Gatekeeper—such as stateless MCP tool servers, WebRTC WHIP/WHEP media engines, MQTT v5 brokers, Matter 1.4 CASE Controllers, CoAP ACE bridges, isolated social-persona containers, and automotive CAN-bus/VHAL/`CarHardwareManager` motion sensors.
- **Calling Entity:** Any AI agent, client application, IoT/M2M peer, or federated bridge initiating contact or requesting scoped tool, actuation, or media execution.
- **Peripheral / Borrowed Guest Surface:** Either (a) a trusted local display/audio projection peripheral tethered to an owner runtime (such as a vehicle's **Android Auto** head-unit tethered to the Principal's smartphone, holding zero Pod or DPoP keys) or (b) an untrusted borrowed host (kiosk, hotel workstation, friend's tablet, or unpaired rental-car infotainment screen) running an ephemeral zero-trace client session authenticated via cross-device approval against the Principal's Trusted Gatekeeper (`device_trust: "ephemeral_guest"`).

### 1.3 Component Residency, Multi-Device WebID Coordination & Reference Topologies

Because SCOP decouples **identity and policy storage** (Solid Pod) from **runtime capability evaluation** (Trusted Gatekeeper) and **protocol/sensor execution** (Plugins), deployments adapt cleanly to mobile CGNAT, local Thread/Wi-Fi smart-home fabrics, cloud agents, and untrusted borrowed hardware ([ADR 0008](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)):

1. **Passive Solid Pod vs. Active Gatekeeper:** A Principal's **W3C Solid Pod** is passive policy and persona storage (`/profile/gatekeeper.json`, `/profile/projections/*.json`) governed by Solid ACP/WAC. It **NEVER** needs to run inside a vehicle dashboard or constrained IoT sensor, and Gatekeepers survive temporary WAN/cellular dead-zones by caching `/profile/gatekeeper.json` via `ETag` / `If-None-Match` within `maxOfflinePolicyStalenessSeconds` (Section 3.3).
2. **Coordinating Multiple Devices Under One WebID vs. Per-Entity WebIDs:**
   - **Single Human WebID with Delegated Edge Workers (Multi-Device Front-Door):** A human Principal with one WebID (`https://sergio.example/profile/card#me`) typically points `scop:gatekeeper` to an **Always-On Front-Door Trusted Gatekeeper** (on a personal cloud container or home server, e.g., `https://gk.sergio.example/scop/access`). Paired edge workers—such as the Principal's smartphone plugged into **Android Auto** or a LAN **Smart Home Hub**—maintain authenticated outbound connections pushing signed live telemetry (`motion_state`, `policy_epoch`) and plugin availability, allowing the Front-Door Gatekeeper to issue **delegated `aud`-pinned `endpoints[].uri` targets** (`https://car.sergio.example/rtc/audio`, `mqtts://home.sergio.example:8883/home/telemetry`, `https://gk.sergio.example/mcp`) per Section 2.0.4.
   - **Dedicated Per-Device / Entity WebIDs:** Autonomous vehicles, smart-home hubs, or industrial M2M nodes acting as independent Principals **MAY** publish dedicated entity WebIDs (e.g., `https://home.sergio.example/profile/card#hub`) whose `scop:gatekeeper` points directly to the edge node's HTTPS Gatekeeper endpoint (exposed directly or via a personal outbound tunnel).

```mermaid
flowchart LR
    subgraph PodZone["1. Remote Solid Pod (Cloud or Home NAS)"]
        Pod["WebID RDF (scop:gatekeeper)<br/>/profile/gatekeeper.json (ETag Cached)<br/>/profile/projections/*.json"]
    end

    subgraph GKZone["2. Trusted Gatekeeper Boundary (Phone Tunnel OR Always-On Front-Door)"]
        GK["Trusted Gatekeeper Node<br/>5-Stage Intersection · DPoP Verifier · SCOPSessionJWT Signer"]
    end

    subgraph PluginZone["3. Paired Edge Plugins & Sensors"]
        AutoP["Paired Android Auto Phone<br/>CarHardwareManager Speed/Gear + WebRTC Audio/Video"]
        HomeP["Smart Home Hub<br/>Matter 1.4 CASE Controller + MQTT v5 Broker"]
        CloudP["Cloud Workers<br/>Stateless MCP + Isolated Social Bridges"]
    end

    subgraph SurfaceZone["4. Local Peripheral or Borrowed Surface"]
        AAHU["Android Auto Car Head-Unit<br/>(USB/Wi-Fi Display & Mic · Zero Keys)"]
        Guest["Borrowed Kiosk / Rental Car Screen<br/>(RAM-Only ephemeral_dpop_jwk · Zero Vaults)"]
    end

    Pod <-->|"HTTPS ETag Sync"| GK
    GK <--> AutoP
    GK <--> HomeP
    GK <--> CloudP
    AutoP <-->|"Audio + Speed/Gear"| AAHU
    Guest <-->|"ephemeral_guest DPoP"| GK
```

#### Reference Deployment Topologies & Three-Way Automotive Matrix

| Topology & Use Case | W3C Solid Pod Residency | Trusted Gatekeeper Residency | Plugins & Hardware Sensors Residency | Local Display / Host Surface Role |
| :--- | :--- | :--- | :--- | :--- |
| **A1. Android Auto — Paired Owner Phone (Outbound Tunnel)** | Remote Solid Pod provider or Home NAS (`ETag`-cached on phone for highway tunnels) | **Principal's Paired Smartphone** (`device_trust: "owner"`, reachable via personal outbound QUIC/WireGuard HTTPS ingress relay) | **On the Smartphone:** Android `CarHardwareManager` (`CarInfo` gear/speed -> `motion_state`), `webrtc-audio`/`video` engine, voice-safe `mcp-*` | **Car Head-Unit** is strictly a USB/Wi-Fi projection screen, mic, and speaker peripheral—holds **zero** Solid Pod tokens, policy files, or DPoP keys. |
| **A2. Android Auto — Split Front-Door + Paired Phone Worker** | Remote Solid Pod provider or Home NAS | **Always-On Cloud or Home Gatekeeper** (`gk.sergio.example`) aggregating signed live telemetry from the paired phone | **Paired Smartphone** runs the `CarHardwareManager` telemetry agent (`<= 5s` signed heartbeats) and delegated `aud`-pinned WebRTC audio worker | **Fail-Closed CGNAT/Tunnel Rule:** If the phone's signed telemetry heartbeat age exceeds `5` seconds (e.g., cellular drop), the Gatekeeper **MUST** evaluate `motion_state: "unknown"` (suppressing `webrtc-video`). |
| **A3. Owned Native Android Automotive OS (AAOS Vehicle)** | Remote Solid Pod provider or Home NAS (`ETag`-cached on vehicle compute module) | **Enrolled Vehicle Compute Node** (`device_type: "vehicle", device_trust: "owner"`) or paired Front-Door Gatekeeper | **In-Vehicle OS:** Direct AAOS VHAL (`PERF_VEHICLE_SPEED`, `GEAR_SELECTION`) safety plugin + hardware-keystore WebRTC/MCP adapters | Native dashboard renders vehicle-resident audio/MCP sessions; hardware interlock cuts `webrtc-video` `< 1s` on `parked -> driving`. |
| **B. Smart Home Edge Hub (Matter & MQTT)** | Self-hosted on Home NAS / Edge Server or remote Pod | **LAN Home Hub / Thread Border Router** (e.g., Raspberry Pi / Home Server) | **On Home Hub:** `matter-1.4` CASE Controller plugin, `mqtt-v5` (`SCOP-DPOP-1`, `mqtts://`) broker, `coap-v1` ACE bridge | Matter fabric Node Operational Certificate (NOC) private keys never leave the Home Hub; callers receive per-plugin `permitted_tools` tokens. |
| **C. Always-On Cloud Agent & Unlinkable Socials** | Dedicated Solid Pod origin (`sergio.example`) | **24/7 Self-Hosted VPS / Cloud Container** (`gk.sergio.example`) | **Isolated Containers on VPS:** `mcp-2026-07-28` IANA scheduler, `activitypub-bridge` & `matrix-messaging` (single projection JSON only), `sandboxed-intake-form` | External AI bots and federated servers interact strictly with `aud`-pinned endpoints without discovering private devices or raw Pod storage. |
| **D. Borrowed Kiosk, Tablet, or Unpaired Rental Car (`ephemeral_guest`)** | Remote Solid Pod (zero Pod read/write tokens issued to guest host) | **Remains Remote** on Principal's Personal Cloud or Home Gatekeeper (enforcing `guestDevicePolicy` **server-side**) | **Remains Remote** on Gatekeeper host (`InnerCircle` vaults, `mcp-*`, `mqtt-*`, `matter-*`, and `"unclassified"` custom protocols stripped server-side) | **Borrowed Screen / Rental Infotainment** runs zero Gatekeeper/plugins; holds only a volatile RAM `ephemeral_dpop_jwk` (Passkey BLE/6-digit SAS approved) wiped on `DELETE <guest_session_uri>`. |

---

## 2. Wire Endpoints, Capability-Bound Hypermedia & Cryptographic Handshake

All SCOP HTTP/WebSocket discovery, handshake, MCP, guest-teardown, Matter HTTP/WS controller, and WebRTC signaling endpoints **MUST** be served over `https://` or `wss://` using TLS 1.3 or later (TLS `< 1.3` **MUST NOT** be used), and deployments **SHOULD** enable hybrid post-quantum key exchange (e.g., ML-KEM–based groups) when available (Section 6.2). MQTT endpoints **MUST** use `mqtts://` or `wss://` over TLS 1.3+, CoAP endpoints **MUST** use `coaps://` over DTLS 1.3+ or OSCORE (RFC 8613), and custom extension protocols **MUST** use encrypted, authenticated transport schemes—cleartext schemes (`http://`, `ws://`, `coap://`, `mqtt://`, `ftp://`, `telnet://`) **MUST NOT** be used.

### 2.0 Capability-Bound Hypermedia & Transport Rules

Rather than generic REST hypermedia wrappers (`_links`, `_embedded`, HAL, Siren, or Hydra), SCOP enforces **Capability-Bound Hypermedia** ([ADR 0007](./docs/adr/0007-capability-bound-hypermedia-and-epoch-recovery.md), [ADR 0008](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)):

1. **Zero Client Path Concatenation:** Clients and plugins **MUST** navigate exclusively using explicit, flat, schema-validated `*_uri` / `uri` fields and RFC 8288 `Link` headers returned by the protocol. Clients **MUST NOT** construct endpoint paths (such as `/scop/access`, `/scop/guest-session`, `/.well-known/jwks.json`, or `/authz-info`) or append session query parameters by string concatenation.
2. **Queryless Opaque Path Binding (DPoP `htu` Integrity):** Because RFC 9449 §4.2.2 strips query and fragment components when computing `dpop.payload.htu`, all control-plane and authorization capability URIs (`gatekeeper_uri`, `jwks_uri`, `guest_device_auth_uri`, `renegotiate_uri`, `guest_session_uri`, and `authz_info_uri`) **MUST** be queryless and fragmentless opaque URIs. Encoding resource identifiers in the URI path ensures every proof-of-possession signature cryptographically commits to the exact target resource.
3. **Normative RFC 8288 `Link` Relation Registry & Header/Body Parity:**
   Gatekeepers **SHOULD** emit matching RFC 8288 `Link` headers on HTTP responses (and **MUST** emit `https://w3id.org/scop/rel/renegotiate` on `granted_scoped` and `409 epoch_revoked` responses, and `https://w3id.org/scop/rel/guest-session` on `ephemeral_guest` responses):

   | RFC 8288 `rel` Value | Corresponding JSON Field | Target Semantics |
   | :--- | :--- | :--- |
   | `https://w3id.org/scop/rel/gatekeeper` | `gatekeeper_uri` | Capability handshake endpoint (`POST`) |
   | `https://w3id.org/scop/rel/renegotiate` | `renegotiate_uri` | Same-origin re-handshake endpoint on TTL renewal or `409` / MQTT `0x87` `epoch_revoked` (`POST`) |
   | `https://w3id.org/scop/rel/guest-session` | `guest_session_uri` | Opaque path-bound guest session teardown resource (`DELETE`) |
   | `https://w3id.org/scop/rel/guest-device-auth` | `guest_device_auth_uri` | RFC 8628 + `dpop_jkt` guest device authorization bootstrap (`POST`) |
   | `https://w3id.org/scop/rel/jwks` | `jwks_uri` | Gatekeeper `SCOPSessionJWT` public verification keyset (`GET`) |
   | `http://www.w3.org/ns/json-ld#context` | *(header-only)* | Links `https://w3id.org/scop/v1/schemas/scop-context.json` (`type="application/ld+json"`) so wire JSON payloads remain flat without inline `@context` properties |
   | `ice-server` | *(header-only, RFC 9725)* | Scoped STUN/TURN server credentials on WHIP/WHEP responses |

   **Header-to-Body Integrity Invariant:** Whenever an HTTP response contains **both** a JSON body `*_uri` property and an RFC 8288 `Link` header for the same relation, their URI strings **MUST** be byte-identical. Any discrepancy **MUST** cause the client to abort immediately as a proxy/header-tampering security error.
4. **HTTP `3xx` Redirect Prohibition & Origin Pinning:**
   - **Step 1 Discovery:** Calling Entities **MAY** follow at most `3` `https://` redirects while dereferencing a Principal's WebID RDF document.
   - **Step 2 & Step 3 Authenticated Requests:** Gatekeepers and execution endpoints **MUST NOT** emit HTTP `3xx` redirects on handshake, MCP, WHIP/WHEP, Matter HTTP controller, or guest-teardown requests, and clients **MUST NOT** follow `3xx` redirects on any DPoP-authenticated call (preventing credential leakage and DPoP signing-oracle abuse).
   - **Control-Plane Same-Origin Pinning:** `renegotiate_uri` and `guest_session_uri` **MUST** share the exact HTTPS origin (`scheme + host + port`) of the verified Step 1 `gatekeeper_uri`. Clients **MUST** reject cross-origin control-plane URIs and perform fresh Step 1 WebID RDF re-discovery if a roaming Principal migrates Gatekeeper origins.
   - **Data-Plane `aud`-Bound Delegation:** `endpoints[].uri` and `endpoints[].authz_info_uri` **MAY** target delegated media, MCP, Matter, MQTT, or custom encrypted edge workers (`https://`, `wss://`, `coaps://`, `mqtts://`, or encrypted custom schemes) because those hosts receive only Gatekeeper-signed `SCOPSessionJWT` tokens pinned to `aud === endpoints[i].uri` with per-plugin partitioned `permitted_tools`—never the caller's Solid-OIDC identity token.

---

### 2.1 Step 1: Direct Self-Sovereign Discovery (WebID RDF or `GET /.well-known/scop`)

Implementations **MUST NOT** depend on any centralized directory server, broker, or third-party lookup token ([ADR 0001](./docs/adr/0001-self-sovereign-webid-discovery.md)). A Calling Entity **MUST** resolve the Principal's Gatekeeper endpoint using the following deterministic precedence order:

1. **Primary — WebID RDF Profile (`scop:gatekeeper`):**
   The Calling Entity **MUST** first dereference the Principal's HTTPS WebID URI with content negotiation (`Accept: application/ld+json, text/turtle;q=0.9`) and evaluate `<principal_webid> <https://w3id.org/scop/ns#gatekeeper> ?target`.
   - If `?target` dereferences with `Content-Type: application/json` to a `SCOPDiscoveryDocument`, the Calling Entity extracts `gatekeeper_uri` (and optional `jwks_uri` / `guest_device_auth_uri`) after verifying `principal_webid`.
   - Alternatively, `?target` **MAY** directly reference the queryless HTTPS handshake URI (with `supported_auth` defaulting to `["solid-oidc-dpop"]`).
   - When a `scop:gatekeeper` triple is present in the WebID RDF document, the Calling Entity **MUST** ignore host-wide `/.well-known/scop` documents. This prevents shared-origin privilege escalation on multi-tenant Solid Pod servers.

   **Normative WebID Turtle Representation (`text/turtle`):**
   ```turtle
   @prefix scop:  <https://w3id.org/scop/ns#> .
   @prefix solid: <http://www.w3.org/ns/solid/terms#> .

   <https://sergio.example/profile/card#me>
       solid:oidcIssuer <https://oidc.sergio.example> ;
       scop:gatekeeper  <https://gk.sergio.example/scop/access> .
   ```

2. **Fallback — Single-Tenant Origin Well-Known (`GET /.well-known/scop`):**
   Only if the WebID RDF profile omits `scop:gatekeeper` **MAY** the Calling Entity issue `GET /.well-known/scop` (optionally passing `?webid=<percent_encoded_principal_webid>`) against the HTTPS origin of the Principal's WebID.

3. **Mandatory Discovery Verification:**
   When parsing a `SCOPDiscoveryDocument` (`schemas/discovery.schema.json`), the Calling Entity **MUST** verify that:
   - `principal_webid` is byte-identical (after RFC 3986 URI normalization) to the target Principal WebID;
   - `gatekeeper_uri` (and, if present, `jwks_uri` and `guest_device_auth_uri`) is a queryless, fragmentless `https://` URI;
   - `supported_auth` includes `"solid-oidc-dpop"`; and
   - if `supported_algs` is present, the Calling Entity selects a mutually supported IANA JOSE/COSE registered asymmetric signature algorithm from `supported_algs` (Section 6.2).
   Any mismatch **MUST** immediately abort the handshake with a client security error. Gatekeepers **SHOULD** emit `ETag`, `Cache-Control: public, max-age=300`, and RFC 8288 `Link` headers on discovery responses.

**Discovery Response (`200 OK`, `application/json`, `SCOPDiscoveryDocument`):**
```json
{
  "protocol_version": "1.1",
  "principal_webid": "https://sergio.example/profile/card#me",
  "gatekeeper_uri": "https://gk.sergio.example/scop/access",
  "jwks_uri": "https://gk.sergio.example/scop/keys",
  "guest_device_auth_uri": "https://gk.sergio.example/scop/guest-device-auth",
  "supported_auth": ["solid-oidc-dpop"],
  "supported_algs": ["ML-DSA-65", "ML-DSA-87"]
}
```
*(The `supported_algs` entries shown above are illustrative IANA JOSE/COSE algorithm identifiers; SCOP does not mandate a fixed curve or signature scheme—see Section 6.2.)*

---

### 2.2 Step 2: Three-Way Capability Handshake (`POST <gatekeeper_uri>`)

The Calling Entity sends a `POST` request to the discovered `gatekeeper_uri` (or, on session renewal / `409 epoch_revoked` recovery, to `renegotiate_uri`). The Gatekeeper evaluates incoming requests across five deterministic stages (Section 3), intersecting **Pod Policy (`Who` & `When`)**, **Device Context & Safety Interlocks (`Where` & `Safety`)**, and **Caller Capabilities (`How`)**.

#### Request Headers & Authentication State Machine

- `Content-Type: application/json` (**REQUIRED**)
- `Accept: application/json, application/problem+json` (**RECOMMENDED**)
- `Authorization: DPoP <solid_oidc_token>` (**REQUIRED** whenever `caller_webid` is present or any tier above `Unknown` is sought)
- `DPoP: <dpop_proof_jwt>` (**REQUIRED** whenever `Authorization` is present)

Gatekeepers in **all** deployment environments (production, staging, and local development—using local test IdPs rather than bypass flags; see [ADR 0002](./docs/adr/0002-end-to-end-dpop-sender-constrained-sessions.md)) **MUST** enforce:

1. **Authenticated Flow (`Authorization` or `DPoP` present):** Execute full Solid-OIDC + RFC 9449 DPoP verification (Section 6.1). If verification fails, return `401 Unauthorized` with `WWW-Authenticate: DPoP algs="<space-delimited IANA JOSE alg identifiers>"` reflecting the Gatekeeper's `supported_algs` policy (and `DPoP-Nonce` if required). If `request.caller_webid` is present and differs from the verified `webid` claim, return `403 Forbidden` (`webid_mismatch`).
2. **Spoofed Identity Rejection (`Authorization` omitted and `caller_webid` present):** Return `401 Unauthorized` (`auth_required`). Gatekeepers **MUST NEVER** trust an unauthenticated `caller_webid` string.
3. **Anonymous Public Flow (`Authorization`, `DPoP`, and `caller_webid` all omitted):** Classify the caller under `matched_tier = "Unknown"` without cryptographic sender binding, subject to per-IP rate limiting.

**Request Body (`SCOPAccessRequest`, `schemas/access-request.schema.json`):**
```json
{
  "caller_webid": "https://alice.example/profile/card#me",
  "intent": "family_check_in",
  "supported_protocols": ["mcp-2026-07-28", "webrtc-video", "webrtc-audio"]
}
```

**Response Headers — Context-Adapted Grant (`200 OK`):**
- `Content-Type: application/json`
- `Link: <https://w3id.org/scop/v1/schemas/scop-context.json>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"`
- `Link: <https://gk.sergio.example/scop/access>; rel="https://w3id.org/scop/rel/renegotiate"`

**Response Body — Context-Adapted Grant (`200 OK`, `SCOPAccessResponse`):**
```json
{
  "status": "granted_scoped",
  "matched_tier": "InnerCircle",
  "active_mode": "Available",
  "device_context": {
    "device_type": "vehicle",
    "motion_state": "driving",
    "device_trust": "owner"
  },
  "policy_epoch": 42,
  "expires_in": 300,
  "renegotiate_uri": "https://gk.sergio.example/scop/access",
  "endpoints": [
    {
      "protocol": "webrtc-audio",
      "uri": "https://gk.sergio.example/rtc/audio",
      "session_token": "<DPOP_BOUND_SCOP_SESSION_JWT>",
      "constraints": "Video suppressed by automotive motion safety interlock."
    }
  ]
}
```
*(In the grant above, `webrtc-video` **MUST** be suppressed while `motion_state` is `"driving"`, `"moving"`, or `"unknown"` in an automotive context, and `renegotiate_uri` **MUST** share the exact HTTPS origin of `gatekeeper_uri`. When `device_context.device_trust == "ephemeral_guest"`, the response **MUST** also include `guest_session_uri` and `Link: <...>; rel="https://w3id.org/scop/rel/guest-session"`; whenever any `endpoints[i].uri` uses the `coaps://` scheme—regardless of whether `protocol` is `"coap-v1"`, `"matter-1.4"`, or a custom CoAP profile—that endpoint entry **MUST** include `authz_info_uri`.)*

**Response Body — Privacy-Minimized Restricted Fallback (`200 OK`, `SCOPAccessResponse`):**
```json
{
  "status": "restricted_fallback",
  "matched_tier": "Unknown",
  "endpoints": [
    {
      "protocol": "sandboxed-intake-form",
      "uri": "https://gk.sergio.example/intake/public"
    }
  ]
}
```
*(Anti-stalking & hypermedia minimization requirement ([ADR 0004](./docs/adr/0004-privacy-minimized-responses-and-bidirectional-prompt-isolation.md), [ADR 0007](./docs/adr/0007-capability-bound-hypermedia-and-epoch-recovery.md)): When `matched_tier == "Unknown"`, Gatekeepers **MUST** omit `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri`—and **MUST NOT** emit `renegotiate` or `guest-session` `Link` headers—so unauthenticated probes learn zero presence telemetry or session-lifecycle URLs. When `matched_tier == "Business"`, Gatekeepers **SHOULD** omit `device_context` unless explicitly enabled in Pod policy.)*

#### Normative HTTP Error Taxonomy (`application/problem+json`, RFC 9457)

All non-`2xx` responses from SCOP HTTP endpoints **MUST** use `Content-Type: application/problem+json` conforming to `schemas/problem-details.schema.json`:

| HTTP Status | `error_code` | Problem `type` URI | Trigger Condition & Hypermedia Recovery |
| :---: | :--- | :--- | :--- |
| `400` | `invalid_request` | `https://w3id.org/scop/problems/invalid-request` | Malformed JSON, schema violation, or forbidden control/Bidi characters in `intent`. |
| `401` | `auth_required` | `https://w3id.org/scop/problems/auth-required` | Missing/expired/invalid OIDC or `SCOPSessionJWT` token, invalid `DPoP` proof, missing `solid:oidcIssuer` back-link, or `caller_webid` sent without `Authorization`. **MUST** include `WWW-Authenticate: DPoP` advertising accepted IANA JOSE asymmetric `algs`. Step 3 token expiry responses **MAY** include same-origin `renegotiate_uri` + `Link`. |
| `401` | `use_dpop_nonce` | `https://w3id.org/scop/problems/use-dpop-nonce` | Gatekeeper requires a fresh server-issued nonce; response **MUST** include `DPoP-Nonce: <nonce>` and `WWW-Authenticate: DPoP error="use_dpop_nonce"`. |
| `403` | `webid_mismatch` | `https://w3id.org/scop/problems/webid-mismatch` | `request.caller_webid` does not match the authenticated Solid-OIDC `webid` claim (terminal; do not retry). |
| `403` | `policy_denied` | `https://w3id.org/scop/problems/policy-denied` | Policy terminally denies access (e.g., `EmergencyOnly` mode for `Business`/`Unknown`). Clients **MUST NOT** automatically retry. |
| `403` | `empty_intersection` | `https://w3id.org/scop/problems/empty-intersection` | Three-way capability intersection yielded zero compatible endpoints (`∅`) and no fallback channel applies. |
| `409` | `epoch_revoked` | `https://w3id.org/scop/problems/epoch-revoked` | Step 3 `session_token` `policy_epoch` was superseded by a live safety or mode transition. **MUST** include `renegotiate_uri` in body and `Link: <renegotiate_uri>; rel="https://w3id.org/scop/rel/renegotiate"` header. Calling Entities **MUST** perform at most `1` automatic re-handshake per epoch change after verifying `renegotiate_uri` matches the Step 1 `gatekeeper_uri` origin. |
| `415` | `unsupported_media_type` | `https://w3id.org/scop/problems/unsupported-media-type` | Request `Content-Type` is not `application/json` (or `application/sdp` on WHIP/WHEP). |
| `429` | `rate_limited` | `https://w3id.org/scop/problems/rate-limited` | Caller exceeded handshake or guest-auth rate limit; **MUST** include `Retry-After` header. |
| `503` | `policy_unavailable` | `https://w3id.org/scop/problems/policy-unavailable` | Principal's Solid Pod is unreachable beyond `maxOfflinePolicyStalenessSeconds` (fail-closed). |

**Recoverable Mid-Session Epoch Transition Example (`409 Conflict`, `SCOPProblemDetails`):**
```json
{
  "type": "https://w3id.org/scop/problems/epoch-revoked",
  "title": "Session Policy Epoch Superseded by Context Transition",
  "status": 409,
  "error_code": "epoch_revoked",
  "detail": "Active policy_epoch advanced due to a device safety or mode change; renegotiate capabilities.",
  "renegotiate_uri": "https://gk.sergio.example/scop/access"
}
```

---

### 2.3 Scoped Session Token Profile (`SCOPSessionJWT`)

Every `session_token` issued in `SCOPAccessResponse.endpoints[]` **MUST** be a sender-constrained JSON Web Token ([ADR 0002](./docs/adr/0002-end-to-end-dpop-sender-constrained-sessions.md), [ADR 0008](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)) adhering to `schemas/session-token-claims.schema.json`:

- **JOSE Header:**
  - `typ`: **MUST** equal `"scop-session+jwt"`.
  - `alg`: **MUST** be a mutually supported asymmetric signature algorithm registered in the IANA JOSE Algorithms registry (matching the Gatekeeper's `supported_algs` policy, including classical, hybrid, or NIST-standardized post-quantum signature schemes; see Section 6.2). Unauthenticated (`"none"`) and symmetric MAC algorithms **MUST NOT** be accepted.
  - `kid`: Key identifier matching the Gatekeeper's verification keyset (published at the `jwks_uri` advertised in `SCOPDiscoveryDocument` and `Link: <...>; rel="https://w3id.org/scop/rel/jwks"` for isolated microservice/delegated verifiers) to support zero-downtime key rotation without hardcoded JWKS paths.
- **JWT Payload Claims (`SCOPSessionJWTClaims`):**

```json
{
  "iss": "https://gk.sergio.example",
  "sub": "https://alice.example/profile/card#me",
  "aud": "https://gk.sergio.example/mcp",
  "scop_protocol": "mcp-2026-07-28",
  "cnf": {
    "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I"
  },
  "iat": 1797236800,
  "nbf": 1797236800,
  "exp": 1797237100,
  "jti": "scop-sess-9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "policy_epoch": 42,
  "device_trust": "owner",
  "permitted_tools": ["read_free_busy", "propose_meeting"]
}
```

- **Per-Endpoint `permitted_tools` Partitioning:** `permitted_tools` generalizes across all capability-bearing protocols (MCP tool names, MQTT pub/sub topic capabilities such as `"sub:home/sensors/*"`, Matter cluster actions such as `"matter.thermostat.read"`, and custom vendor capabilities). Whenever a single handshake grants multiple endpoints, the Gatekeeper **MUST** partition the tier's surviving `allowedTools` strictly per plugin so that `endpoints[i].permitted_tools` and its `SCOPSessionJWT` contain **only** capabilities registered by `endpoints[i]`'s plugin—preventing cross-plugin capability leakage (e.g., an MQTT broker never learns which MCP calendar tools are granted). All capability strings **MUST** be free of ASCII/Unicode control and Bidi-override characters (Section 6.4).
- **Mandatory Endpoint Verification Rules:** Any execution endpoint verifying a `SCOPSessionJWT` **MUST** reject the request if:
  1. `header.typ != "scop-session+jwt"` or signature verification fails (`401 auth_required`);
  2. `aud` is not byte-identical to the receiving endpoint's canonical encrypted URI (`403 policy_denied`, preventing cross-endpoint replay between `/rtc/audio`, `/rtc/video`, `/mcp`, `mqtts://`, and `/matter/*`);
  3. `scop_protocol` does not match the endpoint's protocol handler (`403 policy_denied`);
  4. `cnf.jkt` does not match `BASE64URL(HASH(JCS(pop_proof.header.jwk)))` computed with a collision-resistant hash of at least 256-bit strength (SHA-256 baseline per RFC 7638, or stronger negotiated digest; Section 6.2) on the accompanying proof-of-possession signature (`401 auth_required`);
  5. `now >= exp` or `now < nbf - 5` (`401 auth_required`, optionally supplying `renegotiate_uri`);
  6. `jti` or `cnf.jkt` has been explicitly revoked (`401 auth_required`); or
  7. `policy_epoch` is older than the Gatekeeper's active safety/mode epoch (`409 epoch_revoked` with `renegotiate_uri` and `Link: <renegotiate_uri>; rel="https://w3id.org/scop/rel/renegotiate"` on HTTP, or MQTT v5 `DISCONNECT 0x87` User Properties per Section 2.4.4, unless the new mode terminally blocks the caller, in which case `403 policy_denied` **MAY** be returned directly).

---

### 2.4 Step 3: Sender-Constrained Execution Profiles

Plain RFC 6750 `Authorization: Bearer` tokens, replayable static passwords, cleartext transport schemes (`http://`, `ws://`, `coap://`, `mqtt://`), and HTTP `3xx` redirects **MUST NOT** be used on negotiated SCOP execution endpoints.

1. **Model Context Protocol (`mcp-2026-07-28` — `POST <endpoints[i].uri>`):**
   - **Headers:** `Authorization: DPoP <session_token>`, `DPoP: <dpop_proof_jwt>` (with `htm: "POST"`, `htu: "<endpoints[i].uri>"`, `ath: BASE64URL(HASH(<session_token>))` using SHA-256 or stronger `>= 256`-bit collision-resistant digest per Section 6.2), and `MCP-Protocol-Version: 2026-07-28`.
   - **`tools/list`:** The server **MUST** filter returned tool definitions strictly to `claims["permitted_tools"]`.
   - **`tools/call`:** If `params.name` is absent from `claims["permitted_tools"]` (or violates an active `schedulingWindow` with `enforcementScope` in `["calendar_slots", "both"]`), the server **MUST** reject the call with JSON-RPC error `-32003` (`HTTP 403 Forbidden`) prior to executing tool logic.
   - **Mid-Session Epoch Recovery:** On receiving `HTTP 409 Conflict` (`epoch_revoked`), an MCP client **MUST** verify `renegotiate_uri` shares the Step 1 `gatekeeper_uri` origin (and matches the `Link` header), execute at most one re-handshake, and resume with the refreshed `session_token` and filtered `permitted_tools`.

2. **Real-Time Audio & Video (`webrtc-audio`, `webrtc-video` — `POST <endpoints[i].uri>`):**
   - **Signaling Profile:** HTTP SDP negotiation **SHOULD** conform to WebRTC-HTTP Ingestion/Egress (RFC 9725 WHIP/WHEP) over HTTPS at `endpoints[i].uri`, authenticated with `Authorization: DPoP <session_token>` and `DPoP: <dpop_proof_jwt>`. ICE/TURN credentials returned in `Link: <turn:...>; rel="ice-server"` headers **MUST** have TTL `<= expires_in`, and WHIP/WHEP `201 Created` (`application/sdp`) or `409 Conflict` responses **SHOULD** carry `Link: <renegotiate_uri>; rel="https://w3id.org/scop/rel/renegotiate"`.
   - **Media Security & Continuous Safety Interlock:** Media streams **MUST** use DTLS-SRTP (DTLS 1.3+ **RECOMMENDED**). If host telemetry transitions to an unsafe motion state (`parked -> driving`), a paired phone's signed telemetry heartbeat exceeds `5` seconds (`motion_state -> "unknown"`), or `currentMode` switches to `EmergencyOnly` mid-call, the Gatekeeper **MUST** immediately terminate inbound/outbound video RTP tracks (or trigger SDP renegotiation removing `m=video`) within `1` second and increment `policy_epoch`.

3. **Constrained IoT / ACE-CoAP (`coap-v1` & any `coaps://` endpoint — `endpoints[i].uri` & `endpoints[i].authz_info_uri`):**
   - **Transport & Universal `coaps://` Hypermedia:** Endpoints **MUST** use `coaps://` over DTLS 1.3+ (or OSCORE RFC 8613) following ACE-OAuth (RFC 9200) with IANA COSE-registered asymmetric algorithms. Whenever `endpoints[i].uri` uses `coaps://` (including `coap-v1`, `coaps://` Matter Controller bridges, or custom CoAP extensions), `SCOPAccessResponse` **MUST** include the explicit queryless `coaps://` `endpoints[i].authz_info_uri`. Rather than hardcoding `/authz-info`, the Calling Entity **MUST** `POST` the `session_token` to `endpoints[i].authz_info_uri` to establish a PoP-bound DTLS/OSCORE security context bound to `cnf.jkt` before invoking `endpoints[i].uri`. Cleartext `coap://` **MUST NOT** carry SCOP tokens.

4. **Publish/Subscribe IoT Telemetry & Command (`mqtt-v5` — `mqtts://` or `wss://` at `endpoints[i].uri`):**
   - **Transport & In-Band `SCOP-DPOP-1` Enhanced Authentication:** Connections **MUST** use `mqtts://` over TLS 1.3+ (or MQTT over WebSockets `wss://` over TLS 1.3+); cleartext `mqtt://` **MUST NOT** be used. Clients authenticate in-band via OASIS MQTT v5.0 Enhanced Authentication (§4.12) setting `Authentication Method` (`0x15`) to `"SCOP-DPOP-1"` on `CONNECT` (and on `AUTH` `0x19 Re-authenticate` prior to `exp`).
   - **Sender-Constrained Proof Format (`typ: "scop-pop+jwt"`):** `Authentication Data` (`0x16`) carries a UTF-8 JSON object `{"session_token": "<SCOPSessionJWT>", "pop_proof": "<JWT>"}` (or two-step challenge response when the broker replies `AUTH 0x18 Continue authentication` with a fresh server nonce), where `pop_proof` is an asymmetric JWT signed by the private key matching `session_token.cnf.jkt` with JOSE header `typ: "scop-pop+jwt"` + public `jwk`, and payload claims `uri` (`=== endpoints[i].uri`), `ath` (`BASE64URL(HASH(session_token))`), `iat` (`|now - iat| <= 60s`), single-use `jti`, and `tls_exporter` (base64url 32-byte RFC 8446 / RFC 9266 TLS 1.3 exporter value under label `"EXPORTER-SCOP-MQTT-1"`) or broker `nonce`.
   - **Topic Capability Enforcement & Mid-Session Epoch Recovery:** Brokers **MUST** authorize `PUBLISH` and `SUBSCRIBE` packets strictly against the partitioned topic capabilities in `claims["permitted_tools"]` (e.g., `"sub:home/sensors/*"`, `"pub:home/hvac/target"`). If `policy_epoch` advances mid-session, the broker **MUST** send an MQTT v5 `DISCONNECT` packet with Reason Code `0x87 (Not authorized)` and MQTT v5 User Properties (`0x26`) `scop-error = "epoch_revoked"` and `scop-renegotiate-uri = "<renegotiate_uri>"`. Calling Entities **MUST** verify `scop-renegotiate-uri` shares the exact Step 1 `gatekeeper_uri` HTTPS origin (falling back to the Step 2 `renegotiate_uri` if omitted) and execute at most `1` automatic re-handshake per epoch change.

5. **Smart Home Fabric & Local Actuation (`matter-1.4` — Gatekeeper-Mediated Matter Controller Bridge):**
   - **Cryptographic NOC Isolation Boundary:** Because CSA Matter nodes operate on local IPv6 Thread or Wi-Fi fabrics governed by fabric Operational Certificates (NOCs) and CASE sessions, Gatekeepers **MUST NOT** export raw Matter fabric NOC private keys or device commissioning passcodes to external Calling Entities. Instead, a Gatekeeper (typically running on a Home Edge Hub / Thread Border Router; Section 1.3) exposes a queryless `https://`, `wss://`, or `coaps://` (+ `authz_info_uri`) Matter Controller capability endpoint at `endpoints[i].uri`.
   - **Execution & Cluster Scoping:** Calling Entities invoke `endpoints[i].uri` using standard HTTP DPoP (or ACE-OAuth PoP for `coaps://`) with their `SCOPSessionJWT` (`scop_protocol: "matter-1.4"`). The Gatekeeper's Matter Controller plugin verifies that the requested cluster/attribute operation is explicitly present in the partitioned `claims["permitted_tools"]` allowlist (e.g., `"matter.thermostat.read"`, `"matter.thermostat.set_setpoint"`) and translates authorized calls into local Matter CASE commands.

6. **Sandboxed Intake Fallback (`sandboxed-intake-form`):**
   - Unauthenticated or `Unknown` fallback endpoint at `endpoints[i].uri` accepting rate-limited, CSRF/origin-protected asynchronous contact submissions without granting direct Pod, MCP, IoT, or real-time media access.

---

### 2.5 Protocol Identifier Extensibility & Custom Transport Contract

`SCOPAccessRequest.supported_protocols`, `SCOPGatekeeperPolicy.tiers.<Tier>.allowedChannels`, `SCOPAccessResponse.endpoints[].protocol`, and `SCOPSessionJWTClaims.scop_protocol` are **open, extensible protocol-profile strings** matching `^[a-z0-9][a-z0-9._-]*$` (`1..64` characters)—never a closed enumeration ([ADR 0008](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)):

1. **Two-Tier Protocol Identifier Namespace:**
   - **Well-Known SCOP Profiles:** Lowercase `<family>-<version_or_profile>` identifiers defined in `SPEC.md` or public SCOP profile specifications (e.g., `mcp-2026-07-28`, `webrtc-audio`, `webrtc-video`, `coap-v1`, `mqtt-v5`, `matter-1.4`, `matrix-messaging`, `activitypub-bridge`, `sandboxed-intake-form`).
   - **Domain-Namespaced & Experimental Profiles:** Organizations, industry consortia, and vertical ecosystems **MAY** define custom protocol identifiers without modifying SCOP JSON Schemas by using reverse-DNS namespacing (`com.acme.energy-v1`, `org.ros2.telemetry-v1`) or experimental `x-<vendor>-<profile>` prefixes.
2. **Mandatory Four-Point Security Contract for Extension Protocols:**
   Every custom or community protocol binding **MUST** enforce all four invariants:
   - **Encrypted Transport Only:** `endpoints[i].uri` and `SCOPSessionJWTClaims.aud` **MUST** use an encrypted, authenticated transport scheme (TLS 1.3+, DTLS 1.3+, OSCORE, or CASE with `>= 128`-bit post-quantum-equivalent symmetric strength) and **MUST NOT** use cleartext schemes (`http://`, `ws://`, `coap://`, `mqtt://`, `ftp://`, `telnet://`). Any `coaps://` endpoint **MUST** include queryless `authz_info_uri`.
   - **Asymmetric Proof-of-Possession (`cnf.jkt`) & `aud` Pinning:** The protocol handler **MUST** validate `SCOPSessionJWT` (`typ == "scop-session+jwt"`, `aud === endpoints[i].uri`, `scop_protocol === endpoints[i].protocol`) and cryptographically verify caller possession of the private key matching `cnf.jkt` (via RFC 9449 DPoP on HTTP/WS, ACE-OAuth PoP on CoAPS, or `typ: "scop-pop+jwt"` channel-bound challenge/exporter proof on non-HTTP transports).
   - **Per-Endpoint `permitted_tools` Isolation & Text Hygiene:** Fine-grained operations, topics, or RPC methods **MUST** be gated by the plugin's partitioned `permitted_tools` claim, rejecting ASCII/Unicode control and Bidi characters.
   - **Continuous `policy_epoch` Revocation & Fail-Closed Guest Stripping:** Active sessions **MUST** terminate or trigger same-origin `renegotiate_uri` recovery (max `1` automatic re-handshake) when `policy_epoch` advances, and unrecognized custom protocols **MUST** evaluate fail-closed as `"unclassified"` in Stage 3 (`ephemeral_guest`).

---

## 3. Deterministic Three-Way Capability Intersection & Safety Algebra

Gatekeepers **MUST** compute negotiated capabilities via the following five-stage pipeline ([ADR 0003](./docs/adr/0003-deterministic-three-way-intersection-and-safety-interlocks.md), [ADR 0008](./docs/adr/0008-extensible-protocol-profiles-and-deployment-topologies.md)):

$$\text{EffectiveEndpoints} = F_{\text{caller}}\left(F_{\text{safety}}\left(F_{\text{guest}}\left(F_{\text{mode}}\left(F_{\text{tier}}(\text{Caller}, \text{Policy})\right)\right)\right)\right)$$

### 3.1 Five-Stage Evaluation Order

1. **Stage 1 — Tier Resolution ($F_{\text{tier}}$):**
   Match the authenticated `webid` against `tiers.InnerCircle.members`, then `tiers.Business.members`, else `Unknown` (**strict first-match precedence**: `InnerCircle > Business > Unknown`). Unauthenticated callers always resolve to `Unknown`.
   - *Guest Tier Suppression:* If the Gatekeeper session has `device_trust == "ephemeral_guest"` and the resolved tier appears in `guestDevicePolicy.suppressedTiers`, the effective tier **MUST** be downgraded to `Unknown` (suppressing privileged channels and tools).

2. **Stage 2 — Availability Mode Filter ($F_{\text{mode}}$):**
   Filter the tier's `allowedChannels` and `allowedTools` through the Principal's `currentMode` (applying `modeOverrides[currentMode]` if configured in `/profile/gatekeeper.json`, which supports `suppressedChannels`, `deniedTiers`, and explicit per-mode `allowedChannels` allow-overrides):

   | `currentMode` | `InnerCircle` Default Rule | `Business` Default Rule | `Unknown` Default Rule |
   | :--- | :--- | :--- | :--- |
   | `Available` | All configured `allowedChannels` & `allowedTools` | All configured `allowedChannels` & `allowedTools` (subject to `schedulingWindow`) | Configured `allowedChannels` (`sandboxed-intake-form`) |
   | `FocusWork` | All configured `allowedChannels` & `allowedTools` | Suppress `webrtc-video` & `webrtc-audio`; async `mcp-*`, messaging, & permitted non-media channels allowed | Configured `allowedChannels` (`sandboxed-intake-form` only) |
   | `Traveling` | All configured channels intersected with live mobile/automotive safety guards | Suppress `webrtc-video` & `webrtc-audio`; async `mcp-*`, messaging, & permitted non-media channels allowed | Configured `allowedChannels` (`sandboxed-intake-form` only) |
   | `EmergencyOnly` | Suppress `webrtc-video` and all physical IoT/actuation/transport channels (`coap-*`, `mqtt-*`, `matter-*`, custom transports) unless explicitly listed in `modeOverrides.EmergencyOnly.allowedChannels` (still intersected with `tiers.InnerCircle.allowedChannels` and never bypassing Stage 3/4 guards); permit `webrtc-audio`, messaging, & emergency/read-only tools | **Deny all channels & tools** (`403 policy_denied`) | **Deny all channels & tools** (`403 policy_denied`) |

3. **Stage 3 — Guest Category & Projection Overlay ($F_{\text{guest}}$):**
   When `device_trust == "ephemeral_guest"`, retain only channels whose Gatekeeper-verified normative category is present in `guestDevicePolicy.permittedCategories`, and retain only social/messaging bridges listed in `guestDevicePolicy.allowedSocialProjections`:

   | Protocol Pattern (Gatekeeper / Verified Plugin Manifest) | Normative Category |
   | :--- | :--- |
   | `mcp-*` | `mcp_tools` |
   | `webrtc-*`, `coap-*`, `mqtt-*`, `matter-*` | `transport` |
   | `matrix-*`, `xmpp-*`, `mls-*` | `messaging` |
   | `*-bridge` (e.g., `activitypub-bridge`) | `social_bridge` |
   | `sandboxed-intake-form` | `intake` |
   | Unrecognized custom / vendor extension (`com.vendor.*`, `x-*` without verified plugin manifest category) | `unclassified` *(always suppressed on `ephemeral_guest`)* |

   *(Security Rule: Protocol category assignment **MUST** be enforced by the Trusted Gatekeeper and verified plugin manifests—never via untrusted user-editable Pod overrides—so a policy typo cannot misclassify an IoT actuator as `"messaging"` on borrowed guest hardware.)*

4. **Stage 4 — Hardware Availability & Fail-Closed Physical Safety Guard ($F_{\text{safety}}$):**
   Intersect remaining channels with locally active, healthy Gatekeeper plugins (or healthy delegated edge workers), partition surviving `allowedTools` per plugin, and apply non-bypassable physical safety guards:
   - **Automotive & High-Velocity Motion Guard:** Whenever `device_type == "vehicle"` (or `device_type == "mobile"` paired to an **Android Auto** head-unit / vehicle telemetry context) **and** `motion_state` is in `["driving", "moving", "unknown"]`, the Gatekeeper **MUST** remove `webrtc-video`—even for `InnerCircle`.
   - **Fail-Closed Sensor Fusion & Split-Worker Heartbeat Guard:** If multiple sensors conflict (e.g., CAN-bus/VHAL gear reports `"parked"` while GNSS velocity exceeds `5 km/h`), local vehicle telemetry age exceeds `5` seconds, **or** in a split Front-Door Gatekeeper + paired **Android Auto** smartphone architecture (Section 1.3) the phone's signed telemetry heartbeat age exceeds `5` seconds (e.g., cellular tunnel loss), `motion_state` **MUST** evaluate as `"unknown"` (fail-closed -> `webrtc-video` suppressed).

5. **Stage 5 — Caller Protocol Intersection ($F_{\text{caller}}$):**
   Intersect surviving channels with `request.supported_protocols`.
   - If one or more non-intake channels remain, return `200 OK` with `status: "granted_scoped"`, per-endpoint partitioned `permitted_tools`, and `renegotiate_uri` (plus `guest_session_uri` if `device_trust == "ephemeral_guest"`, and `authz_info_uri` on any `coaps://` endpoint).
   - If zero scoped channels remain, check whether `Unknown.allowedChannels` permits `"sandboxed-intake-form"` under the active mode: if `"sandboxed-intake-form"` is permitted (either requested in `supported_protocols` or offered as the tier's sole fallback), return `200 OK` with `status: "restricted_fallback"` (redacting `active_mode`, `device_context`, `renegotiate_uri`, and `guest_session_uri` when `matched_tier == "Unknown"`); otherwise return `403 Forbidden` (`empty_intersection` or `policy_denied`).

### 3.2 Timezone-Safe `schedulingWindow` Evaluation

Schedule constraints (`tiers.<Tier>.schedulingWindow`) **MUST** use IANA Time Zone Database identifiers (e.g., `"Europe/Lisbon"`, `"America/New_York"`, `"UTC"`)—never ambiguous 3-letter abbreviations (`WET`, `CST`, `IST`).
- **`enforcementScope`:**
  - `"handshake"`: Requests arriving outside `[startLocalTime, endLocalTime)` in `timezone` on `days` downgrade `Business` to `Unknown` fallback (or `403` if no fallback).
  - `"calendar_slots"` (default): `POST <gatekeeper_uri>` succeeds 24/7 for asynchronous agents, while MCP scheduling tools (`propose_meeting`, `book_slot`) reject proposed target timestamps falling outside the window.
  - `"both"`: Enforces the window at both handshake time and calendar-slot booking time.
- **DST Gap & Fold Semantics:** During a spring-forward gap (non-existent local wall time), non-existent timestamps map forward to the first valid instant after the transition. During an autumn fall-back fold (repeated local hour), both occurrences are considered within the window if the wall-clock `HH:MM` falls inside `[startLocalTime, endLocalTime)`. If `endLocalTime < startLocalTime`, the interval wraps across local midnight into the following calendar day.

### 3.3 Solid Pod Policy Caching & Offline Staleness Bounds

Gatekeepers **MUST** cache `/profile/gatekeeper.json` using HTTP conditional requests (`ETag` / `If-None-Match`) and enforce `maxOfflinePolicyStalenessSeconds` (default `300`, maximum `3600`):
- While the Pod is unreachable and cache age `<= maxOfflinePolicyStalenessSeconds`, normal evaluation proceeds using the last cryptographically fetched policy.
- Once cache age exceeds `maxOfflinePolicyStalenessSeconds`, Gatekeepers **MUST** fail closed (`503 Service Unavailable`, `policy_unavailable`) for `Business` and `Unknown` callers, and **MUST** restrict `InnerCircle` callers to read-only/voice channels (`webrtc-audio`, messaging) with `expires_in <= 60` seconds until Pod connectivity recovers.

---

## 4. Solid Pod Schemas

### 4.1 Core Gatekeeper Policy (`/profile/gatekeeper.json`)

Stored in the Principal's Solid Pod under strict owner-only write ACP/WAC (`schemas/gatekeeper-policy.schema.json`):

```json
{
  "principalWebId": "https://sergio.example/profile/card#me",
  "currentMode": "FocusWork",
  "maxOfflinePolicyStalenessSeconds": 300,
  "tiers": {
    "InnerCircle": {
      "members": ["https://alice.example/profile/card#me"],
      "allowedChannels": [
        "mcp-2026-07-28",
        "webrtc-video",
        "webrtc-audio",
        "coap-v1",
        "mqtt-v5",
        "matter-1.4"
      ],
      "allowedTools": [
        "read_free_busy",
        "propose_meeting",
        "book_slot",
        "sub:home/sensors/*",
        "matter.thermostat.read",
        "matter.thermostat.set_setpoint"
      ],
      "autoApproveScheduling": true
    },
    "Business": {
      "members": ["https://recruiter.example/profile/card#me"],
      "allowedChannels": ["mcp-2026-07-28", "matrix-messaging", "webrtc-audio"],
      "allowedTools": ["read_free_busy", "propose_meeting"],
      "schedulingWindow": {
        "timezone": "Europe/Lisbon",
        "days": ["TUE", "WED", "THU"],
        "startLocalTime": "14:00",
        "endLocalTime": "17:00",
        "enforcementScope": "calendar_slots"
      },
      "autoApproveScheduling": false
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
    "permittedCategories": ["social_bridge", "messaging", "intake"],
    "suppressedTiers": ["InnerCircle"],
    "allowedSocialProjections": ["activitypub-bridge", "matrix-messaging"]
  }
}
```

### 4.2 Social Persona Projection (`/profile/projections/<plugin>.json`)

Enables a Principal to participate in external social networks or login adapters from a single Solid Pod without duplicating accounts, correlating pseudonymous personas, or exposing Pod storage ([ADR 0005](./docs/adr/0005-unlinkable-social-persona-projections-and-verified-inbound-routing.md), `schemas/social-projection.schema.json`):

```json
{
  "plugin": "activitypub-bridge",
  "enabled": true,
  "projectedIdentity": {
    "displayName": "Sergio (Tech & Protocols)",
    "handle": "@sergio@social.example.org",
    "avatarUrl": "https://cdn.social.example.org/personas/8f3a1c9e/avatar.png",
    "bio": "Building decentralized agentic protocols."
  },
  "outboundPermissions": ["publish_note", "reply"],
  "inboundRouting": {
    "defaultTier": "Unknown",
    "allowDirectMessagesFrom": ["InnerCircle", "Business"]
  }
}
```

#### Social Persona Isolation & Inbound Verification Rules

1. **Zero Pod Credential Exposure:** Bridge plugins **MUST NOT** receive Solid Pod OIDC tokens or direct filesystem/storage access to `/profile/gatekeeper.json` or sibling `/profile/projections/*.json` files. The Gatekeeper reads the single projection file and injects only the validated `SCOPSocialPersonaProjection` payload into the isolated adapter.
2. **Cross-Persona Asset Unlinkability:** When operating multiple distinct personas, `projectedIdentity.avatarUrl` **SHOULD** be served via a persona-isolated CDN/proxy hostname rather than the Principal's root WebID domain (`sergio.example`) to prevent HTTP/DNS correlation.
3. **Cryptographic Inbound Non-WebID Routing:** `inboundRouting.defaultTier` **MUST** be `"Unknown"`. An external federated actor (such as `@alice@mastodon.example` or `@alice:matrix.example`) **MAY** be elevated to `InnerCircle` or `Business` **if and only if** the Gatekeeper verifies:
   - **Protocol Signature:** Valid native federation signature (e.g., RFC 9421 HTTP Signature verified against the ActivityPub actor's public key, or signed Matrix federated event + verified device key); **and**
   - **Bidirectional WebID Back-Link:** The matched member's HTTPS WebID RDF document (present in `tiers.<Tier>.members`) explicitly contains `<member_webid> <https://w3id.org/scop/ns#linkedSocialActor> <external_actor_uri>` (or `as:alsoKnownAs`). Unidirectional profile bio links on external platforms **MUST NOT** grant tier elevation.

---

## 5. Ephemeral Guest Device Roaming (Zero-Trace Borrowed Hardware Flow)

When a Principal accesses messaging or social projections from borrowed hardware, SCOP enforces a strict cryptographic boundary between the **Borrowed Guest Client** (untrusted host) and the Principal's **Trusted Gatekeeper / Authorization Server** ([ADR 0006](./docs/adr/0006-server-enforced-ephemeral-guest-device-roaming.md), [ADR 0007](./docs/adr/0007-capability-bound-hypermedia-and-epoch-recovery.md)):

1. **WebID Entry & Volatile-Memory Key Generation:**
   On the Borrowed Guest Client, the Principal enters only their WebID. The client performs Step 1 discovery (obtaining `gatekeeper_uri`, optional `supported_algs`, and `guest_device_auth_uri`, or falling back to `device_authorization_endpoint` in the Principal's `solid:oidcIssuer` metadata) and generates an ephemeral asymmetric keypair (`ephemeral_dpop_jwk`) matching a mutually supported IANA JOSE signature algorithm (Section 6.2) strictly in volatile memory:
   - The private key **MUST** reside exclusively in volatile memory (configured as non-exportable where the host environment supports key-isolation semantics) and **MUST NOT** be written to non-volatile storage, persistent client stores, cookies, navigation caches, or crash-dump artifacts.
   - All client-side session buffers **MUST** remain isolated from persistent disk caching for the lifetime of the guest session.

2. **Proximity- & DPoP-Bound Cross-Device Authorization:**
   - The Borrowed Guest Client initiates an OAuth 2.0 Device Authorization Grant (RFC 8628) at `guest_device_auth_uri` (or `device_authorization_endpoint`), binding `dpop_jkt = BASE64URL(HASH(JCS(ephemeral_dpop_jwk)))` (using SHA-256 or stronger `>= 256`-bit collision-resistant digest per Section 6.2) on the initial device authorization request (RFC 9449 §10).
   - To defeat remote QR phishing and session fixation, approval on the Principal's primary Passkey authenticator **MUST** enforce physical proximity or visual channel binding: either FIDO2/WebAuthn hybrid BLE proximity verification or entry/confirmation of a dynamic 6-digit Short Authentication String (SAS) rendered locally by the Borrowed Guest Client. Blind one-tap `verification_uri_complete` auto-approval **MUST NOT** be permitted.
   - Upon approval, the Trusted Gatekeeper mints a unique, queryless, fragmentless opaque HTTPS `guest_session_uri` (e.g., `https://gk.sergio.example/scop/guest-sessions/gs_9b1deb4d`) pinned to the `gatekeeper_uri` origin and delivers it **both** to the Principal's primary authenticator (for one-tap remote revocation) **and** inside `SCOPAccessResponse` (`guest_session_uri` + `Link: <guest_session_uri>; rel="https://w3id.org/scop/rel/guest-session"`) to the Borrowed Guest Client.
   - Issued guest tokens carry `"device_trust": "ephemeral_guest"` with rolling lifetimes `<= 120` seconds, renewable at `renegotiate_uri` only up to the hard ceiling `guestDevicePolicy.maxSessionTtlSeconds` (`30..3600` seconds) from initial grant.

3. **Server-Side Policy Overlay Enforcement:**
   The Principal's **Trusted Gatekeeper** (never the untrusted Borrowed Guest Client alone) **MUST** enforce `guestDevicePolicy` server-side:
   - The Borrowed Guest Client **MUST NOT** receive raw Solid Pod read/write tokens.
   - `InnerCircle` (and any tier in `suppressedTiers`) member lists, vaults, tools, and any projection absent from `allowedSocialProjections` **MUST** be stripped server-side before bytes leave the Trusted Gatekeeper.
   - All HTTP responses to an `ephemeral_guest` session **MUST** include `Cache-Control: no-store, max-age=0`.

4. **Local & Remote Zero-Trace Teardown (`DELETE <guest_session_uri>`):**
   - **Capability-Bound Endpoint:** `DELETE <guest_session_uri>` hosted on the **Trusted Gatekeeper** (using the exact opaque path-bound URI returned at session establishment, with zero client path or query-string construction so `dpop.payload.htu === guest_session_uri`).
   - **Authentication:** Accepts **either** (a) a DPoP-authenticated request signed by the Borrowed Guest Client's `ephemeral_dpop_jwk` **or** (b) an owner-authenticated Solid-OIDC + DPoP request from the Principal's primary authenticator (providing an instant remote kill-switch if the borrowed device loses connectivity, freezes, or is physically lost).
   - **Server & Client Effects:** The Trusted Gatekeeper **MUST** immediately revoke the guest session (`jkt` revocation + `policy_epoch` increment) and return `204 No Content` with `Cache-Control: no-store` and `Clear-Site-Data: "cache", "cookies", "storage", "executionContexts"`. Upon receiving teardown, `maxSessionTtlSeconds` TTL expiry, screen lock, or session termination, the Borrowed Guest Client **MUST** immediately discard and zeroize the volatile keypair, hydrated projections, and session clipboard entries.

---

## 6. Cryptographic, Security & Privacy Requirements

### 6.1 Mandatory Solid-OIDC + RFC 9449 DPoP Verification Checklist

Gatekeepers verifying `POST <gatekeeper_uri>` / `POST <renegotiate_uri>` (and execution or teardown endpoints verifying Step 3 `SCOPSessionJWT` or `DELETE <guest_session_uri>` requests) **MUST** perform all eight checks:

1. **Header Syntax & Type Separation:** Confirm HTTP `Authorization` uses scheme `DPoP` (not `Bearer`); verify `dpop.header.typ == "dpop+jwt"` on HTTP/WS (or `pop_proof.header.typ == "scop-pop+jwt"` on MQTT v5 `SCOP-DPOP-1` and non-HTTP transports) and token `header.typ` matches expected type (`"at+jwt"`, `"JWT"`/`"id_token"` on Step 2; `"scop-session+jwt"` on Step 3) to prevent token type-confusion attacks.
2. **Negotiated Asymmetric Algorithm Policy:** Verify both token and DPoP/PoP proof `alg` headers specify IANA-registered asymmetric digital signature identifiers permitted by the Gatekeeper's policy (and advertised in `supported_algs` when present; Section 6.2); unconditionally reject `"none"` and all symmetric MAC algorithms.
3. **WebID-to-Issuer Delegation (`solid:oidcIssuer`):** On Step 2, extract `webid` and `iss` from the Solid-OIDC token, dereference `webid` over HTTPS, and confirm the WebID RDF graph contains `<webid> <http://www.w3.org/ns/solid/terms#oidcIssuer> <iss>` before validating the token signature against `iss`'s OIDC discovery JWKS.
4. **Token Claims (`exp`, `nbf`, `aud`):** Verify token validity window (`5s` max clock skew on `nbf`/`exp`) and confirm `aud` includes `"solid"` or the canonical `gatekeeper_uri` on Step 2 (and equals the exact encrypted `endpoints[i].uri` on Step 3).
5. **Proof-of-Possession Key Binding (`cnf.jkt`):** Compute the RFC 7638 JWK thumbprint of the proof's `header.jwk` using a collision-resistant hash of at least 256-bit strength (SHA-256 baseline or stronger negotiated digest; verifying `jwk` contains no private key parameters) and confirm byte-equality with `token.cnf.jkt`.
6. **Target & Token Hash Binding (`htm`, `htu`/`uri`, `ath`):** On HTTP/WS, verify `dpop.payload.htm` matches the HTTP method (`"POST"` / `"DELETE"`) and `dpop.payload.htu` matches the exact scheme+authority+path of the target capability URI (`gatekeeper_uri`, `renegotiate_uri`, `endpoints[i].uri`, or `guest_session_uri`); on MQTT v5 `SCOP-DPOP-1`, verify `pop_proof.payload.uri === endpoints[i].uri` and channel-bound `tls_exporter` (`EXPORTER-SCOP-MQTT-1`) or broker `nonce`; and verify `ath === BASE64URL(HASH(ascii(token)))` using a hash function with at least 256-bit collision resistance (SHA-256 or stronger; Section 6.2).
7. **Bounded Clock Skew & Replay Cache (`iat`, `jti`, `DPoP-Nonce`):** Reject DPoP/PoP proofs where `|now - payload.iat| > 60` seconds. Record `(cnf.jkt, payload.jti)` in an atomic single-use replay cache with TTL `>= 120` seconds, rejecting duplicates with `401 Unauthorized` (or transport auth failure). Gatekeepers under high load **MAY** require `DPoP-Nonce` (RFC 9449 §8).
8. **Body Claim & Hypermedia Origin Consistency:** If `request.caller_webid` is supplied in Step 2, verify exact string equality with the authenticated `webid` claim (`403 webid_mismatch` on discrepancy). Clients **MUST** reject `3xx` redirects on authenticated calls, verify `Link` header parity against JSON `*_uri` fields, and verify `renegotiate_uri`, `scop-renegotiate-uri`, and `guest_session_uri` match the verified Step 1 `gatekeeper_uri` origin.

### 6.2 Cryptographic Agility & Post-Quantum Readiness

SCOP is strictly language-, runtime-, and cryptographic-library-agnostic. Implementations **MUST** satisfy four cryptographic agility and post-quantum readiness requirements:

1. **IANA JOSE/COSE Algorithm Negotiation:** Implementations **MUST** negotiate and validate asymmetric signature and proof-of-possession algorithms via registered IANA JOSE (`JSON Web Signature and Encryption Algorithms`) and IANA COSE (`COSE Algorithms`, for `coap-v1` / ACE-OAuth) identifiers—advertised through optional `SCOPDiscoveryDocument.supported_algs` and `WWW-Authenticate: DPoP algs=...` parameters—rather than hardcoding any single elliptic curve or signature primitive. This ensures deployments can seamlessly adopt NIST-standardized post-quantum signature schemes (e.g., ML-DSA, SLH-DSA) or hybrid classical/post-quantum composite algorithms without breaking the SCOP wire protocol.
2. **Minimum 256-Bit Collision-Resistant Digest Strength:** Proof-of-possession token digests (such as `ath`) and public-key thumbprints (`cnf.jkt`, `dpop_jkt`) **MUST** use a collision-resistant cryptographic hash function providing at least **256-bit collision resistance** (SHA-256 or stronger IANA-registered hash algorithms). Digests offering less than 256-bit collision resistance **MUST NOT** be accepted.
3. **TLS 1.3+ & Hybrid Post-Quantum Key Exchange:** All SCOP HTTP, WebSocket, and MQTT endpoints (`https://`, `wss://`, `mqtts://`) **MUST** use **TLS 1.3 or later**, `coaps://` endpoints **MUST** use **DTLS 1.3 or later** (or OSCORE with `>= 128`-bit post-quantum-equivalent symmetric strength), and extension transports **MUST** provide `>= 128`-bit post-quantum-equivalent authenticated encryption, rejecting earlier protocol versions and all cleartext schemes. Deployments **SHOULD** enable hybrid post-quantum key exchange groups (e.g., ML-KEM–based hybrid groups) when available to defend capability negotiations and persona projections against harvest-now, decrypt-later adversaries.
4. **Volatile-Only Ephemeral Guest Session Keys:** In Ephemeral Guest Device Roaming (Section 5), the Borrowed Guest Client **MUST** generate and hold the ephemeral session keypair (`ephemeral_dpop_jwk`) strictly in volatile memory without persisting private key material to non-volatile storage, and **MUST** discard and zeroize the keypair immediately upon session termination (`DELETE <guest_session_uri>`), screen lock, or `maxSessionTtlSeconds` TTL expiry.

### 6.3 Physical Safety Precedence

Physical device safety interlocks **MUST** execute after tier and mode evaluation and **MUST** override all caller permissions, including `InnerCircle`. Safety transitions (`parked -> driving` or `> 5s` paired-vehicle telemetry heartbeat loss) **MUST** revoke or downgrade live media sessions within `1` second and advance `policy_epoch` so subsequent stale-epoch tool/signaling/MQTT requests receive `409 epoch_revoked` (or MQTT `0x87` `epoch_revoked`) with `renegotiate_uri`.

### 6.4 Bidirectional Prompt-Injection & UI/Log Spoofing Isolation

Peer-supplied and capability text fields—including `SCOPAccessRequest.intent`, `SCOPAccessResponse.endpoints[].constraints`, `allowedTools`, `permitted_tools`, MCP tool descriptions, and social `projectedIdentity` fields—**MUST** be stripped of or rejected when containing ASCII/Unicode control characters (`U+0000..U+001F`, `U+007F..U+009F`) or Unicode bidirectional overrides (`U+202A..U+202E`, `U+2066..U+2069`). Both Gatekeepers and Calling Entities **MUST** treat peer strings strictly as untrusted data: `intent` **MUST NOT** influence tier resolution, ACP policy, or tool grants, and peer strings **MUST NOT** be interpolated unescaped into privileged LLM system prompts.

### 6.5 Borrowed-Hardware Residual Threat Boundary

Client-side volatile memory zeroization cannot defend against a physically modified kiosk equipped with a hardware video grabber, DMA tap, or compromised OS kernel swap dumper. Principals and implementations **MUST** therefore rely on **server-side** `guestDevicePolicy.suppressedTiers`, `allowedSocialProjections`, and bounded `maxSessionTtlSeconds` to ensure high-sensitivity vaults (`InnerCircle`) never enter the borrowed host's memory space.
