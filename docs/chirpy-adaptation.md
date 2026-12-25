# Adapting XiaoZhi to the Chirpy API

Analysis-only document (no code changes). It compares this firmware's protocol
architecture with the sibling `../chirpy` service and lays out concrete
adaptation options, with file-level anchors on both sides.

> **Design-doc basis (current)**: `../chirpy/.platonic/specs/RFC-014-chirpy-device-protocol-v1.md`
> (CDP v1 — the device-facing `/v1` surface, `LiveSessionDescriptor` and the
> ACP-shaped `Event` control plane) and
> `../chirpy/.platonic/specs/RFC-015-chirpy-device-identity-account-binding.md`
> (device identity via MiraCloud AKSK + gateway re-sign; closes RFC-014 §9.1 Q1).
> Chirpy's `/v1/chirpy/*` routes were atomically renamed to `/v1/*` with **no
> compatibility alias**, and the R2/highlive and device-identity design drafts
> were retired in favour of those RFCs. The consumer-side firmware design in
> this repo is
> `.platonic/drafts/2026-12-24-xiaozhi-as-chirpy-device-platform-adaptation-design.md`
> (platform identity chain); the earlier "Activation 换发 JWT" CDP v1 draft was
> retired via the Draft Retirement Gate, with its protocol/media plane carried by
> RFC-014 §5.5 and §5 below.

## 1. XiaoZhi architecture (what a server has to satisfy)

### 1.1 Layer map

| Layer | Files | Responsibility |
|---|---|---|
| Orchestration | `main/application.cc`, `main/device_state_machine.cc`, `main/device_state.h` | Event loop (`xEventGroup` bits), `SetDeviceState()` transitions, audio/UI scheduling |
| Transport contract | `main/protocols/protocol.h`, `protocol.cc` | `Protocol` abstract interface: callbacks, `hello`, listen/abort/MCP JSON messages, `AudioStreamPacket`, `server_sample_rate_` |
| Transports | `websocket_protocol.{h,cc}`, `mqtt_protocol.{h,cc}`, `udp_probe.h` | Two implementations: WS (JSON + binary Opus) and MQTT+UDP (JSON control + AES-CTR Opus over UDP) |
| Audio | `main/audio/audio_service.*` | Opus encode/decode, 60 ms frames (`OPUS_FRAME_DURATION_MS`), wake word, VAD, AEC, bounded queues |
| Capabilities | `main/mcp_server.*`, `mcp_tools.*`, `main/ota.cc`, `main/settings.h` | MCP tool inventory, OTA/activation and NVS config, `AddClientCapabilities` |
| Network seam | `main/boards/common/board.h` → `NetworkInterface` (`web_socket.h`, `http.h`, `udp.h`, `mqtt.h`) | `CreateWebSocket(1)`, `CreateHttp()`; board-specific (WiFi / 4G modem / Ethernet) |

### 1.2 Boot and configuration chain

`CONFIG_OTA_URL` (`main/Kconfig.projbuild`) → `Ota::CheckVersion()` (`main/ota.cc`)
→ OTA response JSON. `Ota::ParseServerConfig()` writes the `mqtt` and
`websocket` objects into NVS namespaces (`Settings("websocket", true)`), and
`Application::InitializeProtocol()` chooses **one** `Protocol` implementation
from `HasMqttConfig()` / `HasWebsocketConfig()`, defaulting to MQTT. The OTA
request also advertises `Protocol::AddClientCapabilities()` (`features`: mcp,
aec, glyph_push, udp_probe) — this is the OTA protocol-feature contract.

Activation is a separate `POST <ota_url>/activate` with an HMAC-SHA256
challenge/serial-number payload (`Ota::Activate()`), unrelated to the voice
transport.

### 1.3 Session lifecycle (WS path)

1. `OpenAudioChannel()` reads `websocket.url`, `websocket.token`,
   `websocket.version` from NVS; sets headers `Authorization: Bearer <token>`,
   `Protocol-Version`, `Device-Id` (MAC), `Client-Id` (UUID).
2. Device sends `hello` (JSON text): `type=hello`, `version`, `features`,
   `text_font`, `transport=websocket`,
   `audio_params={format:opus, sample_rate:16000, channels:1, frame_duration:60}`.
