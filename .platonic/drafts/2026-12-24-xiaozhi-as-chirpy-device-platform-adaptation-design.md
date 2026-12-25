# XiaoZhi Device 作为 Chirpy Device 的适配方案讨论 —— 平台身份链对齐

- Date: 2026-12-24
- Status: **Design Draft / 讨论产物**（BRAINSTORM 讨论结论，**不是 RFC、不是实现指南、不改代码**）
- Scope: `xiaozhi-esp32` 固件作为 **Chirpy Device**（CDP v1 消费者 + MiraCloud 平台设备 principal）的适配方案；Chirpy 服务端与 MiraCloud 平台不在本仓改动范围。
- 依据：
  - `../chirpy/.platonic/specs/RFC-015-chirpy-device-identity-account-binding.md`（Chirpy Device Authentication & Account Binding v2 设计草案 `.platonic/drafts/design.md` 已按 Draft Retirement Gate 退役，provenance 重指向本 RFC）
  - `../chirpy/.platonic/specs/RFC-014-chirpy-device-protocol-v1.md`（CDP v1；§9.1 Q1 已由 RFC-015 关闭）、`RFC-002-chirpy-core-interaction.md`（§5.2 单一凭据、§5.4 身份派生、§9.2 claims）
  - `../miracloud/.platonic/specs/gateway/RFC-GW-004-mirasoth-unified-identity-and-api.md`（§7.2 AuthProvider、§7.3 downstream claims、§8.3 段注册表）、`identity/RFC-IDN-001-airway-identity-service.md`（AKSK→JWT、rotate/revoke 级联）、`console/RFC-CON-004-account-device-ownership.md`（pairing intent、device_bindings、attestation）
  - 本仓 `docs/chirpy-adaptation.md`（analysis-only，Option A；已按 CDP v1 / RFC-015 更新，§5 是协议/媒体面文件级步骤的现存基线）
  - **退役记录**：本仓 `.platonic/drafts/2026-12-24-xiaozhi-cdp-v1-activation-jwt-adaptation-design.md`（「Activation 换发 JWT」草案）已按 Draft Retirement Gate 移除；其协议/媒体面内容由 RFC-014 §5.5 与 `docs/chirpy-adaptation.md` §5 承载，身份面裁决落在 RFC-015 与本文件。下文「已退役草案」仅指该草案的历史裁决记录，不再是可引用来源。
  - 代码锚点：`main/ota.{h,cc}`、`main/protocols/protocol.{h,cc}`、`main/application.cc`、`main/settings.h`、`main/Kconfig.projbuild`、`main/CMakeLists.txt`、`docs/ota.md`、`AGENTS.md`

**术语对齐**：Chirpy v2/RFC-015 的「Chirpy Device」= 平台侧 `principal_type = device` 的 principal；「XiaoZhi 作为 CDP v1 消费者」= 协议/媒体面适配（RFC-014 §5.5 + `docs/chirpy-adaptation.md` §5）。两者是**同一台设备的两个面**：身份面（AKSK→JWT→gateway 重签）与会话面（`POST /v1/token` → descriptor → LiveKit `/rtc` + `/v1/events`）。本讨论把这两个面拼成一条完整链路，并给出对已退役「Activation 换发 JWT」草案的裁决差异。

---

## 1. 结论先行

**可以适配，且方向已由 Chirpy 侧锁定**：XiaoZhi 固件应成为 MiraCloud 平台上的一个 `device` principal，用**平台签发的 per-device AKSK** 经 `miracloud-identity /v1/auth` 换 platform token，再由 `miracloud-gateway` 的 `/v1/chirpy` 段重签出 `typ: downstream` 的 RS256 JWT，交给 `chirpyd` 的 `require_auth`；随后按 RFC-014 的 CDP v1 走 `POST /v1/token` → `LiveSessionDescriptor` → LiveKit `/rtc` + `/v1/events`。

**对已退役草案的关键修正**：已退役的「Activation 换发 JWT」草案（`POST <ota_url>/activate` 200 响应新增 `cdp.token`，落 `Settings("cdp")`）在 RFC-015 关闭 §9.1 Q1 之后**不再是凭据来源本身**，而只能作为「AKSK 交付/激活通道」的一个消费端实现。RFC-014 §9.1 Q1 的关闭文本明确写道：downstream JWT 的设备侧来源是 **platform AKSK→token exchange + gateway 重签**，「The XiaoZhi-side "Activation 换发 JWT" OTA flow is one consumer of that platform contract」——即 OTA/activation 是**凭据投递通道**，不是铸币点；设备不得自行把 activation 响应当作身份体系。