3. Device waits up to 10 s for server `hello` with `transport=websocket`,
   optional `session_id`, and `audio_params.sample_rate` (default 24000) /
   `frame_duration` (default 60). Then `on_audio_channel_opened_` fires.
4. Binary frames are Opus (version 1 raw, version 2/3 with a small header);
   text frames are JSON dispatched by `type` in `Application`'s
   `OnIncomingJson` callback.
5. `CloseAudioChannel()` just drops the socket; `OnDisconnected` →
   `CancelTts()` → `SetDeviceState(kDeviceStateIdle)`.

### 1.4 JSON message contract the device expects

Device → server (`protocol.cc`): `listen` (state `detect`/`start`/`stop`,
mode `auto`/`manual`/`realtime`), `abort` (reason `wake_word_detected`), `mcp`
(payload), all with `session_id`.

Server → device (`application.cc:633-820`):

| `type` | Fields / effect |
|---|---|
| `tts` | `state=start` (reset decoder, gate mic, `SetDeviceState(Speaking)`), `stop` (→ Listening/Idle), `sentence_start` (`text`, optional glyph payload → display) |
| `stt` | `text` → display "user" message |
| `llm` | `emotion` → display emotion |
| `mcp` | `payload` → `McpServer::ParseMessage()`; replies via `SendMcpMessage` |
| `system` | `command=reboot` |
| `alert` | `status`, `message`, `emotion` |
| `notify` | `audio_url`, `subtitles[]` → notification player |
| `custom` | optional (`CONFIG_RECEIVE_CUSTOM_MESSAGE`) |

The state machine only allows `idle→connecting→listening↔speaking`; TTS
start/stop JSON is what actually drives those transitions. `Protocol::IsTimeout()`
closes a channel after 120 s without incoming traffic.

### 1.5 Audio contract

- Uplink: 16 kHz mono Opus, 60 ms frames, from `audio_service.cc` encoder.
- Downlink: Opus at `server_sample_rate_` (typically 24 kHz), 60 ms frames;
  decoder is re-opened at `server_sample_rate_` (`ResetDecoder`).
- `AudioStreamPacket` carries `timestamp` for server-side AEC (binary v2),
  `playback_id`/`media_position_ms` for progress.
- Queues are bounded (`MAX_DECODE_PACKETS_IN_QUEUE`, `MAX_SEND_PACKETS_IN_QUEUE`);
  no unbounded allocations in the audio path. SRAM budget on no-PSRAM boards is
  ~10–20 KB free (see `CONTRIBUTING.md`).

## 2. Chirpy API (what is actually available)

Source: `../chirpy/README.md`, `../chirpy/.platonic/specs/RFC-014-chirpy-device-protocol-v1.md`,
`../chirpy/.platonic/specs/RFC-015-chirpy-device-identity-account-binding.md`,
`crates/chirpy-server/src/http/*`, `crates/chirpy-contract/src/*`,
`crates/chirpy-livekit/src/token.rs`, `signal.rs`, `audio_track.rs`,
`crates/chirpy-worker/src/agent_channel/*`,
`../chirpy/.platonic/analysis/2026-12-24-chirpy-device-adaptation-grounding-analysis.md`,
`RFC-002-*` (§5 auth/minting/identity), `RFC-006-*` (ACP `Event`).

CDP v1 is a **general** device-facing control surface: every route is
`/v1/<name>` (no `/chirpy` prefix, **no compatibility alias** — removed paths
return 404). Vendor identifiers live only inside the descriptor, never in a
path. `require_auth` (gateway RS256 downstream JWT, `typ: downstream`,
`aud = CHIRPY_GATEWAY_AUDIENCE`) gates the whole `/v1` nest;
`CHIRPY_AUTH_ENABLED=false` is lab-only.