因此适配方案的讨论结论是「**平台身份链 + 既有 CDP v1 消费者设计 + 凭据投递层收敛**」三件事：

| 面 | 结论 | 归属 |
|---|---|---|
| 身份/凭据 | per-device AKSK（受限 `activation` → 绑定后完整 scope）→ `/v1/auth` → gateway 重签 downstream JWT | MiraCloud（跨仓依赖，RFC-015 §10） |
| 凭据投递/激活 | 复用 XiaoZhi 现有 activation 链路（`Ota::Activate()` + HMAC 证明）作为**AKSK 交付与激活会话**通道；downstream JWT 由设备自行向平台换取，或由 activation 服务代换后下发（见 §3 裁决 D-A） | xiaozhi 固件 + 平台侧契约 |
| 协议/媒体 | 既有 CDP v1 草案的 `CdpProtocol`（第三个 `Protocol` 实现）**全部保留**，无需重新设计 | xiaozhi 固件 |
| 归属语义 | `sub = device_user_id`（device principal），`workspace_id` 由 gateway claims 携带；设备不感知 workspace，不建影子表 | Chirpy（RFC-015 §8）/ 平台 |

---

## 2. 完整身份链路（把两份设计拼起来）

```text
[产线] eFuse Serial-Number + HMAC key-0  ── 平台 mint per-device 受限 AKSK(scope=activation)
                                              │  写入设备安全存储（NVS/Keystore 等价物）
                                              ▼
XiaoZhi Device
  │ ① AKSK→platform token: POST https://api.mirasoth.com/v1/auth (DeviceAKSK AuthProvider)
  │    body/头含 access_key + 签名；返回 RS256 platform token (JWKS)
  ▼
miracloud-gateway  /v1/chirpy/*  (segment↔audience + entitlement + rate limit)
  │ ② credential exchange（永远重签，不透明转发）
  │    downstream JWT: RS256, typ=downstream, sub=device_user_id(principal_id),
  │    principal_type=device, account_id, workspace_id(跨仓扩展项),
  │    aud=CHIRPY_GATEWAY_AUDIENCE, exp 必需
  ▼
chirpyd  require_auth + chirpy-identity::DownstreamVerifier（零改动）
  │ ③ CDP v1: POST /v1/token (Bearer downstream JWT, capabilities 闭集, 不传 identity)
  │    → LiveSessionDescriptor(session_id, media.*, control.*, expires_at, capabilities)
  ▼
LiveKit /rtc?protocol=19 (Bearer media.token, Opus RTP 20 ms @48 kHz clock)
  + GET /v1/events (SSE Event, Last-Event-ID) → cdp_event_adapter → Application::OnIncomingJson
  + POST /v1/events (cancel | permission_response | ping)
```

链路与 RFC-015 §4 的图逐段一致；本仓新增的是「① 之前」与「② 之后」的固件落地细节：AKSK 存哪、platform token 存哪、downstream JWT 存哪、三类凭据如何刷新与失效。

### 2.1 凭据分层（修订已退役草案 §2.1）

| 层 | 凭据 | 签发者 | 存放 | 生命周期 | 用途 |
|---|---|---|---|---|---|
| 设备证明 | eFuse `Serial-Number` + `esp_hmac_calculate(HMAC_KEY0, challenge)` | 产线预置 | eFuse（不可导出） | 永久 | `GetActivationPayload()` 现有 v2 证明体；CON-004 attestation 的设备侧对应物 |
| **受限 AKSK** | `access_key` + `secret_key`，scope 仅 `activation` | 平台（工厂预置） | 安全存储（新 `aksk` 命名空间或 eFuse 派生加密，见 D-C） | 出厂 → 绑定 commit 时 revoke + 级联吊销 JTI | 创建/轮询 ActivationSession；换受限 platform token |
| **完整 scope AKSK** | 绑定时 mint 的新 AKSK + 新 `device_user_id` | 平台（CON-004 §6.2 step 5） | 同上，覆盖写入 | 绑定 → revoke/rotate | 换发业务 platform token |
| platform token | RS256 + JWKS，`/v1/auth` 返回 | `miracloud-identity` | RAM（不落 NVS，见 D-B） | 短时 | 调 `miracloud-gateway /v1/chirpy/*` |
| **downstream JWT** | RS256，`typ: downstream`，`sub`/`account_id`/`principal_type`/`workspace_id`/`aud`/`exp` | `miracloud-gateway`（唯一重签点） | RAM 优先，NVS 可选（见 D-B） | 短时，按 `exp` 换发 | `POST /v1/token`、refresh/leave、`GET|POST /v1/events` 的 `Authorization: Bearer` |
| session handle | `session_id`（live-session） | Chirpy `create_session` | RAM | 一次 live session | `/v1/events`、refresh、leave 的作用域 |
| room JWT | HS256 `media.token`，`VideoGrant::device` | Chirpy `mint_token`（唯一铸币点） | RAM | 到 descriptor `expires_at` | LiveKit `/rtc` |

**不变量（在已退役草案基础上补充）**：
- 设备**永不**把 AKSK / platform token 发给 `chirpyd` 或 LiveKit；**永不**把 downstream JWT 发给 LiveKit；**永不**把 `media.token` 发给 `/v1/*`。四类凭据受众互不重叠，混淆即泄露。
- `DownstreamVerifier` 零改动（RFC-015 §4 规则 1）；设备侧**不做** JWKS/RS256 验签，只做不透明 bearer 转发（RFC-014 §2.2 非目标）。
- 身份派生仍为 RFC-002 §5.4 `principal = claims.sub else claims.account_id`；对设备而言 `sub` = 绑定后的 `device_user_id`。因此 `POST /v1/token` 请求体**不要**自带 `identity`（自带且不匹配 → 403）。
- **Device Identity ≠ User Identity**：设备发起的 runs/conversations owner = device principal，挂 `workspace_id` 指定的 workspace（RFC-015 §5/§8.3）；设备不感知 workspace，不建本地 device→account 影子表。
- 静态 `websocket.token` 在 CDP v1 构建中不读取、不下发、不回退（RFC-002 §5.2；已退役草案的分阶段废弃策略不变）。

### 2.2 与已退役草案的逐项差异表

| 已退役草案条目 | 平台身份链下的裁决 | 影响 |
|---|---|---|
| §2.2 activation 200 新增 `cdp.token` = downstream JWT，「换发点唯一」 | **降级为可选投递通道**：JWT 的铸币点是 gateway；activation 200 若携带 JWT，只能是平台代换后的结果，不能自造身份体系 | `Ota::Activate()` 解析目标从「JWT」改为「AKSK / JWT 二选一」，见 §3 |
| §2.3 NVS 命名空间 `cdp`（`token`/`expires_at`/`refresh_url`/`server_url`） | **保留**，但 `token` 语义改为「downstream JWT（可由设备自行换取）」；新增 `aksk` 命名空间存 AKSK；`refresh_url` 语义改为 `/v1/auth` 或平台换发端点（**不是** `/v1/token/refresh`） | `settings.h` 仍无需改动；键名一次定稿 |
| §2.4 A 级刷新 = `cdp.refresh_url` 或重新 activation | **改为 AKSK→platform token→gateway 重签**：受限 AKSK 期间只能换受限 token；绑定后完整 AKSK 换业务 token；无 refresh_url 时重新走 `/v1/auth`，而非重新展示激活码 | `CdpProtocol::ProcessPending()` 的刷新逻辑增加一层，仍复用 `MAIN_EVENT_PROTOCOL_PENDING` |
| §2.5 401 → `EraseKey("cdp.token")` → 重新 activation | **分层失效**：401 先重换 downstream JWT（AKSK 仍有效）；AKSK 被 revoke/级联 → 才回到激活/绑定流程 | 错误映射表扩展（§5） |
| §3.2 `Ota::SetupHttp()` 身份头不改、`/activate` 不加 `Authorization` | **保留**：activation 用设备证明，不是用旧 JWT 自证；新增的 `/v1/auth` 调用用 AKSK 签名，与 OTA 身份头互不干扰 | 两个 HTTP 客户端路径分离 |
| §4.1 `CdpProtocol` 全序列、§4.2 `Application` 最小改动、§4.3 CMake、§4.4 能力闭集、§5 Kconfig、§6 文件级步骤 1–13 | **全部保留**（协议/媒体面与身份面解耦）；仅凭据获取段需按本讨论 §3 调整 | 协议面实施基线现为 `docs/chirpy-adaptation.md` §5 + RFC-014 §5.5 |

---