| Endpoint | Auth | Contract |
|---|---|---|
| `POST /v1/token` | downstream JWT | **primary device entry**: optional `room`/`identity`/`name`/`metadata`/`conversation_key`/`capabilities` → 200 `LiveSessionDescriptor` (§2.1); identity derived from claims (`principal = claims.sub else claims.account_id`), body `identity` must match or be empty |
| `POST /v1/token/refresh` | downstream JWT + `session_id` | re-mint `media.token` for the same `room`/`identity`/`conversation_key`; `404 TOKEN_SESSION_UNKNOWN`, `410 TOKEN_SESSION_EXPIRED` |
| `POST /v1/token/leave` | downstream JWT + `session_id` | explicit teardown: release cached adapter, invalidate refresh/events handle; idempotent (204) |
| `GET /v1/events` (SSE) | downstream JWT + `session_id` | **device control plane, server → device**: replay + live stream of the ACP-shaped `Event{type, run_id, turn_id, seq, task_id?, payload}`; `id: <seq>` for `Last-Event-ID` (or `?since=`); bounded queue 64, overflow ⇒ terminal `EVENT_QUEUE_OVERFLOW` |
| `POST /v1/events` | downstream JWT + `session_id` | **device → server**: closed control-frame set `cancel` / `permission_response` / `ping` (no `user_message`); unknown ⇒ `400 UNSUPPORTED_CONTROL_FRAME` |
| `GET /v1/agent/{conversation_key}` (WS) | downstream JWT | **worker ↔ server** Agent Channel: inbound `user_message`/`cancel`/`permission_response`/`ping`; outbound `Event`; text frames only, queue depth 64 |
| `POST /v1/runs` | downstream JWT | `{request_id, text\|input, context.conversation_key?, idempotency_key?}` → 202 `{run_id, events_url}` |
| `GET /v1/runs/{id}/events` | downstream JWT | SSE replay + live stream of the same `Event` envelope |
| `GET /v1/runs/{id}`, `DELETE /v1/runs/{id}`, `DELETE /v1/conversations/{key}` | downstream JWT | status / cancel / adapter release |
| `GET /healthz`, `/v1/healthz` | public | liveness; `/v1/healthz` advertises `protocol: "chirpy-device/v1"` |

### 2.1 `LiveSessionDescriptor` (`POST /v1/token`)

```
{
  "session_id": "<live-session handle; not the Chirpy context key, not Protocol::session_id_>",
  "identity": "<claims-derived principal>",
  "room": "<uuid or supplied room>",
  "conversation_key": "<resolved key>",
  "expires_at": "<RFC3339, = nbf + CHIRPY_LIVEKIT_TOKEN_TTL>",
  "media": { "vendor": "livekit", "url": "<publicUrl>", "token": "<HS256 room JWT, VideoGrant::device>",
             "signaling_path": "/rtc", "protocol_version": 19,
             "audio": { "sample_rate": 16000, "frame_duration_ms": 20, "rtp_clock_rate": 48000 } },
  "control": { "events_url": "/v1/events", "refresh_url": "/v1/token/refresh", "leave_url": "/v1/token/leave" },
  "capabilities": { "events": true, "data_channel_events": true, "audio_publish": true,
                    "audio_subscribe": true, "text_input": true, "permission_request": true,
                    "wake_word_gate": true }
}
```

No flat top-level `url`/`token` aliases; `capabilities` is a closed set
(unknown names ⇒ `400 UNSUPPORTED_CAPABILITY`), and legacy XiaoZhi
capabilities (`mcp`, `glyph_push`, `notify`, `aec`, OTA activation) are **not**
part of CDP v1. `chirpy.event` is an optional best-effort LiveKit reliable
data-topic mirror of the same `Event` JSON; `/v1/events` SSE is authoritative
for ordering and replay.

### 2.2 Media plane and agent/control plan (unchanged)

LiveKit `/rtc` WebSocket (`/rtc?protocol=19&...`, protobuf
`SignalRequest`/`SignalResponse`, ICE/DTLS-SRTP), WebRTC Opus RTP at a 48 kHz
clock, 16 kHz PCM16 20 ms frames inside the worker, `opus-pure`.
`chirpy-worker` subscribes to the device's mic track, runs
VAD→STT→Agent Channel→TTS, publishes the agent's audio track. STT/TTS are
Baidu REST; understanding is in `chirpy-agent`/`chirpy-runtime` (FlowJet ACP
delegation). The descriptor only *describes* this plane; it does not wrap or
re-frame it. `/v1/events` is a fourth delivery surface for the same `Event`
envelope, not a second backend. Chirpy's design constraints: media ≠
business, voice ≠ task, protocol clarity, single ACP backend, least privilege
(devices never get server secrets).