## 3. 凭据投递与激活：三个候选与裁决

RFC-015 §6 裁决了「工厂预置受限 AKSK」并给出设备发起方向：设备用受限 AKSK 换受限 token → 创建 `ActivationSession` → 展示/播报 token → 用户浏览器输入 → Device Proof（出厂 attestation key 签规范化 challenge）→ commit 时 revoke 受限 AKSK + mint 完整 AKSK + 写 active binding + 自动分配 workspace。XiaoZhi 现有 `Ota::CheckVersion()`/`Ota::Activate()` 链路（activation.challenge、202 pending 轮询、`kDeviceStateActivating` + `ShowActivationCode()`）**天然就是这套 ActivationSession 的设备侧原型**，但缺三样：AKSK 存储、`/v1/auth` 换发、Device Proof 的 attestation 签名。

### 3.1 候选

| 方案 | 做法 | 评价 |
|---|---|---|
| **A. 设备自行换发（推荐）** | 固件持 AKSK；`POST /v1/auth` 换 platform token；gateway 重签出 downstream JWT；activation 只负责 AKSK 交付/绑定状态与短码通道 | 与 RFC-015 §4 链路逐段一致；凭据轮换/吊销语义全部落在平台；OTA 服务不再是身份体系的一部分；固件需新增 AKSK 存储 + 一次 HTTP 换发 |
| B. activation 服务代换 | 沿用已退役草案：`Ota::Activate()` 200 返回 `cdp.token`（gateway 已重签的 downstream JWT），固件只落 `Settings("cdp")` | 固件改动最小；但 activation 服务必须持有/代理 AKSK 或平台会话，等于把身份面耦合进 OTA 服务；rotate/revoke 时设备无 AKSK 可自救，只能重新激活 |
| C. 混合（过渡） | 阶段 1 用 B 打通 CDP v1 最小闭环；阶段 2 切到 A，把 `cdp.token` 降级为可选加速路径 | 允许 RFC-015 Phase 1 先验收；但需明确「B 是过渡而非终态」，且不得让静态 bearer 借 B 复活 |

### 3.2 裁决与理由

**终态选 A，允许 C 作为过渡路线**（与 RFC-015 Roadmap Phase 1/2 对齐）：

1. RFC-014 §9.1 Q1 的关闭文本把 XiaoZhi 的 activation 换发定位为「one consumer of that platform contract」，不是铸币点；选 A 才不产生「第二套设备身份体系」这个 RFC-015 §1.1 明确要避免的最坏结局。
2. AKSK 生命周期（rotate/revoke/JTI 级联，RFC-IDN-001 §10.4；CON-004 §6.2 step 5）是平台既有能力；设备持 AKSK 才能复用「绑定 commit 时 revoke 受限 AKSK → mint 完整 AKSK」的凭证升级语义。B 把 AKSK 藏在服务端，设备端无法参与 rotate，解绑/transfer 后只能靠重新激活。
3. 受限 AKSK scope 仅 `activation`（RFC-015 §6.2/§9）：未绑定设备调业务端点天然 403，这与 CDP v1 的 fail-closed 一致；A 不引入任何新限流/吊销机制。
4. 设备侧代价可控：`Settings` 已有 `GetString/SetString/GetInt/SetInt/EraseKey/EraseAll`，新增命名空间零改动；`Board::GetInstance().GetNetworkInterface()->CreateHttp()` 已有；`esp_hmac_calculate` 已用于现有证明体。

### 3.3 通道映射（RFC-015 §7 四通道 × XiaoZhi 硬件能力）

| Channel | 设备能力 | XiaoZhi 现状 | 适配动作 |
|---|---|---|---|
| Dynamic QR | 屏幕 | 多数板有 LCD/OLED（`main/display/`） | `ShowActivationCode()` 已有激活码展示路径，可扩展为 URL token 渲染；URL token ≥256-bit 随机熵，QR 不含任何凭证 |
| Web 手输短码 | 任意可暴露 code 的通道 | 现有 `activation.code` + 屏显 | **零改动**，直接复用 |
| Voice TTS 播报 | 音频输出 | `Application::ShowActivationCode()` 用 `Lang::Sounds::OGG_0..9` 逐位播报数字激活码（`application.cc:825-846`） | 短码改 Crockford Base32（如 `7KPX-92MF`）需扩展字母音或改用纯数字短码（见 D-H）；**无屏无相机 pendant 的关键通道** |
| Display 短码 | 屏幕 | 同上 | 复用 `ShowActivationCode()` |

**约束（RFC-015 §7.2/§7.3）**：同一设备同一时间至多一个有效 ActivationSession，多通道共享同一 session 与授权状态，任一通道完成即全部失效；URL token/短码 TTL 2–5 min，Device Challenge 30–60 s，session 总生命周期 ≤3 min（可刷新但旧 token 立即失效）；短码配严格尝试限制与账号/IP 维度限流；**挑战下发不需要 MQTT/长连接**——激活窗口内设备轮询受限端点即可，这与现有 `Ota::Activate()` 的 202 轮询循环同构，也支持了 RFC-015 §1.1「不需要 MQTT Device Gateway」的判断。

**Device Proof 的固件缺口**：CON-004 §6.2 要求 `hardware_id`、`device_pubkey`、`attestation`、`challenge_signature`（Keystore ECDSA 等，算法由设备能力决定）。XiaoZhi 现有证明是 `HMAC-SHA256(challenge, eFuse HMAC_KEY0)`，**不是非对称 attestation**。因此需要跨仓确认：平台是否接受 HMAC 证明作为 Chirpy 形态的 attestation（RFC-015 §5.3 写「算法由设备能力决定」），或固件需引入 eFuse/安全元件中的 ECDSA 密钥。**这是本适配方案最大的未决项（D-E）**，不能静默猜测；在确认前不得声称已满足 CON-004 attestation。

---

## 4. 固件侧改动面（在 `docs/chirpy-adaptation.md` §5 之上的增量）

`docs/chirpy-adaptation.md` §5 的文件级步骤（协议/媒体面基线，源自已退役草案 §6 的 13 步）之上，以下是**身份面增量**，按依赖顺序：

| # | 文件 | 增量改动 | 依赖 |
|---|---|---|---|
| I-1 | `main/Kconfig.projbuild` | 新增 `CONFIG_CHIRPY_AUTH_URL`（默认 `https://api.mirasoth.com/v1/auth`）、`CONFIG_CHIRPY_GATEWAY_BASE_URL`（`/v1/chirpy` 段基址）、`CONFIG_CDP_SERVER_URL` 保留；`CDP_PROTOCOL` 的 target/PSRAM 门控不变 | 无 |
| I-2 | `main/settings.h/.cc` | **无需改动**；新增 `aksk` 命名空间（`access_key`/`secret_key`/`scope`/`device_user_id`），`cdp` 命名空间沿用（`token`/`expires_at`/`server_url`），键名一次定稿避免迁移 | AGENTS.md「NVS keys 是持久 API」 |
| I-3 | `main/ota.h/.cc` | `CheckVersion()` 保留 `activation`/`mqtt`/`websocket` 解析，新增可选 `cdp` 段（仅 `server_url`/能力白名单，**不落 token**）；`Activate()` 200 解析目标改为「AKSK 交付 / 可选 JWT」（方案 A 下主要是 AKSK + 绑定状态），**不打印任何密钥/token**；`GetActivationPayload()` 现有 HMAC 证明体不改（D-E 决定后可能扩展 attestation 字段） | I-2 |
| I-4 | `main/protocols/protocol.h/.cc` | **不改接口**；`AddCdpClientCapabilities()` 仍按 RFC-014 §4.3 与 `docs/chirpy-adaptation.md` 收敛 OTA `protocol.features` 闭集（不声称 `mcp`/`aec`/`glyph_push`/`notify`） | 无 |
| I-5 | `main/protocols/cdp_protocol.{h,cc}`（协议面基线新文件） | 在 `OpenAudioChannel()` 步骤 1 之前插入凭据准备：`aksk` → `POST /v1/auth`（AKSK 签名）→ platform token → `POST <gateway>/v1/chirpy/*`（或由 gateway 路由自动重签）→ downstream JWT；`ProcessPending()` 的 A 级刷新改为「重换 platform/downstream token」；`POST /v1/token` 请求体不传 `identity`；其余 descriptor 解析、`/rtc` join、60→20 ms 重打包、SSE `Event`、leave、错误映射**全部沿用 `docs/chirpy-adaptation.md` §5 基线** | I-1..I-4 |
| I-6 | `main/protocols/cdp_event_adapter.{h,cc}`（协议面基线新文件） | 不变：`Event` → 既有 `tts`/`stt`/`alert` JSON 形状；`seq` 缺口 → `Last-Event-ID` 重连 | I-5 |
| I-7 | `main/application.cc` | `InitializeProtocol()` 的 `#if CONFIG_CDP_PROTOCOL` 分支不变；`CheckNewVersion()` 轮询结构不变；若 A 级刷新需重新展示激活码，复用 `kDeviceStateActivating` + `Schedule()` | I-5 |
| I-8 | `main/CMakeLists.txt` / `main/idf_component.yml` | 协议面基线的条件源与组件依赖不变；AKSK 签名若需额外组件（mbedTLS 已在 IDF 内），按 `MAIN_PRIV_REQUIRES_EXTRA` 现有模式追加 | I-5 |
| I-9 | `docs/ota.md` / `docs/ota_zh.md` / 新增 `docs/cdp-v1.md` | activation 200 的 `aksk`/可选 `cdp` 对象、四通道短码/URL token、`websocket.token` legacy 标注、CDP 能力闭集、凭据分层与刷新 | I-1..I-5 |
| I-10 | `scripts/tests/` | 新增 host 测试：AKSK 命名空间读写与不落日志、`/v1/auth` 响应解析、descriptor 解析、能力闭集、刷新 skew、`Event`→JSON 映射、60→20 ms 重打包边界；沿用 `test_protocol_capabilities.py` / `test_ota_url.py` 的源码切片编译手法 | I-1..I-6 |