### 2.3 Device identity (RFC-015, closes RFC-014 §9.1 Q1)

A device is a MiraCloud `principal_type = device` principal. It exchanges a
platform-issued per-device AKSK at `miracloud-identity /v1/auth`
(`DeviceAKSK` AuthProvider) for an RS256 platform token, then reaches chirpy
through the `miracloud-gateway /v1/chirpy` **segment** (segment ≠ chirpy route
path), which re-signs the `typ: downstream` JWT that `chirpy-identity`'s
existing `DownstreamVerifier` already accepts. Unclaimed devices use a
factory-provisioned **restricted AKSK** (scope `activation` only) until
binding rotates it to a full-scope AKSK; four activation channels (dynamic QR,
web short code, voice TTS code, display code) share one `ActivationSession`.
Workspace auto-assignment is server-side and device-invisible. The XiaoZhi
"Activation 换发 JWT" OTA flow is one consumer of that platform contract (a
credential-delivery channel, not a minting site).

## 3. Gap analysis

| Dimension | XiaoZhi | Chirpy (CDP v1) | Consequence |
|---|---|---|---|
| Media transport | WS binary Opus or MQTT+UDP AES-CTR | LiveKit WebRTC/RTP + `/rtc` signalling | **No compatible media path.** Chirpy has no WS audio endpoint. |
| Control protocol | `hello`/`listen`/`tts`/`stt`/`mcp`/`alert` JSON, `session_id` | ACP-shaped `Event` envelopes (`agent_message_chunk`, `prompt_response`, `error`, `ping`, `permission_request`), `run_id`/`turn_id`/`seq`; `cancel`/`permission_response`/`ping` upstream | Different vocabulary; no `tts` state machine, no STT text, no MCP tool calls. |
| Audio format | 16 kHz up / 24 kHz down, 60 ms Opus frames | 16 kHz mono PCM16 20 ms frames → 48 kHz Opus RTP clock (declared in `media.audio`) | Frame duration and clock mismatch; RTP/SRTP + ICE stack needed. |
| Auth | static `websocket.token` in NVS (`Bearer`), `Device-Id`/`Client-Id` headers | RS256 downstream JWT from the MiraCloud gateway (AKSK→platform token→re-sign), then short-lived HS256 `media.token` | Device needs a platform AKSK/token-exchange path; no JWKS/RS256 verifier on device (opaque bearer only). |
| Config | OTA response `mqtt`/`websocket` sections in NVS | one base URL + one credential; descriptor self-describes `media.*`/`control.*`/`expires_at`/`capabilities` | Provisioning must be replaced or shimmed. |
| Capabilities | MCP tools, glyph push, notify, server AEC, OTA activation | closed CDP v1 set (`events`, `data_channel_events`, `audio_publish`, `audio_subscribe`, `text_input`, `permission_request`, `wake_word_gate`) | MCP/display/OTA features must be dropped or implemented locally; never faked on the Chirpy wire. |
| VAD/wake/AEC | on-device (AFE/esp-sr) | worker-side VAD; `wake_word_gate` = device-local wake word gates session start only | Duplicated or unused logic; device-side wake word can stay as a local trigger. |
| SRAM/CPU | tight (10–20 KB free on some boards) | WebRTC + DTLS/SRTP + ICE + protobuf signalling | LiveKit client SDK is heavy; needs PSRAM-capable targets and careful budgeting. |

**Bottom line:** Chirpy's HTTP API is a *business/control* API; its media plane
is LiveKit. There is no "point the WebSocket URL at Chirpy" adaptation. Either
(a) bring the device onto LiveKit as a CDP v1 consumer, or (b) add a
XiaoZhi-compatible protocol adapter in front of Chirpy's control plane.
RFC-014 §5.5 explicitly names this firmware as one CDP v1 consumer example,
and RFC-015 makes the platform-AKSK + gateway-re-sign flow the only
device-facing auth boundary, so option (a) matches Chirpy's intended
architecture; option (b) requires new server-side endpoints and a documented
credential exception.

## 4. Adaptation options