**不改动**（与协议面基线一致）：`main/device_state_machine.*`、`main/device_state.h`、`main/audio/*`、`main/boards/**`（含 `DECLARE_BOARD`、`config.h`、引脚）、`main/mcp_server.*`、`scripts/build.py`、`config.json`、`main/assets/lang_config.h`、`sdkconfig*`、生成/托管目录。

### 4.1 配置链与板身份（AGENTS.md 硬约束）

CDP v1 + 平台身份链是**传输/凭据选择，不是新板型**：`config.json` 板型条目、`DECLARE_BOARD`、板级 `config.h`、flash/partition 设置、`scripts/build.py --list-boards`/`--name` 语义全部不变。新增的只是 Kconfig choice/条件源（`docs/chirpy-adaptation.md` §5 第 4 项已定义）。这也回答了 RFC-014 §9.1 Q2 与已退役草案 D-7：**按「新构建配置」而非「新板型/变体族」推进**，避免触碰 board identity 影响 OTA 兼容性。

### 4.2 SRAM / 目标门控

LiveKit ESP32 client（WebRTC + DTLS/SRTP + ICE + protobuf）需 PSRAM-capable targets；`docs/chirpy-adaptation.md` §5 的 `depends on (IDF_TARGET_ESP32S3 || IDF_TARGET_ESP32P4) && SPIRAM` 保留。身份面新增的 AKSK 签名与两次 HTTP 换发**不新增任务、不新增无界队列、不增加 baseline 大堆分配**：复用 `CreateHttp()`、`ProcessPending()` 事件位与 `Settings` 的 dirty-commit；no-PSRAM 板（10–20 KB 空闲 SRAM）在构建期即被 choice 排除。AGENTS.md「respect the tight SRAM budget」得到满足，但仍需实测 S3/P4 代表性变体的 SRAM headroom（RFC-014 §9.1 Q2 未关闭）。

---

## 5. 错误映射（扩展协议面基线）

| 现象 | 处理 | 侧 |
|---|---|---|
| `/v1/auth` 401（AKSK 无效/被 revoke/级联吊销） | 清 `aksk.*` 与 `cdp.token` → `SetError()` → 重新 activation/绑定（`kDeviceStateActivating`）；**不**回退静态 token | 固件/平台 |
| `/v1/auth` 403（受限 AKSK scope 仅 `activation`，越权调业务面） | 视为未绑定状态，继续 ActivationSession 轮询；不猜测身份 | 平台 |
| gateway 403 `INVALID_AUDIENCE` / `PRODUCT_NOT_ENTITLED` | 不重试换发，告警（segment/entitlement 注册问题，属 RFC-015 §10 依赖 #5） | 平台 |
| `POST /v1/token` 401（downstream JWT 坏/过期） | 先重走 AKSK→platform token→gateway 重签一次；仍 401 才清 `cdp.token` 并回到激活流程 | 固件 |
| `POST /v1/token` 403（identity mismatch / 别人的 session） | 不可重试：检查请求体是否误带 `identity`（RFC-002 §5.4）；重新 `POST /v1/token` | 固件/Chirpy |
| `400 UNSUPPORTED_CAPABILITY` / `UNSUPPORTED_CONTROL_FRAME` | 构建期错误：收敛能力集与控制帧集，不静默忽略 | 固件 |
| `503 LIVEKIT_NOT_CONFIGURED` / `500 LIVEKIT_TOKEN_FAILED` | 传输层错误，走 `OnNetworkError` → `MAIN_EVENT_ERROR`；JWT 保持有效 | Chirpy |
| `404 EVENT_SESSION_UNKNOWN` / seq 缺口 / `EVENT_QUEUE_OVERFLOW` | SSE 重连用 `Last-Event-ID`（或 `?since=`）回放；data-channel mirror 只作 best-effort | 固件/Chirpy |
| 激活 token 错误/过期/已消费 | 400 + 严格限流（账号/IP 维度）、一次性消费 | 平台 |
| Device Proof 失败（attestation/challenge 签名） | 不 commit binding，session 转 `rejected`；设备重新展示/播报短码 | 平台/固件 |
| 解绑 / 恢复出厂 | `Settings("aksk", true).EraseAll()` + `Settings("cdp", true).EraseAll()`；不改变 `wifi.ota_url` | 固件 |

---

## 6. 跨仓依赖与 Phase 对齐

本仓**不实现**任何身份/激活/所有权服务端逻辑（RFC-015 §1.2 非目标同理适用于固件仓）。以下是 RFC-015 §10 依赖清单中与 XiaoZhi 直接相关的项，按 Phase 对齐：

| RFC-015 Phase | 平台侧依赖 | 固件侧可交付 |
|---|---|---|
| Phase 1（平台接入最小闭环） | gateway 段/audience/entitlement 注册（#5）；`DeviceAKSK` AuthProvider 对外契约文档化（#4：AKSK→token 端点、claims、级联语义） | I-1..I-10 中的凭据准备与 CDP v1 消费者；验收：AKSK 换发的 downstream JWT 通过现有 auth gate 完成一次 CDP v1 会话，资源正确挂 workspace |
| Phase 2（激活泛化） | 工厂预置受限 AKSK + 设备发起方向（#2）；四通道 ActivationSession（#3）；绑定 commit 全链（revoke 级联 + workspace 自动分配） | 四通道映射（§3.3）、Device Proof 固件侧（D-E）；验收：无屏 pendant 开机 → 语音播报短码 → 用户浏览器输入 → 绑定完成 → 设备以完整 scope AKSK 正常使用 |
| Phase 3（收尾） | workspace 上下文 claims 全量下发（#1） | 用户侧「我的设备与会话」视图不属于固件；架构文档更新 |

**固件侧的硬前置**：#4（AKSK→token 端点契约文档化）必须先落地，否则 `/v1/auth` 的请求/响应形状无法确定；#5 决定 `CONFIG_CHIRPY_GATEWAY_BASE_URL` 的实际取值。两者都是 RFC-015 §10 已登记的跨仓待办，本讨论不新增平台侧工作项。

---

## 7. 待决项（不静默猜测）

| # | 待决项 | 建议 | 影响面 |
|---|---|---|---|
| D-A | 凭据投递终态选 A / 过渡选 C（§3.2） | 终态 A，允许 C 过渡；B 不得作为终态 | `Ota::Activate()` 解析目标 |
| D-B | platform token / downstream JWT 是否落 NVS | 建议仅 RAM（短时、可重换），`cdp` 命名空间只存 `server_url`/可选 `expires_at`；避免 NVS 写放大与过期凭据复活 | `Settings` 键定义、刷新逻辑 |
| D-C | AKSK 的安全存储形态 | 建议独立 `aksk` 命名空间 + 设备侧加密（eFuse/HMAC 派生密钥），不落日志；CON-004 要求 Keystore-backed 加密（§6.2 step 6），ESP32 等价物需实测 | 产线预置流程、解绑语义 |
| D-D | `expires_at` 数值化（沿用已退役草案 D-3） | Unix 秒整数（`Settings::GetInt`）；descriptor 的 RFC3339 `expires_at` 由 `CdpProtocol` 单独解析 | 刷新 skew |
| **D-E** | **Device Proof：平台是否接受 HMAC-SHA256(eFuse key-0) 作为 Chirpy 形态 attestation，或需 ECDSA 密钥** | 需与 CON-004 泛化提案一并确认；RFC-015 §5.3 说「算法由设备能力决定」，但未点名 HMAC | **最大未决项**；决定产线密钥注入与 `GetActivationPayload()` 是否扩展 |
| D-F | 已退役草案 D-1..D-7 中仍开放项 | D-1 最小结构校验、D-2 `cdp.refresh_url` 语义改 `/v1/auth`、D-4 网关侧 JWT TTL、D-5 adapter 位置（推荐独立 adapter）、D-6 LiveKit ESP32 client 选型与 SRAM 实测、D-7 已由 §4.1 裁决（新构建配置） | 实施细节 |
| D-G | RFC-014 §9.1 Q2（LiveKit ESP32 client 可行性）与 Q5（session-store 表示） | 属 Chirpy/平台侧；固件侧只需 PSRAM 门控 + SRAM headroom 实测 | 验证矩阵 |
| D-H | voice TTS 短码的字符集 | `ShowActivationCode()` 只有 `OGG_0..9` 数字音；Crockford Base32 含字母。要么平台为 Chirpy 形态下发纯数字短码（保持 2–5 min TTL + 限流 + 一次性），要么固件新增字母音资产（触碰 assets/partition，需评估） | 四通道映射、UI/assets 验证 |