### Option A (recommended): device joins LiveKit as a CDP v1 consumer

Add a third `Protocol` implementation, `CdpProtocol`, selected by a Kconfig
choice. Keep the `Protocol` interface intact so `Application`/state machine
are untouched. RFC-014 §5.5 is the normative consumer example and §5 below is
the protocol/media-plane baseline (the earlier "Activation 换发 JWT" draft that
supplied it was retired);
`.platonic/drafts/2026-12-24-xiaozhi-as-chirpy-device-platform-adaptation-design.md`
adds the platform identity chain.

1. **Credentials / provisioning**
   - Terminal state (RFC-015): hold a per-device AKSK in secure storage,
     `POST /v1/auth` for a platform token, then let the
     `miracloud-gateway /v1/chirpy` segment re-sign the downstream JWT.
     `POST /v1/token` uses `Authorization: Bearer <downstream JWT>`; the
     request body must **not** carry `identity` when claims carry a principal
     (RFC-002 §5.4; mismatch ⇒ 403).
   - Transitional: reuse `Ota::Activate()`'s HMAC-SHA256
     challenge/serial-number flow as an AKSK/credential-delivery channel
     ("Activation 换发 JWT"), storing the token in a `cdp` NVS namespace.
     RFC-014 §9.1 Q1 closure calls this "one consumer of that platform
     contract" — it is a delivery channel, not a minting site.
   - Never send the downstream JWT to LiveKit, nor `media.token` to `/v1/*`;
     no static `websocket.token` fallback (RFC-002 §5.2). The device does
     not verify or sign JWTs (no JWKS/RS256 verifier).