---

## 8. 验证矩阵（AGENTS.md Validation）

- **Host**：`python3 -m unittest discover -s scripts/tests -v`；`clang-format --dry-run -Werror` 仅对触碰的 C/C++ 文件。新增 §4 I-10 的凭据解析/不落日志/能力闭集/刷新 skew 测试。
- **构建**：`python3 scripts/build.py --list-boards` 确认名称；对 **S3/P4 代表性变体**各构建一次（CDP on/off 两种），验证 no-PSRAM 目标上 `CONFIG_CDP_PROTOCOL` 不可选；实测 SRAM headroom。
- **联调（需硬件，构建成功 ≠ 硬件验证）**：受限 AKSK → `/v1/auth` → gateway 重签 → `POST /v1/token` → `/rtc` join → mic publish → agent-track 播放 → `Event` 渲染 → barge-in → SSE 重连/`Last-Event-ID` 回放 → platform/downstream token 刷新（A 级）与 `POST /v1/token/refresh`（B 级）→ leave → 401 后重换 → 绑定 commit 后受限 AKSK revoke 级联 → 四通道激活（尤其 voice TTS 短码）→ Device Proof → 解绑/恢复出厂。
- **既有传输回归**：MQTT 与 WebSocket 路径的 `hello`/能力广告/静态 token 行为不变；`Protocol` 契约未改但需回归两传输（AGENTS.md 要求）。
- **跨仓验收**（随 RFC-015 Phase 落地）：激活通道契约测试（四通道共享 session、一通道完成全失效、TTL/一次性/限流）、绑定 commit 事务原子性、预置 AKSK revoke 级联。

---

## 9. 结论

XiaoZhi 作为 Chirpy Device 的适配不是新设计，而是**把 CDP v1 消费者协议面接到 MiraCloud 平台身份链上**：协议/媒体面（`CdpProtocol`、descriptor、`/rtc`、SSE `Event`、60→20 ms 重打包、能力闭集、Kconfig/PSRAM 门控）以 RFC-014 §5.5 与 `docs/chirpy-adaptation.md` §5 为基线；身份面改为 per-device AKSK → `/v1/auth` → gateway 重签 downstream JWT，`sub` 为 device principal、`workspace_id` 由 claims 携带、设备不感知 workspace；激活面把现有 `Ota::Activate()` + HMAC 证明链路映射为 RFC-015 的 ActivationSession 设备发起方向，四通道中 voice TTS 短码是无屏形态的关键。

已退役草案的「Activation 换发 JWT」按 RFC-014 §9.1 Q1 关闭文本降级为**可选凭据投递通道**（过渡可用，终态应让设备自行持 AKSK 换发），从而避免第二套设备身份体系、复用平台 rotate/revoke 级联、并保留 RFC-002 §5.2 的静态 bearer 禁令。最大未决项是 **D-E：HMAC 证明能否作为 CON-004 attestation**；在此之前不得声称已满足 Device Proof。本文件是讨论/设计草案，未修改任何代码；后续进入实施/正式 RFC 路由（推荐新建本仓 RFC-001）时，应把本讨论的 §2.2 差异表与 §4 增量表并入 RFC/IG，并遵循 Draft Retirement Gate 处理草案引用。