2. **Media plane**
   - `POST /v1/token` via `NetworkInterface::CreateHttp()`, parse the
     `LiveSessionDescriptor`, cache it until near `expires_at`, keep
     `session_id` in RAM, then join `media.url + media.signaling_path`
     (`/rtc?protocol=19`) with `media.token`. Implement the LiveKit client
     subset: protobuf signalling (`SignalRequest`/`SignalResponse`, protocol
     version 19), ICE/DTLS-SRTP, Opus RTP publish/subscribe.
     `chirpy-livekit/src/signal.rs` and `audio_track.rs` are the reference
     wire format; LiveKit's `client-sdk-esp32` is the practical implementation
     base.
   - Map `AudioStreamPacket` → RTP using the descriptor's declared
     `media.audio`: 60 ms device frames vs 20 ms worker frames and 48 kHz RTP
     clock. Either reconfigure `OPUS_FRAME_DURATION_MS` to 20 (touches
     `audio_service.*`, all boards, and the hello contract) or split/pad 60 ms
     frames into 20 ms RTP packets in the new protocol; the latter keeps
     core/audio untouched and is what RFC-014 §5.5 prescribes. Downlink must
     produce Opus frames at `server_sample_rate_` (set to 16000 to match
     Chirpy's 16 kHz agent track).
   - `OnIncomingAudio` / `SendAudio` callbacks stay as-is; binary framing
     (`BinaryProtocol2/3`) is irrelevant for this transport.
3. **Control plane mapping**
   - `GET /v1/events` (SSE, `Last-Event-ID` replay, bounded queue) is the
     device-facing control plane. `/v1/agent/{key}` is a **worker-side** seam;
     the device must not open it. A thin `cdp_event_adapter` maps
     `agent_message_chunk` → `tts`/`sentence_start`, `prompt_response` →
     `tts:stop`, `error` → `alert`, and detects `seq` gaps → SSE reconnect;
     or `Application::OnIncomingJson` understands the ACP envelope behind a
     compile-time flag. Prefer the adapter so shared semantics stay in
     `Protocol` (AGENTS.md rule, RFC-014 §9.1 Q3).
   - `POST /v1/events` carries the closed `cancel`/`permission_response`/
     `ping` set; `listen`/`abort`/`wake_word_detected` stay local because the
     worker owns VAD and the device wake word gates `OpenAudioChannel()` only.
   - MCP: no Chirpy equivalent. Drop `mcp`/`aec`/`glyph_push`/`notify` from
     the OTA capability advertisement for this build (RFC-014 §4.3), or
     implement them locally. Do not fake a responder on the Chirpy wire.
4. **Config chain**
   - Add `CONFIG_CDP_SERVER_URL` (or `CONFIG_CHIRPY_SERVER_URL`) plus optional
     `CONFIG_CHIRPY_AUTH_URL` / gateway base URL in `main/Kconfig.projbuild`;
     add `protocols/cdp_protocol.cc` (and the event adapter) to `SOURCES` in
     `main/CMakeLists.txt` guarded by the Kconfig choice; add a `cdp` section
     to the OTA config parser in `main/ota.cc` if provisioning stays
     OTA-driven; extend `Application::InitializeProtocol()` with the new branch.
   - Keep `DECLARE_BOARD` and board pins untouched; gate on PSRAM-capable
     targets (`esp32s3`/`p4`) via Kconfig/component rules. This is a new
     build configuration, not a new board/variant family (board identity
     affects OTA compatibility).
5. **Validation**
   - Host tests: `python3 -m unittest discover -s scripts/tests -v`.
   - Build representative variants (CDP on/off), then smoke-test: token mint,
     descriptor parsing, `/rtc` join, mic publish, agent-track playback,
     `Event` rendering, barge-in, SSE reconnect/`Last-Event-ID` replay,
     JWT vs media-token refresh, leave, reconnect/token refresh, no-PSRAM
     SRAM headroom. Report that a successful build is not hardware validation.

**Cost:** high (WebRTC stack, protobuf, ICE/SRTP, credential exchange, new
provisioning). **Payoff:** matches Chirpy's architecture, keeps Chirpy
server/worker unchanged, and preserves the "devices never get server secrets"
invariant.

### Option B: Chirpy-side XiaoZhi protocol gateway (device changes minimal)

Build a new service (or a `chirpy-server` adapter module) that speaks the
existing XiaoZhi WS protocol and bridges to Chirpy:

- Terminate `hello`/`listen`/binary Opus, call `POST /v1/token` on the
  device's behalf, and run a *headless LiveKit participant* that publishes
  the device's Opus into the room and subscribes to the agent track;
  translate `/v1/events` `Event`s (`agent_message_chunk`/`prompt_response`)
  back into `tts: start/stop`, `sentence_start`, `stt`, `llm`.
- Provide a XiaoZhi-compatible OTA response (`websocket.url/token`) and
  activation endpoint so `main/ota.cc` needs no change; `websocket.token`
  becomes the gateway-issued downstream JWT (or an opaque device credential
  the gateway exchanges for one — RFC-002 §5.2 forbids a static bearer, so
  this is a deliberate new credential boundary that must be spec'd).
- Device-side work is then only configuration (URL/token) and optionally
  frame-duration alignment; `WebsocketProtocol` stays as-is.

**Cost:** high on the server side (a media bridge with 16→48 kHz Opus
transcoding and 20/60 ms repacketization), near-zero on firmware. **Risk:**
duplicates the worker's VAD/STT/TTS pipeline, adds a hop of latency, and
violates Chirpy's "media ≠ business / protocol clarity" constraints unless
explicitly designed as a legacy-device adapter. RFC-014 §2.2 explicitly
excludes XiaoZhi-shaped JSON on the Chirpy wire.

### Option C: control-only integration (smallest, not a voice path)

Use `POST /v1/runs` + `GET /v1/runs/{id}/events` for text-only device
features (notifications, display messages, MCP-like tool results) while
leaving the voice session on the current XiaoZhi server. `CreateRunBody`
requires `request_id`; SSE frames are the same `Event` envelope. Attachments
are rejected (`ATTACHMENT_UNSUPPORTED`). This is useful as a first integration
step but does not adapt the voice architecture.

## 5. Concrete change checklist (Option A, firmware side)

The ordered, file-level steps are this §5 checklist (protocol/media plane) and
the platform-adaptation draft's §4 (10 identity-plane increments, on top of this
baseline). Summary:

| # | File | Change |
|---|---|---|
| 1 | `main/protocols/cdp_protocol.{h,cc}` (new) | `Protocol` impl: credential preparation, `POST /v1/token` + descriptor parse, `/rtc` join, RTP↔`AudioStreamPacket` (60→20 ms repacketization), `/v1/events` SSE + closed control frames, JWT/media-token refresh, leave, error mapping, `IsTimeout`/`CloseAudioChannel` semantics |
| 2 | `main/protocols/cdp_event_adapter.{h,cc}` (new) | `Event` → existing `tts`/`stt`/`alert` JSON shapes; `seq` gap → `Last-Event-ID` reconnect |
| 3 | `main/CMakeLists.txt` | append new sources under Kconfig guard |
| 4 | `main/Kconfig.projbuild` | `choice` for protocol backend + `CONFIG_CDP_SERVER_URL`/`CONFIG_CHIRPY_AUTH_URL`/gateway base URL, PSRAM/target `depends on` |
| 5 | `main/application.cc` | third branch in `InitializeProtocol()`; optional `Event` envelope handling in `OnIncomingJson` behind the same flag |
| 6 | `main/ota.cc` | optional `cdp` config section / activation 200 credential delivery; capability advertisement must not claim `mcp`/`aec`/`glyph_push`/`notify` |
| 7 | `main/protocols/protocol.h/.cc` | only if shared semantics change (e.g. `AddCdpClientCapabilities()`); keep both existing transports working |
| 8 | `main/idf_component.yml` | LiveKit/esp32 client or protobuf/DTLS dependencies, target-gated |
| 9 | `docs/ota.md`, `docs/websocket.md`, `docs/mqtt-udp.md`, new `docs/cdp-v1.md`, this document | document the third transport, the credential chain and the closed capability set |
| 10 | `scripts/tests/` | host tests for descriptor parse, credential parse (no token logging), capability closed set, refresh skew, `Event`→JSON mapping, 60→20 ms repacketization boundaries |

Chirpy-side changes for Option A: none to the core API (RFC-014 §7, RFC-015
§9); the platform-side work is registered in RFC-015 §10 (gateway segment and
entitlement registration, `DeviceAKSK` AuthProvider contract, CON-004
activation generalization, workspace claims). For Option B: a new adapter
service plus an RFC in `.platonic/specs/` (chirpy's AGENTS.md requires the
`platonic-coding` lifecycle for development work there).

## 6. Key risks / decisions to settle first

1. **Is a LiveKit ESP32 client acceptable on the target chips?** No-PSRAM
   boards (10–20 KB free SRAM) almost certainly cannot host WebRTC. RFC-014
   §9.1 Q2 is still open; the platform-adaptation draft settles "new build
   configuration, not a new board/variant family", but SRAM headroom still
   needs measurement on S3/P4.
2. **Where does the downstream JWT come from?** RFC-015 closes RFC-014 §9.1
   Q1: platform AKSK → `/v1/auth` → gateway credential-exchange re-sign;
   OTA/activation is only a delivery channel. The firmware hard prerequisite
   is RFC-015 §10 #4 (documented `DeviceAKSK` AuthProvider / AKSK→token
   contract) and #5 (gateway segment registration).
3. **Who owns VAD/turn-taking?** Chirpy's worker does VAD; xiaozhi's device
   does wake word + `listen` state. `capabilities.wake_word_gate` makes the
   device wake word a session-start gate only — avoid double gating.
4. **What happens to MCP, glyph push, notify and OTA activation?** These are
   device-visible features excluded from CDP v1 (§2.2/§4.3); decide drop vs
   local implementation before writing code, and never claim them in the OTA
   advertisement.
5. **Frame duration**: 60 ms device vs 20 ms worker/48 kHz RTP clock. Decide
   repacketize in the new protocol (low blast radius, RFC-014 §5.5) vs change
   `OPUS_FRAME_DURATION_MS` globally (explicitly out of scope in RFC-014 §2.2).
6. **Event→JSON mapping location**: thin `cdp_event_adapter` vs
   `Application::OnIncomingJson` behind a compile-time flag (RFC-014 §9.1 Q3);
   shared semantics must stay in `Protocol`.
7. **Device proof / activation**: whether the platform accepts the existing
   `HMAC-SHA256(eFuse HMAC_KEY0)` proof as CON-004 attestation, or an ECDSA
   key is required (platform-adaptation draft D-E — the largest unresolved
   item); do not claim Device Proof compliance until settled.
