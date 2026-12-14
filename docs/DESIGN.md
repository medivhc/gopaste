# gopaste 总体设计（W-01）

> 状态：设计评审稿，待协调者验收。
> 依据：`README.md`、`docs/coordinator/00-overview.md`、issue #1。
> 基线：仓库 `main@681d91a`（2026-12-13）。
> 本文是 W-02 骨架与 W-10..W-15 实现的依据；接口名、包路径、表结构、wire format 以此为准，
> 实现阶段允许在不改变语义的前提下微调，但必须回写本文。

---

## 0. 结论摘要

1. **单二进制、纯 Go、无 CGO**。桌面端一个 `gopaste` 进程同时承担客户端与 `serve` 子命令；
   Android 先以 arm64 CLI/Termux 形态交付（Termux 实际用 `linux/arm64` 静态二进制，
   核心同时验证 `GOOS=android/arm64`），W-14 再加 gomobile AAR + Kotlin 壳。
   存储用 `modernc.org/sqlite`（纯 Go），已在 go1.23.1 下实测
   `windows/amd64`、`android/arm64`、`linux/amd64` 三目标 `CGO_ENABLED=0` 交叉编译通过。
2. **E2E 不依赖服务器**。直连路径用 **TLS 1.3 + 设备证书钉扎** 完成身份认证与 X25519 密钥交换，
   再用 TLS exporter 派生会话密钥，对每个业务帧做 **AES-256-GCM** 二次封装；
   异步兜底路径（HTTP relay/drop）用 **X25519 ECIES + AES-256-GCM**。
   两条路径服务器都只能看到密文。
3. **长期身份私钥只有一把**（Ed25519 + 配套 X25519），另有本地数据密钥 LDK；
   它们以 OS keystore 封装后落盘（Windows DPAPI / Android Keystore / Linux 文件 0600 +
   可选口令）。传输会话密钥、文件密钥、drop 密钥只在内存中，进程退出即消失；
   满足 D1 的“密钥不落盘”语义（长期密钥单独说明，见 §5.6）。
4. **设备配对**：二维码携带设备指纹 + 短期一次性 token；扫码后 TLS 钉扎到该指纹，
   双方显示 6 位 SAS 供人眼确认。无摄像头时用 8 字符短码在 relay 会合，仍以 SAS 防 MITM。
   首次信任为 TOFU，SAS 确认后置为 `trusted`。
5. **传输回退阶梯**：同机 loopback → nexus 直连 → 已配对地址直连 TCP → HTTP relay（quicktunnel）。
   任何一级失败都只降级传输，不降级加密；relay 只做密文信箱，不做明文中转。
6. **文件传输**固定 **256 KiB 分块 + 每块 SHA-256 + 整文件 SHA-256**，
   接收端持久化 missing 区间，断点续传按区间重传；窗口 8 块，端到端 AES-GCM 认证。
   不做 CDC/去重（MVP 非目标）。
7. **剪贴板**文本/PNG 双格式；Windows 原生 Win32（CF_UNICODETEXT/CF_DIB），
   Linux 走 `wl-paste/wl-copy` 或 `xclip` 子进程，Android 由 Kotlin 壳回调。
   写入远端内容后按内容哈希做回声抑制，避免双端乒乓。
8. **存储**：本地 SQLite 管元数据 + 临时 chunk 文件；服务端 SQLite 管 drop 元数据 +
   文件系统密文块。所有过期由 janitor 统一清理，服务端 TTL 有硬上限。
9. **测试**：单元/属性/fuzz/golden/集成/竞态/端到端/基准八层；
   CI 矩阵为 `ubuntu-latest`（build+race）、`windows-latest`（build+test）、
   `android/arm64`（纯 Go 交叉编译 + 测试编译）。发布构建全部 `CGO_ENABLED=0`；
   仅 `-race` 与 W-14 的 `gomobile bind` 例外。
10. **决策复核**：D1（E2E 优先、服务器不可读）**维持**；D2（自动过期）**维持并细化**；
    总览标题写 D1-D3，但正文只列了 D1/D2，**D3 缺失**。本设计提出候选 D3：
    “单二进制、CGO-free、纯 Go SQLite、windows/amd64 + android/arm64 可构建”，
    请协调者确认或替换。详见 §15。

### 0.1 issue #1 验收对照

| issue 要求 | 本文位置 | 状态 |
|---|---|---|
| 模块划分与 Go 接口草案 | §3、§4 | ✅ |
| 关键算法/协议裁决 | §5、§6、§15.4 | ✅ |
| SQLite/存储 schema | §9（本地 + 服务端 DDL） | ✅ |
| 测试策略（含三平台 CI 矩阵） | §13、§14、`docs/PLATFORMS.md` | ✅ |
| 复核总览 D1-D3 | §15 | ✅（D3 总览缺失，已提议） |
| 可作为 W-02 骨架依据 | §16 里程碑映射、§4 接口 | ✅ |

---

## 1. 目标、范围与部署模型

### 1.1 产品目标

- 两台设备之间“复制即到”：文本、图片、文件；手机↔电脑为主。
- 端到端加密：服务器/中继/公网路径不可读内容；密钥不落盘。
- 自托管：一个 Go 二进制；可选 `serve` 暴露 relay，或只跑客户端走 nexus 直连。
- 弱网/移动网络可用：断点续传、分块、超时重试、后台可恢复。
- 跨平台：Windows/amd64 与 Android/arm64 为验收目标，Linux/amd64 为开发与自托管目标。

### 1.2 MVP 范围（W-10..W-15）

| 能力 | MVP | 说明 |
|---|---|---|
| 文本剪贴板 | ✅ | UTF-8，最大 1 MiB |
| 图片剪贴板 | ✅ | PNG，最大 16 MiB |
| 文件传输 | ✅ | 直连单文件最大 10 GiB（可配），续传；relay 单 drop 默认 2 GiB |
| 设备配对 | ✅ | QR + 短码 + SAS |
| nexus 直连 | ✅ | 通过 nexus CLI/本地 API 适配 |
| HTTP relay 兜底 | ✅ | 密文 drop 信箱 + 长轮询 |
| quicktunnel 反代 | ✅ | relay 部署在公网 HTTPS 后 |
| 多文件批量 | ⚠️ | 顺序多次会话，MVP 不做 zip 打包 |
| 目录同步 | ❌ | 阶段 2 |
| 多 recipient/群发 | ❌ | 一个 drop 一个 recipient |
| macOS 原生剪贴板 | ❌ | 仅保证可编译（best effort） |
| 浏览器 Web 端 | ❌ | 阶段 2 |

### 1.3 非目标

- 不做云盘/永久历史；默认全部过期。
- 不做账号体系；设备即身份。
- 不托管明文；服务端不解析文件类型/文件名。
- 不做 P2P 打洞算法本身；打洞/覆盖网由 nexus 提供，gopaste 只消费其连接能力。
- 不做内核态/驱动；Windows 剪贴板用 Win32 API，Linux 用现有剪贴板工具。

### 1.4 部署拓扑

```
┌─────────────┐        nexus 覆盖网 / 同 LAN 直连          ┌─────────────┐
│  手机        │  ═════ TLS 1.3 + 帧级 AES-GCM ═════════▶ │  电脑        │
│ Android/arm64│                                        │ Windows/amd64│
└──────┬──────┘                                        └──────┬──────┘
       │                                                       │
       │ 直连不可用：HTTPS 密文 drop（ECIES）                    │
       ▼                                                       ▼
┌──────────────────────────────────────────────────────────────────┐
│  gopaste serve（自托管 / VPS）                                     │
│  - SQLite: drops(mailbox, size, expires_at, ...)                  │
│  - 文件系统: data/drops/<id>.bin（只有密文）                       │
│  - 可选由 quicktunnel 暴露为 https://paste.example.com            │
└──────────────────────────────────────────────────────────────────┘
```

- 同一进程可同时监听（`listen`）、发布 nexus 服务、连接 relay；三者互不阻塞。
- 没有公网/没有 relay 时，nexus 直连仍是完整产品；relay 是可选兜底。
- `serve` 与客户端是同一个二进制，不同子命令；也允许拆开部署。

### 1.5 关键假设

- **A1**：nexus 提供“按设备 ID 建立字节流”的能力（CLI JSON 或本地 socket）。
  若实际接口不同，只改 `internal/transport/nexus` 适配层，不改上层。
- **A2**：quicktunnel 提供标准 HTTPS 反代（可选 WebSocket/SSE）；relay 不依赖其解密能力。
- **A3**：设备本地磁盘在威胁模型内是“可信但可能丢失”；本地明文临时文件在完成后删除，
  磁盘取证不在 MVP 防护范围（见 §2.2）。
- **A4**：Android 10+ 后台剪贴板读取受系统限制；后台同步以“前台服务 + 通知”或
  “分享入口”触发，不承诺无感常驻。
- **A5**：系统时间可能漂移；relay 过期以服务端时钟为准，直连以双方时钟 + 余量判断。

---

## 2. 术语与信任边界

### 2.1 术语

| 术语 | 含义 |
|---|---|
| Device | 一台安装了 gopaste 的设备，拥有 Ed25519 身份密钥与 X25519 加密密钥 |
| Fingerprint / DeviceID | `SHA-256(PKIX(ed25519 pub))` 的 64 位小写 hex；证书轮换不变 |
| Pairing | 两台设备交换并确认公钥、建立互信的过程 |
| SAS | Short Authentication String，6 位数字，由 TLS exporter 派生，供人眼比对 |
| Session | 一次 TLS 连接上的一个传输会话，绑定一个 TransferID |
| Transfer | 一次文本/图片/文件传输，拥有 16 字节随机 ID |
| Drop | relay 上的一个异步密文对象，带 TTL，可被 recipient 拉取 |
| Mailbox | `HMAC-SHA256(recipient_x25519_pub, "gopaste mailbox v1")`，服务端用来索引待取 drop |
| Relay | `gopaste serve` 的 HTTP 服务，零知识存储/转发 |
| Sealer | TLS exporter 派生密钥后的帧级 AES-256-GCM 封装器 |

### 2.2 信任边界与威胁模型

| 资产 | 攻击者 | 目标 | 缓解 |
|---|---|---|---|
| 剪贴板/文件内容 | 公网被动监听 | 读取 | TLS 1.3 + 帧级 AES-GCM；drop ECIES |
| 内容/文件名 | 恶意 relay/服务器 | 读取/篡改 | 服务器只存密文；manifest 加密；AEAD 认证 |
| 设备身份 | 中间人 | 冒充对端 | 证书钉扎 + SAS；首次 TOFU 需确认 |
| 会话密钥 | 磁盘取证 | 复用 | 只在内存；退出清零；不写日志 |
| 长期身份私钥 | 本地窃取 | 冒充设备 | OS keystore 封装；0600；可撤销 |
| 重放/换块/截断 | 恶意网络/中继 | 破坏完整性 | transferID + chunk index + AAD + 整文件哈希 |
| 资源耗尽 | 公网扫描 | DoS/塞满磁盘 | 认证/限流/最大尺寸/TTL/配额 |
| 恶意文件路径 | 恶意发送端 | 覆盖任意文件 | 跨平台路径清洗 + 保留名/符号链接防护 |
| 剪贴板注入 | 恶意对端 | 钓鱼/执行 | 只写纯文本/PNG；不自动打开；标记来源 |

**明确不在 MVP 防护范围**：

- 已 root/越狱/管理员权限的本地攻击者；
- 屏幕/键盘记录、剪贴板管理器二次留存；
- 流量分析（服务器仍能看到 drop 的大小、时间、mailbox 伪随机标签）；
- 量子安全（X25519/Ed25519 非 PQ；后续可加 hybrid KEM）。

---

## 3. 模块划分

### 3.1 目录结构

```
gopaste/
├── cmd/gopaste/                 # 唯一入口：init/pair/send/recv/clip/serve/devices/status
├── internal/
│   ├── app/                     # 依赖装配、生命周期、信号
│   ├── config/                  # JSON 配置、默认值、校验、环境变量覆盖
│   ├── platform/                # DataDir/ConfigDir/平台名/路径清洗
│   ├── identity/                # Ed25519+X25519 身份、证书、KeyStore
│   ├── secure/                  # 钉扎 TLS、exporter、Sealer、ECIES、SAS
│   ├── wire/                    # 帧编解码、控制消息、manifest
│   ├── transport/               # Transport 接口 + 回退选择
│   │   ├── loopback/
│   │   ├── nexus/
│   │   └── direct/              # TCP listener/dialer + TLS
│   ├── pairing/                 # QR/短码/会合/SAS 状态机
│   ├── clipboard/               # Backend 接口 + windows/linux/android/noop
│   ├── transfer/                # 发送/接收引擎、分块、调度、续传
│   ├── relay/
│   │   ├── server/              # HTTP API、SQLite、janitor
│   │   └── client/              # 上传/下载/长轮询
│   ├── store/                   # 本地 SQLite、迁移、DAO
│   ├── clock/                   # Clock/Ticker 接口 + fake
│   ├── logx/                    # 结构化日志、脱敏
│   ├── metrics/                 # 计数器/快照
│   └── testkit/                 # 假 transport、假 clock、临时 DB、测试向量
├── docs/
└── .github/workflows/ci.yml
```

### 3.2 依赖方向

`A → B` 表示 A 依赖 B；禁止反向依赖与环。

```
platform   → stdlib
clock      → stdlib
config     → stdlib
logx       → stdlib
identity   → platform, clock
secure     → identity, wire, clock
wire       → stdlib
transport  → wire, secure, identity, platform
pairing    → transport, relay/client, secure, store, wire
clipboard  → platform
store      → clock
transfer   → wire, secure, transport, store, clipboard, clock, metrics
relay/server → clock, wire, logx, metrics   # 自带 relay DB，不复用本地 store
relay/client → wire, secure, clock
app        → 上述全部
cmd/gopaste → app, config
```

- `secure` 不依赖 `store`：钉扎所需 peer 公钥由调用方传入，便于测试与复用。
- `relay/server` 不 import `transfer` 或本地 `store`：服务端零知识，schema 独立。
- `clipboard` 不 import `transfer`：平台后端与同步引擎解耦。

### 3.3 依赖清单（最小化）

| 依赖 | 版本基线 | 用途 | 备注 |
|---|---|---|---|
| `modernc.org/sqlite` | v1.64.0（实测） | 纯 Go SQLite | 无 CGO；windows/amd64、android/arm64 交叉编译通过 |
| `golang.org/x/crypto` | 与 go 1.23 兼容的最新版 | HKDF、scrypt（口令 KeyStore） | Go 1.24+ 可改用 `crypto/hkdf` |
| `golang.org/x/sys` | 同上 | Windows 剪贴板/DPAPI 常量 | 也可用 `syscall` 手写，但易错 |
| `golang.org/x/mobile` | W-14 单独引入 | gomobile bind | 不进入桌面构建 |

- 不引入：QR 编码库（终端用 URI/外部 `qrencode`，移动端 Kotlin 生成）、
  TOML/YAML 库（配置用 JSON）、Web 框架（`net/http` 足够）、日志库（`log/slog`）。
- `go.sum` 必须提交；`go mod tidy` 后检查没有意外的大依赖。
- 若评审要求“零第三方依赖”，硬点是 SQLite：备选 bbolt（无 SQL）或 CGO SQLite
  （违反 D3 跨平台）；HKDF 可用 stdlib HMAC 自写（约 30 行），但 SQLite 无 stdlib 替代，
  因此建议保留 `modernc.org/sqlite`。

### 3.4 进程与并发模型

- 一个 `app.App` 拥有：配置、Store、Identity、Clipboard、Transfer Engine、
  Transport 管理器、relay client/server、janitor。
- **每个 transfer 一个 goroutine**（发送或接收），内部串行状态机；
  共享的 Store 由 SQLite 单写连接保护；网络写由单 writer 协程串行化，避免帧交错。
- 帧级 Sealer 的 `seq` 由 writer 协程独占，不共享；读侧由 reader 协程独占。
- 剪贴板 watcher 独立 goroutine，事件进入有界 channel（默认 16），满时丢弃并计数
  （宁可丢一次剪贴板，也不阻塞 UI/同步）。
- 所有阻塞调用带 `context.Context`；关闭时先取消 root context，再等 WaitGroup。
- 只有 `app` 层知道 `os.Signal`；库层不读环境、不 `os.Exit`。

---

## 4. 核心接口草案

> 以下为 W-02 要落地的接口；方法可增，不可静默改语义。
> 所有时间参数用 `time.Time`，持久化用 Unix 毫秒（`int64`）。

### 4.1 基础类型

```go
package model

type DeviceID string   // 64 hex = SHA-256(PKIX ed25519 pub)
type TransferID string // 32 hex = 16 random bytes
type Kind string

const (
    KindText  Kind = "text"
    KindImage Kind = "image"
    KindFile  Kind = "file"
)

type TrustState string

const (
    TrustPending TrustState = "pending"
    Trusted      TrustState = "trusted"
    Revoked      TrustState = "revoked"
)

type Peer struct {
    ID        DeviceID
    Name      string
    Platform  string // windows/linux/android/darwin
    Ed25519   ed25519.PublicKey
    X25519    *ecdh.PublicKey
    Endpoints []string // host:port，可为空
    Trust     TrustState
    SASVerified bool
}
```

### 4.2 身份与 KeyStore

```go
package identity

type KeyStore interface {
    // Wrap 把明文密钥封装为可落盘 blob；purpose 防止跨用途混用。
    Wrap(ctx context.Context, purpose string, plaintext []byte) ([]byte, error)
    Unwrap(ctx context.Context, purpose string, blob []byte) ([]byte, error)
    Kind() string // dpapi / android-keystore / file-passphrase / file-0600
}

type Identity struct {
    Ed25519 ed25519.PrivateKey // TLS 证书签名/身份
    X25519  *ecdh.PrivateKey   // ECIES drop
    ldk     []byte             // 本地数据密钥，不出包
    cert    tls.Certificate
}

func LoadOrCreate(ctx context.Context, ks KeyStore, dir string) (*Identity, error)
func (i *Identity) ID() model.DeviceID
func (i *Identity) TLSCertificate() tls.Certificate
func (i *Identity) PublicPeer(name, platform string) model.Peer
func (i *Identity) SealLocal(plaintext []byte) (nonce, ciphertext []byte, err error)
func (i *Identity) OpenLocal(nonce, ciphertext []byte) ([]byte, error)
func (i *Identity) Close() // best-effort zeroize
```

- 证书：自签 Ed25519，`NotBefore=-5m`、`NotAfter=+10y`，SAN URI
  `gopaste://device/<id>`，EKU 同时含 serverAuth/clientAuth；每次启动可用同一私钥重建证书，
  指纹只取 SPKI，因此证书轮换不影响钉扎。
- 存储：`identity.key` = `magic "GPID" | version | kindLen | kind | ksBlobLen | ksBlob`。
  `plaintext` 是 Ed25519 seed(32) + X25519 seed(32) + LDK(32，本地静态加密密钥)；
  `ksBlob = ks.Wrap("gopaste-identity-v1", plaintext)`。具体实现：
  Windows DPAPI 直接封装 `plaintext`；Android Keystore 用不可导出的 AES key 加密；
  Linux `file-passphrase` 用 scrypt 派生 KEK 后 AES-GCM；`file-0600` 是明文兜底（警告）。
  文件本身 0600，目录 0700；`kind` 让启动时知道用哪种 KeyStore 解封。
- 证书的 SPKI 指纹是唯一信任锚；证书本身可以每次启动重建，不需要单独备份。

### 4.3 TLS、Sealer、ECIES

```go
package secure

type Direction uint8

const (
    DirClientToServer Direction = 1
    DirServerToClient Direction = 2
)

// ClientTLS 返回只信任 expect 指纹的 TLS 1.3 客户端配置。
// expect 为空表示“首次/短码配对”：接受任意证书，但必须把实际指纹交给上层做 SAS 确认。
func ClientTLS(id *identity.Identity, expect model.DeviceID, alpn string) *tls.Config

// ServerTLS 返回要求客户端证书的 TLS 1.3 服务端配置。
// lookup 返回 nil,false 时：allowUnknown=false 直接拒绝；
// allowUnknown=true 允许配对阶段的新设备，由上层 SAS 确认。
func ServerTLS(id *identity.Identity, lookup func(model.DeviceID) (model.Peer, bool), allowUnknown bool) *tls.Config

func Fingerprint(pub crypto.PublicKey) (model.DeviceID, error)
func Export(cs *tls.ConnectionState, label string, ctx []byte) ([]byte, error)
func SAS(exported []byte) string // "123 456"

type Sealer struct {
    aead cipher.AEAD
    dir  Direction
    seq  uint64
    tid  model.TransferID
}

func NewSealer(exported []byte, tid model.TransferID, dir Direction) (*Sealer, error)
func (s *Sealer) Seal(innerType byte, plaintext []byte) ([]byte, error)
func (s *Sealer) Open(outerPayload []byte) (innerType byte, plaintext []byte, err error)
func (s *Sealer) Rekey() error // 每 2^31 帧调用一次

// ECIES：异步 drop。流式 API，禁止把整个文件放进内存。
type DropWriter struct { /* ... */ }
func NewDropWriter(w io.Writer, recipient, sender model.Peer, dropID [16]byte, m wire.Manifest, linkKey []byte) (*DropWriter, error)
func (d *DropWriter) WriteChunk(idx int, p []byte) error
func (d *DropWriter) Close() error // 写尾部/校验块数

type DropSource interface {
    io.ReaderAt
    Size() int64
}

type DropReader struct { /* ... */ }
// NewDropReader 先读 header + manifest；chunk 数据由 ReadChunk 按 idx 读取。
func NewDropReader(src DropSource, recipient *identity.Identity, trusted func(model.DeviceID) bool, linkKey []byte) (*DropReader, error)
func (d *DropReader) Manifest() wire.Manifest
func (d *DropReader) ReadChunk(idx int, p []byte) (int, error)
func (d *DropReader) Close() error
```

- `DropWriter` 只持有 `io.Writer` 与 manifest；chunk 逐块 Seal 后写出，内存 O(chunk)。
- 链接模式把 `linkKey` 设为 32B FK；设备模式忽略 `linkKey`。
- HTTP 下载需要随机访问时，客户端先用 `Range` 取 header+manifest，再按 chunk 偏移
  用 `Range` 取块；`DropSource` 的 HTTP 实现把 `ReadAt` 映射为 `Range` 请求
  （块对齐，避免大量小请求）。

### 4.4 Transport

```go
package transport

type DialOptions struct {
    Timeout time.Duration
    ALPN    string
}

type ListenOptions struct {
    Addr string // ":0" 表示随机端口
    ALPN string
}

type Transport interface {
    Name() string
    Dial(ctx context.Context, p model.Peer, opts DialOptions) (net.Conn, error)
    Listen(ctx context.Context, opts ListenOptions) (Listener, error)
    Close() error
}

type Listener interface {
    Accept(ctx context.Context) (net.Conn, model.Peer, error)
    Addr() net.Addr
    Close() error
}
```

- `loopback`：进程内 `net.Pipe`，测试/同机多实例用。
- `nexus`：`Dial` 调 `nexus connect --json <device> --port <p>` 或本地 socket；
  `Listen` 调 `nexus publish`。所有输出必须 JSON；解析失败即 `ErrUnavailable`。
- `direct`：TCP + `secure.ClientTLS/ServerTLS`；地址来自配对记录/QR/手动 `--addr`。
- 回退选择由 `transfer` 层完成，`Transport` 本身不猜。

### 4.5 配对

```go
package pairing

type QRPayload struct {
    Version  int
    Device   model.DeviceID
    Ed25519  []byte
    X25519   []byte
    Name     string
    Platform string
    Endpoint string
    Token    []byte // 16B，一次性
    Expires  time.Time
}

type Service struct { /* transport, store, identity, clock */ }

func (s *Service) BeginQR(ctx context.Context) (QRPayload, string, error) // 返回 payload 与二维码 PNG/URI
func (s *Service) ScanQR(ctx context.Context, uri string) (model.Peer, error)
func (s *Service) BeginCode(ctx context.Context) (code string, expires time.Time, err error)
func (s *Service) JoinCode(ctx context.Context, code string) (model.Peer, error)
func (s *Service) ConfirmSAS(ctx context.Context, sessionID string) error
func (s *Service) Pending() []PendingPairing
```

### 4.6 剪贴板

```go
package clipboard

type Item struct {
    Kind model.Kind
    MIME string
    Data []byte
    Hash [32]byte
    At   time.Time
}

type Caps struct {
    Text, Image, Watch bool
    MaxText, MaxImage  int
}

type Backend interface {
    Read(ctx context.Context) (Item, error)
    Write(ctx context.Context, it Item) error
    Watch(ctx context.Context, out chan<- Item) error
    Caps() Caps
    Close() error
}

func New() (Backend, error) // 按 GOOS 与运行环境选择；不可用返回 noop
```

### 4.7 传输引擎

```go
package transfer

type SendRequest struct {
    Peer   model.Peer
    Kind   model.Kind
    Name   string
    MIME   string
    Source Source // 文件/内存
    TTL    time.Duration
}

// Session 由 transport + secure 建立；一个 Session 绑定一个 TransferID。
type Session struct {
    Conn   net.Conn
    Peer   model.Peer
    ID     model.TransferID
    Send   *secure.Sealer // 本端发送方向
    Recv   *secure.Sealer // 本端接收方向
}

type Result struct {
    ID       model.TransferID
    Bytes    int64
    SHA256   [32]byte
    Transport string
    Elapsed  time.Duration
}

type Engine struct { /* store, transports, identity, clock, ... */ }

func (e *Engine) Send(ctx context.Context, req SendRequest) (Result, error)
func (e *Engine) Receive(ctx context.Context, s *Session) (Result, error)
func (e *Engine) Cancel(id model.TransferID) error
func (e *Engine) Resume(id model.TransferID) error

type Source interface {
    Size() int64
    ReadAt(p []byte, off int64) (int, error)
}
```

- 整文件 SHA-256 由 `Send` 在流式读取时增量计算，`COMPLETE` 时发送；
  不在发送前预扫描（10 GiB 文件不读两遍）。

### 4.8 本地 Store

```go
package store

type Store interface {
    Close() error

    PutDevice(ctx context.Context, d model.Peer) error
    GetDevice(ctx context.Context, id model.DeviceID) (model.Peer, error)
    ListDevices(ctx context.Context) ([]model.Peer, error)
    RevokeDevice(ctx context.Context, id model.DeviceID) error

    CreateTransfer(ctx context.Context, t TransferRow) error
    UpdateTransferState(ctx context.Context, id model.TransferID, state string, errMsg string) error
    GetTransfer(ctx context.Context, id model.TransferID) (TransferRow, error)
    ListResumable(ctx context.Context) ([]TransferRow, error)

    MarkChunk(ctx context.Context, id model.TransferID, idx int, state string, hash []byte) error
    ListChunks(ctx context.Context, id model.TransferID) ([]ChunkRow, error)

    PutClipboard(ctx context.Context, c ClipboardRow) error
    LatestClipboard(ctx context.Context, peer model.DeviceID, limit int) ([]ClipboardRow, error)
    Expire(ctx context.Context, now time.Time) (int, error)

    WithTx(ctx context.Context, fn func(Tx) error) error
}
```

### 4.9 Relay Server

```go
package server

type Config struct {
    Addr           string
    DataDir        string
    DBPath         string
    PublicURL      string
    AuthMode       string // none|token
    Token          string
    MaxDropBytes   int64
    MaxTotalBytes  int64
    DefaultTTL     time.Duration
    MaxTTL         time.Duration
    JanitorEvery   time.Duration
    TrustedProxy   bool
}

type Server struct { /* db, dataDir, cfg, clock */ }

func New(cfg Config) (*Server, error)
func (s *Server) Handler() http.Handler
func (s *Server) Run(ctx context.Context) error // HTTP + janitor
func (s *Server) Close() error
```

### 4.10 Clock / Random

```go
package clock

type Clock interface {
    Now() time.Time
    NewTimer(d time.Duration) Timer
    NewTicker(d time.Duration) Ticker
}
```

测试使用 `testkit.FakeClock`，禁止在生产代码直接 `time.Sleep` 做协议等待；
`crypto/rand.Reader` 通过接口注入，测试用固定 reader 生成 golden 向量。

---

## 5. 加密模型

### 5.1 密钥层次

```
OS keystore (DPAPI / Android Keystore / passphrase)
   └─ KeyStore.Wrap("gopaste-identity-v1", seeds)
        └─ identity.key  (ksBlob: DPAPI blob / Keystore AES-GCM / scrypt+AES-GCM)
             ├─ Ed25519 seed  ── TLS 证书 / 设备身份
             ├─ X25519 seed   ── ECIES drop
             └─ LDK (32B)     ── 本地剪贴板/静态 blob 加密

TLS 1.3 ephemeral X25519 (每次连接)
   └─ exporter (32B, TLS 1.3 ExportKeyingMaterial)
        └─ HKDF-SHA256(salt=transferID, info="gopaste c2s/s2c v1")
             └─ session key (32B) ── 帧级 AES-256-GCM

Drop (异步):
recipient X25519 static + sender ephemeral X25519
   └─ ECDH → HKDF-SHA256(salt=16B random, info=...)
        ├─ manifest key ── AES-256-GCM(manifest)
        └─ chunk key_i = HKDF(kek, info="chunk"+idx) ── AES-256-GCM(chunk_i)
```

- **不落盘**：TLS 会话密钥、exporter、session key、drop ephemeral 私钥、manifest key、
  chunk key 全部只在内存；`Identity.Close()` 对 seed 做 best-effort 清零。
- **唯一落盘的长期密钥**：Ed25519/X25519 seed 与 LDK，经 KeyStore 封装。
  若评审要求“任何私钥都不落盘”，备选是每次启动重新配对（不推荐，破坏离线可用性），
  见 §17 Q4。
- **密钥用途隔离**：所有 HKDF 的 `info` 带版本与用途，禁止跨用途复用。

### 5.2 直连握手：TLS 1.3 + 证书钉扎

选择 TLS 而不是自研 Noise/签名 ECDH 的理由：

1. Go 标准库实现，经过广泛审计；X25519 + AES-GCM 正是 D1 要求的算法组合；
2. 自带 transcript、防重放、防降级、密钥更新；
3. `ExportKeyingMaterial` 可导出通道绑定密钥，供 SAS 与帧级 Sealer 使用；
4. 握手链路只用标准库，不引入第三方密码学实现（HKDF/scrypt 来自 `x/crypto`，
   不参与身份认证），符合“依赖最小化”。

细节：

- `MinVersion: tls.VersionTLS13`；`CurvePreferences: []tls.CurveID{tls.X25519}`
  （钉死 X25519）；`SessionTicketsDisabled: true`（避免恢复票据带来的状态）；
  `NextProtos: []string{"gopaste/1"}`。
- 双向证书：客户端/服务端都出示自签 Ed25519 证书。
- 客户端：`InsecureSkipVerify: true` + `VerifyPeerCertificate` 自定义钉扎
  （不能只依赖系统 CA；钉扎对象是 SPKI 指纹）。`ServerName: "gopaste.local"` 仅用于 SNI。
- 服务端：`ClientAuth: tls.RequireAnyClientCert` + `VerifyPeerCertificate` 查已配对表；
  配对阶段 `allowUnknown=true`，握手后必须 SAS 确认才写库。
- 指纹 = `SHA-256(PKIX(ed25519 pub))`；证书 SAN URI 也带同一指纹，便于诊断。
- 失败即断开，不降级到明文、不忽略证书错误；没有“--insecure”开关（debug 构建除外）。

**为什么还要帧级 AES-GCM？**

- TLS 1.3 的 cipher suite 由 Go 运行时按硬件选择，可能是 ChaCha20-Poly1305；
  D1 明确 AES-GCM，帧级封装保证业务数据始终 AES-256-GCM。
- 帧级 AEAD 把完整性绑定到 `transferID + chunkIndex + final`，即使 TLS 终止在
  本地反代/企业代理，业务层仍然端到端可验证（双保险）。
- 便于实现逐块认证、断点续传与 golden 测试；TLS 仍是唯一的身份认证与密钥交换层。

### 5.3 帧级 Sealer

握手完成后（TLS 已建立），双方计算：

```
transcript = SHA256( HELLO 帧的原始 payload 字节 )   // 两端必须使用同一份字节
exported   = TLS.ExportKeyingMaterial("EXPORTER-gopaste-session-v1", transcript, 32)
c2s        = HKDF-SHA256(secret=exported, salt=transferID, info="gopaste c2s v1", 32)
s2c        = HKDF-SHA256(secret=exported, salt=transferID, info="gopaste s2c v1", 32)
```

- `HELLO` 用固定字段的 Go struct 编码（`encoding/json` 对 struct 字段顺序稳定），
  接收端直接对收到的 payload 求哈希，不重新序列化；避免 map 顺序导致 transcript 不一致。
- 发送端先发 HELLO，再派生 Sealer；接收端收到 HELLO 后派生。HELLO_ACK 不参与 transcript。

- `HELLO/HELLO_ACK` 在 TLS 内明文（已被 TLS 加密），用于协商版本、transferID、offer；
- 之后所有帧为 `SEALED`：`seq(8B BE) || innerType(1B) || AES-256-GCM(innerPayload)`；
- nonce = `0x00000000 || uint64be(seq)`（12B）；每个方向独立 key，seq 从 0 开始；
- AAD = `"GP1" || direction(1B) || transferID(16B) || innerType(1B) || uint64be(seq)`；
- 每 2^31 帧调用 `Rekey()`：`key = HKDF(key, info="gopaste rekey v1")`，seq 归零；
  实际单次传输远达不到，属于防御性设计；
- 解密失败立即断会话、标记 transfer 失败，不尝试“跳过坏块”（避免 oracle）。

### 5.4 异步 Drop：X25519 ECIES

用于 relay/公网兜底，接收方不必在线。两种模式：

| 模式 | 收件人 | 密钥 | 场景 |
|---|---|---|---|
| 设备模式 | 已配对设备 | ECDH(ephemeral, recipient X25519) | 手机↔电脑异步 |
| 链接模式 | 任何人 | 32B 随机 FK，放在 URL fragment | 临时分享 |

设备模式：

```
eph = X25519 keygen()
shared = X25519(eph.priv, recipient.x25519)
kek = HKDF-SHA256(shared, salt=random16,
                  info="gopaste drop v1" || fpRaw(recipient) ||
                       fpRaw(sender) || dropID)
manifest_key = HKDF(kek, info="gopaste manifest v1")
chunk_key_i  = HKDF(kek, info="gopaste chunk v1" || uint64be(i))

// fpRaw(peer) = hexDecode(peer.ID)，32 字节；不要用 64 字符 hex 字符串。
// dropID 是 16 字节原始值；header 中也存原始值。
```

链接模式：`kek = HKDF-SHA256(FK, salt=random16, info="gopaste link v1" || dropID)`；
`FK` 只出现在 URL `#k=` 片段，浏览器/客户端不会把 fragment 发给服务器。
链接模式是**能力信任**：拿到链接的人都能解密，无法验证发送者身份；UI 必须提示，
配置文件 `security.allow_link_drops` 可关闭。

Drop 容器格式（文件头为 AAD，任何字段被改都会导致解密失败）：

```
offset  size  field
0       4     magic "GPDP"
4       1     version = 1
5       1     flags: bit0 link, bit1 burn_after_read
6       2     header_len (BE)
8       ...   header:
              recipient_fp[32] (link 模式全 0)
              sender_fp[32]
              eph_pub[32] (link 模式全 0)
              salt[16]
              drop_id[16]
              created_unix_ms[8]
              expires_unix_ms[8]
       ...    manifest_nonce[12]
       ...    manifest_len[4] (BE)
       ...    manifest_ciphertext
       ...    chunks: 重复 [u32 len][ciphertext]
```

- manifest 是 JSON（加密后），字段：`kind,name,mime,size,chunk_size,chunk_count,
  sha256,chunk_sha256[],sender_name,created_at,expires_at`。
- 设备模式接收方用自己 X25519 私钥解出 `kek`；链接模式用 fragment 的 FK。
- 每个 chunk 的 nonce = `uint64be(idx) || 0x00000000`，因为 key 按 idx 唯一；
  AAD 绑定 `dropID || idx || final || total_chunks`，防换序/截断。
- 解密后必须校验：sender 指纹在信任列表（设备模式）、过期时间、每块 SHA-256、
  整文件 SHA-256、chunk_count 一致。

### 5.5 配对：QR、短码、SAS

**QR 内容**（URI，字段 base64url）：

```
gopaste://pair?v=1&fp=<64hex>&ed=<b64>&x=<b64>&n=<urlname>&p=windows
&ep=192.168.1.20:47823&t=<16B b64>&e=1760000000
```

流程：

1. A 生成一次性 token（16B，120s，单次），展示 QR；
2. B 扫码 → 得到 A 的指纹/公钥/地址/token，`tls.Dial` 并钉扎到 `fp`；
3. 双方 TLS 握手，导出 exporter，计算 `SAS = 6 digits`，各自显示；
4. 用户比对一致后双方点确认；B 发送 `PAIR_CONFIRM`（含 token hash + SAS 的 HMAC），
   A 校验 token 未用过；双方写 `devices`，`trust=trusted, sas_verified=1`；
5. token 立即作废；任何一步失败都不落库。

**短码**（无摄像头）：

- A 向 relay `POST /v1/pair/sessions` 注册 `code_hash`（8 字符 Crockford base32，40 bit）
  与过期时间；B 用同一 code 加入；
- relay 只做会合，不参与 TLS；双方仍按指纹/SAS 流程，短码不是认证凭据；
- 5 分钟 TTL、5 次尝试、IP 限流；SAS 不一致必须取消。

**SAS**：

```
sasBytes = HKDF-SHA256(exported, salt=nil, info="gopaste sas v1", 8)
SAS = decimal(be64(sasBytes) % 1_000_000)，格式 "123 456"
```

- QR 已是物理信道，仍默认要求 SAS 确认（`security.require_sas=true`）；
  可在受控环境关闭，但会记录审计事件。
- 短码模式强制 SAS，不可关闭。

### 5.6 密钥生命周期与落盘

| 密钥 | 生命周期 | 落盘 | 备注 |
|---|---|---|---|
| KeyStore 主密钥 | 安装期 | 由 OS 保管/派生 | Windows DPAPI / Android Keystore / scrypt |
| Ed25519 seed | 安装期 | 加密后落盘 | TLS 身份 |
| X25519 seed | 安装期 | 加密后落盘 | ECIES |
| TLS 会话密钥 | 单连接 | 否 | Go 运行时内存 |
| exporter/session key | 单 transfer | 否 | 退出清零 |
| drop ephemeral/FK | 单 drop | 否（链接模式 FK 在 URL fragment） | 不写日志 |
| manifest/chunk key | 单 drop | 否 | 解密后清零 |

- Windows：`CryptProtectData`/`CryptUnprotectData`（`syscall`，无 CGO），用户级绑定；
- Linux：默认 `file-0600` + 明确警告；支持 `file-passphrase`（scrypt + AES-GCM），
  口令从 `GOPASTE_PASSPHRASE` 或交互终端读取，不写 config；
- Android：W-14 通过 Kotlin 调 Android Keystore，Go 侧只拿封装后的 blob；
- 日志脱敏：设备名可记录，指纹只显示前 8 位；token/密钥/明文永不进日志；
- 崩溃转储：不主动写 core；文档建议关闭系统 core dump（可选）。

### 5.7 抗攻击清单（实现/测试必须覆盖）

- 篡改任一密文字节 → GCM 失败；
- 交换两个 chunk / 删除中间 chunk / 截断 → AAD 或整文件哈希失败；
- 重放旧 drop → 服务端 410/已消费；接收端 manifest 过期；
- 替换 ephemeral 公钥 → 派生 key 不同，manifest 解不开；
- 中间人替换证书 → 钉扎失败；短码 MITM → SAS 不一致；
- nonce 复用 → 单测断言 seq 单调、key 按 transferID 隔离；
- 路径穿越 → 文件名校验（见 §8.5）；
- 超大 manifest/chunk → 长度上限，先检查再分配；
- 解压炸弹 → MVP 不接收压缩包，图片只解码 PNG 尺寸上限。

---

## 6. 传输协议

### 6.1 帧格式

所有帧走 TLS 字节流，大端：

```
+----------------+--------+--------+----------+---------------------+
| u32 length(BE) | u8 type| u8 flags| u16 rsv  | payload[length]     |
+----------------+--------+--------+----------+---------------------+
```

- `length` 最大值 1 MiB + 64；chunk 256 KiB，控制帧 ≤ 64 KiB；超限直接断连。
- 外层 type：
  - `0x01 HELLO`：JSON，TLS 内明文；
  - `0x02 HELLO_ACK`：JSON；
  - `0x10 SEALED`：`seq(8) || innerType(1) || ciphertext`；
- 内层 type：

| code | 名称 | 方向 | 说明 |
|---|---|---|---|
| 0x20 | OFFER | S→R | 已在 HELLO；备用 |
| 0x21 | ACCEPT | R→S | 接受，附 resume 区间 |
| 0x22 | REJECT | R→S | 拒绝（空间/策略/过期） |
| 0x23 | CHUNK | S→R | idx + 数据（密文） |
| 0x24 | ACK | R→S | idx 已写入（批量持久化，见 §6.3） |
| 0x25 | NACK | R→S | idx + 原因（哈希/磁盘） |
| 0x26 | COMPLETE | S→R | 整文件 SHA-256 |
| 0x27 | COMPLETE_ACK | R→S | 校验结果 |
| 0x28 | CANCEL | 双向 | 取消原因 |
| 0x29/0x2A | PING/PONG | 双向 | 保活/延迟测量 |
| 0x2B/0x2C | CLIP/CLIP_ACK | 双向 | 小对象剪贴板（复用 CHUNK 也可） |
| 0x2D | RESUME | R→S | missing 区间列表（JSON） |

- 一个 Session 只承载一个 transferID，简化 nonce/key 与状态机；
  批量文件由上层串行/并行开多个 Session。
- 控制消息用 JSON（`encoding/json`），字段带 `v` 版本；未知字段忽略，未知版本拒绝。

### 6.2 控制消息（关键字段）

```json
// HELLO (TLS 内明文)
{
  "v": 1,
  "transfer_id": "0123456789abcdef0123456789abcdef",
  "device_id": "<64hex>",
  "name": "laptop",
  "platform": "windows",
  "kind": "file",
  "file_name": "report.pdf",
  "mime": "application/pdf",
  "size": 12345678,
  "chunk_size": 262144,
  "chunk_count": 48,
  "created_at": 1760000000000,
  "expires_at": 1760086400000,
  "caps": ["resume"]
}
```

```json
// ACCEPT / RESUME
{"v":1,"transfer_id":"...","resume":[[0,10],[12,48]]}
```

```json
// NACK
{"v":1,"transfer_id":"...","idx":7,"code":"hash_mismatch","retry":true}
```

```json
// COMPLETE（发送端在发完最后一块后计算整文件哈希）
{"v":1,"transfer_id":"...","sha256":"<64hex>"}
```

- HELLO 不携带整文件哈希，避免发送前多读一遍文件；发送端边发边算，
  `COMPLETE` 时给出最终哈希。接收端在 `COMPLETE_ACK` 前比对。
- 续传时接收端已有部分数据，仍由最终整文件哈希兜底；发送端从 `ReadAt` 续读，
  不需要预扫描。
- 只有 relay manifest 需要 `chunk_sha256[]`（因为接收方可能异步、按块续传），
  由发送端在上传前顺序读一遍生成；这是异步兜底路径可接受的成本。

### 6.3 直连时序

```
S                                         R
|-- TCP connect (nexus/direct) ---------->|
|<============ TLS 1.3 双向认证 =========>|
|-- HELLO (offer, transferID) ----------->|
|<-- HELLO_ACK (accept, resume?) ---------|
|<-- SEALED RESUME (if R 已有部分) --------|
|-- SEALED CHUNK(0) --------------------->|
|<-- SEALED ACK(0) -----------------------|
|   ... 窗口 8，乱序 ACK ...              |
|-- SEALED COMPLETE(sha256) ------------->|
|<-- SEALED COMPLETE_ACK(ok) -------------|
|-- TLS close --------------------------->|
```

- 发送端不等待每个 ACK 才发下一块；窗口 8 块 / 2 MiB，收到 ACK 释放窗口。
- 接收端 `WriteAt` 成功后 ACK；持久化用批量 fsync（默认每 8 块或 1s），
  避免 256 KiB 一块就 fsync 的吞吐灾难。崩溃恢复时对已完成块重新哈希，
  与 `chunks.sha256` 中记录的“接收时哈希”比对，撕裂的块标记 missing 重传。
  ACK 丢失导致重传是幂等的（同 idx 覆盖写）。
- 超过 3 次 NACK 或 30s 无进展 → 失败并按回退阶梯换传输重试（保留已完成块）。
- 空闲 60s 发 PING；90s 无 PONG 断连。

### 6.4 传输选择与回退阶梯

```
1. loopback     同机多实例/测试（不作为产品路径）    延迟 ~0
2. nexus        设备在线且覆盖网可达                最低
3. direct TCP   配对记录里有 endpoint，且端口可达   低
4. relay drop   HTTPS 可达（quicktunnel/自托管）    秒级~分钟级
```

- 选择顺序可由配置覆盖（`transport.prefer`），但**加密强度不降级**。
- 每一级有独立超时：TCP 3s、TLS 5s、HELLO 5s；失败记录原因，继续下一级。
- relay 模式是异步的：发送端上传完即可退出；接收端通过长轮询/下次启动拉取。
- 同一 transfer 跨传输重试时，transferID 与 chunk 哈希不变，已完成的 chunk 不重传。

### 6.5 nexus 适配

- 只依赖 nexus 的 **JSON 输出/本地 socket**，不 import 其内部包，避免耦合。
- 约定：
  - `nexus ls --json` → `[{id,name,addr,online,...}]`
  - `nexus connect --json <id> --port <p>` → 在 stdout 返回 `{"addr":"host:port"}` 或直接代理 stdin/stdout
  - `nexus publish --json --name gopaste --port <p>` → `{"url":...}`
- 若实际 CLI 不同，W-11 在 `internal/transport/nexus` 内做适配；契约测试用假 `nexus` 脚本。
- nexus 的设备 ID **不是**信任锚；TLS 钉扎始终以 gopaste DeviceID 为准。
- nexus 不可用时返回 `ErrUnavailable`，上层静默降级，不向用户报错（除非用户显式指定 `--via nexus`）。

### 6.6 Relay HTTP API（零知识信箱）

所有请求 HTTPS；若部署在 quicktunnel 后，TLS 可在反代终止，但 **payload 已是 ECIES 密文**，
服务端/反代仍不可读。`Authorization: Bearer <token>` 仅在 `auth=token` 时要求。

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/v1/drops` | 创建 drop：`{id,mailbox,size,ttl_seconds,burn_after_read}` → `{upload_token,delete_token,expires_at}` |
| PATCH | `/v1/drops/{id}` | 追加密文，`Upload-Offset: N`，body 为分片；返回新 offset |
| POST | `/v1/drops/{id}/commit` | `{size,sha256}`，校验总大小后置 `ready` |
| HEAD | `/v1/drops/{id}` | 返回 `Content-Length`、`X-Expires-At`、`X-State` |
| GET | `/v1/drops/{id}` | 下载密文，支持 `Range`；`burn_after_read` 完成后删除 |
| DELETE | `/v1/drops/{id}` | `Authorization: Bearer <delete_token>` |
| GET | `/v1/mailbox/{tag}?wait=25&after=<ms>` | 长轮询新 drop 元数据；超时返回空 |
| POST | `/v1/pair/sessions` | 短码会合（可选） |
| GET | `/v1/healthz` | 存活/版本 |

- **创建**：`id` 由客户端生成（16B 随机，32 hex），服务端校验格式并拒绝重复；
  `mailbox` 是 64 hex 或空（链接模式），计算方式：
  `hex(HMAC-SHA256(key=recipient_x25519_pub, msg="gopaste mailbox v1"))`，
  发送端与接收端各自计算，服务端只当不透明标签；`size` 必须 ≤ `max_drop_bytes`；
  TTL 被 clamp 到 `[60s, max_ttl]`。
- **上传**：`PATCH` 必须从服务端返回的 `received` 连续追加；offset 不连续返回 `409`，
  客户端从 `HEAD`/错误响应里的 offset 续传（MVP 不支持空洞，简化磁盘分配）。
  服务端边写边算 SHA-256；`commit` 校验 `size` 与可选 `sha256`；未 commit 的 drop
  在 `upload_timeout`（默认 10 分钟）后由 janitor 删除。
- **下载**：`GET` 返回 `application/octet-stream`；`Range` 支持断点续传；
  只有 `state=ready` 可读；`burn_after_read` 在完整读取（或 `?consume=1`）后删除。
- **长轮询**：`mailbox` 是 HMAC 标签，服务端不知道设备身份；有新区块立即返回，
  无则挂起至多 25s；客户端退避 2s→10s。
- **配额**：全局 `max_total_bytes`，超限按 `expires_at` 最旧淘汰（tombstone + 删除）；
  每 IP/token 令牌桶限流；`413/429/507` 明确错误码。
- **默认认证**：`auth=token`；首次 `gopaste serve` 若 token 为空，生成 32B 随机 token，
  写到 `config.json`（0600）并在 stderr 打印一次（不写日志文件）；`auth=none` 仅允许
  绑定 `127.0.0.1`，否则启动拒绝，防止误暴露公网。
- **服务端不记录**：文件名、MIME、设备名、明文哈希；只存密文 SHA-256（可选，用于校验）。

### 6.7 quicktunnel

- `serve` 监听 `127.0.0.1:8787`，由 quicktunnel 反代到 `https://paste.example.com`；
  `public_url` 用于生成分享链接。
- quicktunnel 若终止 TLS，gopaste 的 drop 仍是 ECIES 密文；若要求端到端 TLS，
  可让 quicktunnel 做 TCP 透传（W-11 验证其能力）。
- 请求体上限、超时、WebSocket/SSE 支持需在 quicktunnel 侧确认；MVP 只用普通 HTTP +
  长轮询，不依赖 WebSocket。

### 6.8 超时、重试与错误码

| 场景 | 超时 | 重试 |
|---|---|---|
| TCP connect | 3s | 下一传输 |
| TLS handshake | 5s | 下一传输 |
| HELLO/ACK | 5s | 1 次 |
| 单 chunk 无 ACK | 30s | 重传 3 次 |
| relay PATCH | 30s | 指数退避 3 次 |
| 长轮询 | 25s | 立即重连 |
| 空闲会话 | 90s | 断开 |

内部错误码（wire/JSON `code`）：`bad_version`、`unauthorized`、`expired`、`quota`、
`hash_mismatch`、`disk_full`、`canceled`、`unsupported`、`internal`。
CLI 退出码：0 成功，1 通用错误，2 用法，3 网络，4 认证/信任，5 磁盘/配额，6 过期。

---

## 7. 剪贴板同步

### 7.1 数据模型

- 文本：UTF-8 `text/plain`，去尾部 NUL；最大 1 MiB。
- 图片：PNG `image/png`，最大 16 MiB；解码后像素上限 4096×4096（防解码炸弹）。
- 其他格式（HTML/RTF/文件列表）MVP 不传播，避免富文本注入。
- 每条 `Item` 计算 SHA-256；相同哈希在短时间窗口内不重复发送。

### 7.2 流程与回声抑制

```
本地 watcher ──Item(hash H)──▶ 去重(2s) ──▶ 发送到所有 trusted peers
远端 Item ──▶ 写入本地剪贴板 ──▶ 记录 (hash H, at now)
本地 watcher 再次看到 H ──▶ 2s 内且 hash 相同 ──▶ 忽略
```

- 2s 窗口可配；Windows 用 `GetClipboardSequenceNumber` 辅助；
- 写入远端内容时标记来源（内存 map，不写剪贴板注释）；
- 失败重试：剪贴板被其他进程占用时，最多 3 次、间隔 100ms；仍失败则丢弃并记日志；
- 不自动“回车/打开链接”；图片只写 PNG，不写 HTML。

### 7.3 平台后端

| 平台 | 读 | 写 | watch | 实现 |
|---|---|---|---|---|
| Windows | `OpenClipboard/GetClipboardData` | `SetClipboardData` | `AddClipboardFormatListener` + 消息窗口 | `syscall`/`x/sys/windows`，无 CGO |
| Linux Wayland | `wl-paste --no-newline` / `wl-paste -t image/png` | `wl-copy` | `wl-paste --watch <cmd>` 或 300ms 轮询 | 子进程；检测 `WAYLAND_DISPLAY` |
| Linux X11 | `xclip -selection clipboard -o` | `xclip -selection clipboard -i` | `clipnotify` 或 500ms 轮询 | 子进程；检测 `DISPLAY` |
| Android | Kotlin `ClipboardManager` | 同上 | 前台服务/分享入口 | gomobile 回调，W-14 |
| 无头/不支持 | 返回 `ErrUnavailable` | 同左 | noop | CI/服务器 |

- Windows 图片：读取 `CF_DIB`/`CF_DIBV5`，在 `clipboard/windows/dib.go` 转 PNG；
  写入时把 PNG 转 24/32bpp DIB；纯 Go，不依赖 GDI+。
- Linux 子进程路径可配置（`clipboard.wl_copy` 等）；找不到工具则禁用图片并警告一次。
- 剪贴板内容不写日志；预览只存前 120 字符（本地 DB，可关闭）。

### 7.4 限制

- Android 10+ 后台读剪贴板受限：只在应用前台/分享时读取；后台发送用通知/手动触发。
- 大图/大文本自动降级为文件传输（提示用户）。
- 剪贴板历史默认保留 24h，可在设置关闭；`pinned` 项不自动清理。

---

## 8. 文件传输

### 8.1 分块

- 固定 **256 KiB**（262144 B）；最后一块可短；空文件为 1 块 0 字节。
- 每块 SHA-256（32B）；整文件 SHA-256 在发送/上传过程中流式计算。
- 块大小写入 HELLO/manifest；接收端校验必须是 64 KiB..1 MiB 且能整除（最后一块除外）。
- 上限：单文件默认 10 GiB；块数上限 1,000,000（防 manifest 膨胀）。

### 8.2 Manifest

设备模式/链接模式的 manifest 在 drop 中加密；直连模式通过 HELLO 传递
`name/mime/size/chunk_size/chunk_count`，`COMPLETE` 再核对整文件哈希。
manifest 字段：

```json
{
  "v": 1,
  "kind": "file",
  "name": "report.pdf",
  "mime": "application/pdf",
  "size": 12345678,
  "chunk_size": 262144,
  "chunk_count": 48,
  "sha256": "<64hex>",
  "chunk_sha256": ["<64hex>", "..."],
  "sender_name": "laptop",
  "created_at": 1760000000000,
  "expires_at": 1760086400000
}
```

- manifest 本身有长度上限（默认 8 MiB）。MVP 单文件上限 10 GiB → 最多约 4 万块，
  hex 哈希列表约 2.6 MB，可接受；超过 8 MiB 直接拒绝并提示降低单文件上限。
- 接收端先校验 `size/chunk_count` 一致性，再分配稀疏文件。

### 8.3 调度与流控

- 发送端：窗口 8 块（2 MiB）在途；收到 ACK 前进；NACK 重排到队首。
- 接收端：单 writer 串行 `WriteAt`；ACK 前不强制每块 fsync，默认批量 fsync
  （每 8 块或 1s），崩溃恢复用块哈希校验。
- 背压：接收端 `ACK` 即信用；窗口满时发送端阻塞，不无限缓冲。
- 乱序：允许 ACK 乱序；接收端用 bitmap 记录完成块。
- 取消：任一方 `CANCEL` → 关闭会话、删除临时文件（可配保留 24h 供续传）。

### 8.4 续传

- 本地 `chunks` 表记录每块 `state`（missing/inflight/done/bad）与哈希；
- 重连后接收端发 `RESUME` 区间（合并连续 missing 为 `[start,end)`）；
- 发送端只发 missing 区间；已 done 的块不重读（除非文件 mtime/size 变化 →
  重新计算整文件哈希，不一致则要求全量重传）；
- 进程崩溃：启动时扫描 `state=transferring` 的 transfer，校验临时文件大小/块哈希，
  标记可续传；超过 TTL 则清理；
- **同传输重连续传**：nexus/direct 会话断开后按同一 transferID 重连，接收端发
  missing 区间，发送端只补缺块。
- **跨传输切换**（nexus→relay）：接收端已完成的块保留，但 relay 需要一个完整的
  drop 容器（header+manifest+按序 chunk），MVP **不做**“把直连已发块拼进 relay 容器”。
  发送端会重新上传整个容器；接收端落盘时跳过已校验的块。这是有意的简化，
  避免密文偏移与块索引的复杂映射。
- relay 自身断点续传：上传按 drop 字节 offset（`PATCH` 连续追加）；下载先按
  `header_len + manifest_len` 一次性 Range 取回 header+manifest（最多 8 MiB），
  再按 chunk 偏移 Range 取块。

### 8.5 原子落盘与路径安全

- 临时文件：`<data>/tmp/<transferID>.part`，`0600`，目录 `0700`；完成后删除。
- 接收文件默认写到 `~/Downloads/gopaste/`（可配 `--out`）；先写
  `<name>.gopaste-part`，校验整文件哈希后 `fsync` + `rename` 到最终名；
  Unix 下再 `fsync` 父目录（Windows 无等价操作，跳过）；
- 文件名清洗：
  - 先把 `\` 与 `/` 都当分隔符取最后一段（不能只信 `filepath.Base`，跨平台语义不同）；
    拒绝空、`.`、`..`；
  - Windows 保留名（CON/PRN/AUX/NUL/COM1..9/LPT1..9）、结尾点/空格、`<>:"/\|?*` 替换为 `_`；
  - 长度截断到 200 字节（保留扩展名）；
  - Unix 打开最终文件用 `O_NOFOLLOW`；父目录已存在且是符号链接则拒绝；
  - 不自动创建多级目录（避免路径穿越）；同名冲突加 ` (1)` 后缀。
- 磁盘空间：接收前检查可用空间（`statfs`/`GetDiskFreeSpaceEx`）；不足返回 `disk_full`，
  不创建半文件。
- 权限：Unix `0600`（可配 0644）；Windows 默认继承用户目录 ACL。

---

## 9. 存储设计

### 9.1 本地目录

```
<data>/                         # Linux: ~/.local/share/gopaste
│                               # Windows: %LOCALAPPDATA%\gopaste
│                               # Android: app files dir
├── gopaste.db                  # SQLite (WAL)
├── gopaste.db-wal / -shm
├── identity.key                # KeyStore 封装后的 Ed25519+X25519 seed + LDK
├── config.json                 # 0600（可由 --config 覆盖）
├── tmp/                        # 临时 chunk，0700，启动/过期清理
├── clips/                      # 剪贴板历史（加密 blob，可选）
└── logs/                       # 可选，默认 stderr；不记录明文
```

服务端（`serve`）默认使用独立数据目录：

```
<server-data>/
├── relay.db
├── drops/<id>.bin              # 只有密文
└── tmp/
```

### 9.2 本地 SQLite schema

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA synchronous = NORMAL;

CREATE TABLE schema_migrations (
  version    INTEGER PRIMARY KEY,
  applied_at INTEGER NOT NULL
);

CREATE TABLE devices (
  id            TEXT PRIMARY KEY,          -- 64 hex fingerprint
  name          TEXT NOT NULL,
  platform      TEXT NOT NULL,
  ed25519_pub   BLOB NOT NULL,
  x25519_pub    BLOB NOT NULL,
  trust         TEXT NOT NULL,             -- pending|trusted|revoked
  sas_verified  INTEGER NOT NULL DEFAULT 0,
  paired_at     INTEGER NOT NULL,
  last_seen_at  INTEGER,
  last_addr     TEXT
);

CREATE TABLE pairing_sessions (
  id          TEXT PRIMARY KEY,            -- 16B hex
  role        TEXT NOT NULL,               -- initiator|responder
  state       TEXT NOT NULL,               -- waiting|handshaking|sas|confirmed|failed|expired
  token_hash  BLOB NOT NULL,
  code_hash   BLOB,
  peer_id     TEXT,
  created_at  INTEGER NOT NULL,
  expires_at  INTEGER NOT NULL
);
CREATE INDEX pairing_expiry ON pairing_sessions(state, expires_at);

CREATE TABLE transfers (
  id           TEXT PRIMARY KEY,           -- 32 hex
  direction    TEXT NOT NULL,              -- send|recv
  peer_id      TEXT REFERENCES devices(id),
  kind         TEXT NOT NULL,              -- text|image|file
  state        TEXT NOT NULL,              -- pending|offered|accepted|transferring|verifying|done|failed|canceled|expired
  name         TEXT,
  mime         TEXT,
  size         INTEGER NOT NULL,
  chunk_size   INTEGER NOT NULL,
  chunk_count  INTEGER NOT NULL,
  sha256       BLOB,
  transport    TEXT,                       -- loopback|nexus|direct|relay
  tmp_path     TEXT,
  created_at   INTEGER NOT NULL,
  updated_at   INTEGER NOT NULL,
  expires_at   INTEGER,
  completed_at INTEGER,
  error        TEXT
);
CREATE INDEX transfers_state ON transfers(state, updated_at);
CREATE INDEX transfers_peer  ON transfers(peer_id, created_at);

CREATE TABLE chunks (
  transfer_id TEXT NOT NULL REFERENCES transfers(id) ON DELETE CASCADE,
  idx         INTEGER NOT NULL,
  size        INTEGER NOT NULL,
  sha256      BLOB,                        -- 发送/relay：期望哈希；直连接收：收到后写入
  state       TEXT NOT NULL,               -- missing|inflight|done|bad
  attempts    INTEGER NOT NULL DEFAULT 0,
  updated_at  INTEGER NOT NULL,
  PRIMARY KEY (transfer_id, idx)
) WITHOUT ROWID;

CREATE TABLE clipboard_items (
  id          TEXT PRIMARY KEY,
  direction   TEXT NOT NULL,               -- in|out
  peer_id     TEXT REFERENCES devices(id),
  kind        TEXT NOT NULL,               -- text|image
  mime        TEXT NOT NULL,
  size        INTEGER NOT NULL,
  sha256      BLOB NOT NULL,
  preview     TEXT,                        -- 本地可选，≤120 chars
  blob_path   TEXT,                        -- clips/<id>.enc
  nonce       BLOB,                        -- 本地静态加密 nonce
  created_at  INTEGER NOT NULL,
  expires_at  INTEGER NOT NULL,
  pinned      INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX clipboard_created ON clipboard_items(created_at DESC);
CREATE INDEX clipboard_expiry  ON clipboard_items(expires_at);

CREATE TABLE settings (
  key        TEXT PRIMARY KEY,
  value      TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE audit (
  id      INTEGER PRIMARY KEY AUTOINCREMENT,
  at      INTEGER NOT NULL,
  kind    TEXT NOT NULL,                   -- pair|revoke|send|recv|expire
  peer_id TEXT,
  detail  TEXT
);
```

- JSON 字段（caps 等）不入库；需要时用独立列或 `settings`。
- `transfers.name/mime` 是本地明文元数据；若需要隐藏文件名，可后续加列级加密（非 MVP）。
- 剪贴板历史 blob 用本地静态密钥加密（见 §9.5）。

### 9.3 服务端 SQLite schema

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA synchronous = NORMAL;

CREATE TABLE schema_migrations (
  version    INTEGER PRIMARY KEY,
  applied_at INTEGER NOT NULL
);

CREATE TABLE drops (
  id                TEXT PRIMARY KEY,       -- 32 hex，客户端生成
  mailbox           TEXT,                   -- 64 hex 或 NULL
  size              INTEGER NOT NULL,
  received          INTEGER NOT NULL DEFAULT 0,
  state             TEXT NOT NULL,          -- uploading|ready|consumed|deleted
  sha256            BLOB,                   -- 密文哈希（可选）
  upload_token_hash BLOB NOT NULL,
  delete_token_hash BLOB NOT NULL,
  burn_after_read   INTEGER NOT NULL DEFAULT 0,
  created_at        INTEGER NOT NULL,
  expires_at        INTEGER NOT NULL,
  completed_at      INTEGER,
  downloaded_at     INTEGER,
  remote_addr       TEXT
);
CREATE INDEX drops_expiry   ON drops(state, expires_at);
CREATE INDEX drops_mailbox  ON drops(mailbox, created_at);
CREATE INDEX drops_state    ON drops(state, created_at);

CREATE TABLE pair_sessions (
  code_hash   BLOB PRIMARY KEY,
  created_at  INTEGER NOT NULL,
  expires_at  INTEGER NOT NULL,
  attempts    INTEGER NOT NULL DEFAULT 0,
  peer_addr   TEXT,
  payload     BLOB                          -- 可选：短码会合的加密握手信息
);
CREATE INDEX pair_expiry ON pair_sessions(expires_at);
```

- 服务端不建 devices 表；不认识设备身份。`auth=token` 只校验静态 token。
- `drops.id` 128 bit 随机，作为下载能力；`mailbox` 是 HMAC 标签，服务端无法反推设备。
- 文件路径 `drops/<id>.bin`；`received` 是已写入字节数，用于 `PATCH` 偏移校验。
- 删除：先删文件再删行（或事务后补偿）；janitor 启动时清理孤儿文件。

### 9.4 迁移、事务、清理

- 本地 `store.Open` 与 `relay/server.Open` 各自执行本库的 `schema_migrations`；
  迁移脚本内嵌（`//go:embed migrations/*.sql`），`PRAGMA user_version` 不单独用，统一走表。
- 单写连接：`db.SetMaxOpenConns(1)`；需要并发读时再开只读池；MVP 单连接足够。
- 每个块状态更新独立事务；`COMPLETE` 的“整文件完成”在一个事务里写 transfer 状态 + 审计。
- 本地 janitor：每 5 分钟清理过期剪贴板/取消的临时文件/`pending` 超时 transfer；
  启动时也跑一次。
- 服务端 janitor：每 30s 删除 `expires_at < now` 的 drop 与未 commit 超时的上传；
  每 10 分钟统计总大小，超配额按最旧过期淘汰。
- 长时间运行：SQLite WAL 定期 checkpoint（`PRAGMA wal_checkpoint(TRUNCATE)`）在空闲时执行。
- 时钟：服务端用 `clock.Clock` 注入，测试可快进；过期判断使用 `now >= expires_at`。

### 9.5 静态加密（本地）

- 身份密钥：KeyStore 封装（§5.6）。
- 剪贴板历史：每项随机 12B nonce，`key = HKDF(LDK, info="clipboard v1")`，
  `AES-256-GCM`；LDK 与身份 seed 一起封装在 `identity.key`（不单独落盘）。
- 传输临时 chunk：MVP **不加密**（仅 0600），完成后删除；理由：大文件加密写入会增加
  一倍 I/O，且本地磁盘威胁不在 MVP 范围。README/PLATFORMS 明确说明。
- 最终接收文件：明文写到用户指定目录（用户预期）。
- 服务端：只存密文；磁盘加密（LUKS/BitLocker）由部署方负责，文档建议开启。

---

## 10. 设备配对与信任

### 10.1 状态机

```
idle
 └─ BeginQR/BeginCode → waiting
      └─ peer connects → handshaking
           └─ TLS ok → sas (显示 6 位)
                ├─ 双方 confirm → confirmed → 写 devices(trusted)
                ├─ 任一方 reject → failed
                └─ 超时 120s → expired
```

- 配对会话不写 `devices` 直到 `confirmed`；失败清理内存与 pairing_sessions。
- 同一时间最多 3 个 pending 配对；每个 token 单次使用。
- `trust=pending` 只存在于内存/临时表，不参与自动同步。
- 已配对设备的 `last_addr` 在成功连接后更新（可关）。

### 10.2 QR / 短码

- **QR 裁决**：终端默认输出纯文本 URI，并探测 `qrencode` 子进程渲染 ANSI/PNG；
  移动端由 Kotlin 的 QR 库生成。Go 侧不自写 QR 编码器、不引入 QR 依赖。
  若终端无 `qrencode`，用户可复制 URI 到任意二维码工具。
- **配对的可达性假设**：配对阶段双方必须能通过 nexus/同 LAN 直连（QR 里带 endpoint）；
  relay 只做短码会合与端点交换，不提供 TLS 中继。若双方只能通过公网 relay 通信，
  先不配对，改用链接模式传一次文件；配对留到同网/nexus 可达时。
- 短码字符集：Crockford base32（去掉 I/L/O/U），8 位；显示为 `ABCD-EFGH`。
  输入时统一转大写、去连字符/空格；非法字符直接拒绝。
- 短码会合在 relay 上只传 `code_hash = SHA-256("gopaste pair v1" || normalizedCode)`；
  服务端 5 次失败锁定 10 分钟；成功后立即删除。
- 二维码里的 token 不进日志；URI 只在屏幕显示，不写 shell history（CLI 提示）。

### 10.3 撤销与设备丢失

- `gopaste devices revoke <fp>`：本地 `trust=revoked`，删除 X25519/Ed25519 记录；
  之后该设备的 TLS 钉扎/ECIES 均拒绝。
- 撤销是**本地**的：其他设备不知道；MVP 不做全局 CRL。
  丢设备时需在每台设备上撤销（文档写明）。
- 可选“撤销广播”：向所有 trusted peers 发 `REVOKE` 控制消息，best effort；
  收到后本地也标记 revoked。MVP 可在 W-15 加。
- 身份轮换：删除 `identity.key` 会生成新身份，所有配对失效；提供 `gopaste init --rotate`
  并二次确认。

---

## 11. CLI、配置与可观测性

### 11.1 CLI

```
gopaste init [--name NAME] [--rotate]
gopaste pair [--qr] [--code] [--addr host:port]
gopaste devices list|revoke <fp>
gopaste send <path...> [--to <fp|name>] [--via auto|nexus|direct|relay] [--out DIR]
gopaste recv [--watch] [--out DIR]
gopaste clip [--watch] [--send <text>]
gopaste serve [--config PATH]
gopaste status [--json]
gopaste doctor [--json]
```

- `send` 无 `--to` 时：只有一个 trusted peer 直接用；多个则交互选择/报错。
- `recv --watch`：监听 nexus/direct + 长轮询 relay，收到即落盘/写剪贴板。
- `status --json` 输出设备、传输、relay 健康，便于 nexus-ui 采集。
- 所有命令支持 `--config`、`--data-dir`、`--log-level`；`--json` 输出机器可读。
- 交互提示写 stderr，数据写 stdout；管道安全。

### 11.2 配置（JSON）

```json
{
  "device_name": "laptop",
  "data_dir": "",
  "listen": "127.0.0.1:0",
  "nexus": {
    "enabled": true,
    "bin": "nexus",
    "service": "gopaste",
    "timeout": "3s"
  },
  "relay": {
    "url": "https://paste.example.com",
    "token": "",
    "mailbox_poll": "2s",
    "upload_chunk": 1048576
  },
  "transport": {
    "prefer": ["nexus", "direct", "relay"],
    "tcp_timeout": "3s",
    "tls_timeout": "5s"
  },
  "clipboard": {
    "enabled": true,
    "watch": true,
    "max_text": 1048576,
    "max_image": 16777216,
    "echo_window": "2s",
    "history": "24h"
  },
  "transfer": {
    "chunk_size": 262144,
    "window": 8,
    "max_file": 10737418240,
    "idle_timeout": "90s"
  },
  "security": {
    "require_sas": true,
    "allow_link_drops": true,
    "min_tls": "1.3"
  },
  "server": {
    "addr": "127.0.0.1:8787",
    "public_url": "https://paste.example.com",
    "auth": "token",
    "max_drop": 2147483648,
    "max_total": 21474836480,
    "default_ttl": "24h",
    "max_ttl": "168h",
    "janitor": "30s"
  }
}
```

- 优先级：flag > 环境变量（`GOPASTE_*`）> config > 默认值。
- 校验失败启动即退出，打印具体字段；未知字段警告但不失败（向前兼容）。
- 密钥/token 不写 config 示例；`relay.token` 支持 `GOPASTE_RELAY_TOKEN`。
- 时间字符串用 `time.ParseDuration`；大小用字节整数。

### 11.3 日志与指标

- `log/slog` JSON（`--log-format json|text`）；字段：`ts,level,msg,transfer_id,peer,transport,bytes,err`。
- 脱敏：不打印 token、key、明文、完整路径（只 basename）；设备指纹前 8 位。
- 指标（内存计数器，`status --json`/`/metrics` 可选）：
  `transfers_total{state}`, `bytes_in/out`, `chunks_retransmit`, `relay_requests{code}`,
  `clipboard_events`, `active_sessions`。
- 服务端访问日志只记 method/path/status/bytes/耗时/远端 IP；不记 query 里的 mailbox
  （或只记前 8 位）。

### 11.4 退出码

| code | 含义 |
|---|---|
| 0 | 成功 |
| 1 | 通用错误 |
| 2 | 用法/配置错误 |
| 3 | 网络/传输失败 |
| 4 | 认证/信任失败（钉扎、SAS、token） |
| 5 | 磁盘/配额 |
| 6 | 过期/已消费 |

---

## 12. 错误处理与限流

- 错误分类：`ErrUnavailable`（可降级）、`ErrAuth`（不可降级）、`ErrQuota`、
  `ErrExpired`、`ErrCorrupt`、`ErrCanceled`。用 `errors.Is/As`，不靠字符串。
- 网络错误重试必须有上限与 jitter；认证错误立即停止并提示。
- relay 限流：
  - 每 IP：创建 drop 10/min、上传 100 MB/min、下载 200 MB/min；
  - 每 token：可配；
  - 超限返回 `429` + `Retry-After`；服务端不得因限流丢弃已 commit 的 drop。
- 资源上限：并发 session 32、每 session 窗口 2 MiB、manifest 8 MiB、
  剪贴板 16 MiB、单文件直连 10 GiB、relay 单 drop 2 GiB（默认）、
  服务端总配额 20 GiB（默认）。relay 上限小于直连是有意的，避免公网磁盘被塞满。
- 所有长度字段先验证再分配；JSON 解码用 `io.LimitReader`。
- panic 恢复：每个 session goroutine 顶层 recover，转成 `internal` 错误并断连；
  不让单次恶意输入打崩进程。

---

## 13. 测试策略

### 13.1 分层

| 层 | 内容 | 位置/命令 |
|---|---|---|
| 单元 | 帧编解码、HKDF/AEAD、chunk 状态机、路径清洗、TTL | `go test ./...` |
| 属性 | 任意分块/区间/乱序 ACK 不丢块；bitmap 往返 | `testing/quick` 或手写生成器 |
| Fuzz | 帧解析、manifest JSON、DIB 解析、QR URI、config | `go test -fuzz`（CI 限时 60s） |
| Golden | drop 容器字节、SAS 计算、协议 transcript | `testdata/*.golden` |
| 集成 | 两个 Engine + 内存 pipe；relay httptest；断点续传 | `go test ./internal/...` |
| 竞态 | 全部并发路径 | `go test -race ./...` |
| 端到端 | 真进程/真 TLS/真 SQLite；Windows/Linux/Android | CI + 手动 |
| 基准 | AES-GCM、SHA-256、loopback 吞吐、relay 上传 | `go test -bench` |

### 13.2 密码学/协议测试向量

- X25519：RFC 7748 §6.1 向量；
- HKDF-SHA256：RFC 5869 A.1/A.3；
- AES-256-GCM：NIST GCM 测试向量（至少 3 组）；
- Ed25519：RFC 8032 test 1/2；
- TLS exporter：不追求固定字节向量，测“双方导出相等 + 不同 transferID 不同 +
  不同连接不同”；SAS 固定输入 → 固定 6 位；
- 篡改矩阵：翻转 header/manifest/chunk/最后一个字节、交换 idx、截断、
  重放旧 drop，全部必须失败；
- 钉扎：错误指纹必须握手失败；正确指纹 + 错误 SAS 必须不落库；
- 续传：随机 kill 接收端，重启后只传 missing；最终哈希一致。

### 13.3 集成/端到端

- `testkit.PipeTransport`：用 `net.Pipe` 构造 `net.Listener`，跑**真 TLS 握手**，
  不 mock 密码学；
- `httptest.Server` 跑 relay；真实 SQLite 临时目录；
- 两进程 E2E：`go run ./cmd/gopaste serve` + 两个临时 data dir，互发文件/剪贴板；
- 故障注入：`net.Conn` 包装器在第 N 字节断开、延迟、丢包；磁盘满用 `-tags fault`；
- relay：过期、配额、burn-after-read、Range、长轮询、限流；
- Windows：GitHub Actions `windows-latest` 跑 `go test ./...`；剪贴板集成测试
  用 build tag `integration`，无交互桌面时 skip；
- Android：`GOOS=android GOARCH=arm64 go build ./...` + `go test -c` 编译测试二进制；
  emulator 上的 CLI 冒烟为 nightly/manual；W-14 的 AAR 由 Kotlin 单测覆盖。

### 13.4 性能目标（MVP 验收）

| 场景 | 目标 |
|---|---|
| 直连 LAN 大文件 | ≥ 80 MB/s（1 Gbps 网卡，AES-NI） |
| loopback | ≥ 200 MB/s |
| relay 上传 | 受限于上行；CPU 开销 < 20% |
| 剪贴板端到端延迟 | 同 LAN P95 < 300 ms |
| 1 GiB 文件内存峰值 | < 64 MiB（流式） |
| 启动 | < 200 ms（不含首次迁移） |
| 空闲内存 | < 40 MiB |

基准不达标不阻塞功能，但需记录并开 issue。

### 13.5 CI 矩阵

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.23.x' }
      - run: CGO_ENABLED=0 go build ./...
      - run: go vet ./...
      - run: go test -race ./...        # race 需要 CGO，仅测试用，不产出发布物
      - run: go test -run '^$' -fuzz=FuzzFrame -fuzztime=60s ./internal/wire
  windows:
    runs-on: windows-latest
    env:
      CGO_ENABLED: '0'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.23.x' }
      - run: go build ./...
      - run: go vet ./...
      - run: go test ./...
      - run: go build -o gopaste.exe ./cmd/gopaste
  android:
    runs-on: ubuntu-latest
    env:
      CGO_ENABLED: '0'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.23.x' }
      - run: GOOS=android GOARCH=arm64 go build ./...
      - run: GOOS=android GOARCH=arm64 go test -c -o /tmp/secure.test ./internal/secure
      - run: GOOS=android GOARCH=arm64 go build -o gopaste-android-arm64 ./cmd/gopaste
      - run: GOOS=linux GOARCH=arm64 go build -o gopaste-termux-arm64 ./cmd/gopaste
  cross:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        include:
          - { goos: linux,   goarch: amd64 }
          - { goos: linux,   goarch: arm64 }
          - { goos: darwin,  goarch: arm64 }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version: '1.23.x' }
      - run: CGO_ENABLED=0 GOOS=${{ matrix.goos }} GOARCH=${{ matrix.goarch }} go build ./...
```

- 发布物/交叉编译全部 `CGO_ENABLED=0`；`modernc.org/sqlite` 纯 Go，已验证三目标。
- 唯一例外是 `test` job 的 `-race`：race detector 需要 CGO，只用于测试，不产出发布物。
- Windows job 的剪贴板集成测试默认 skip；发布前在真实 Windows 桌面手动跑一次。
- Android job 先保证 core/CLI 可编译；W-14 增加 `gomobile bind` job（需 Android SDK/NDK）。
- 依赖缓存：`actions/setup-go` 自带 module cache；`go.sum` 必须提交。

### 13.6 三平台验收

见 `docs/PLATFORMS.md`（随本设计创建）：Windows/amd64 全功能；Android/arm64 先 CLI、
后 APK；Linux/amd64 开发+服务端。每次发布记录实际测试设备/系统版本。

---

## 14. 跨平台设计

### 14.1 支持矩阵

| GOOS/GOARCH | 级别 | 剪贴板 | 文件 | relay | 备注 |
|---|---|---|---|---|---|
| windows/amd64 | 验收 | 原生 Win32 | ✅ | ✅ | 主要桌面目标 |
| android/arm64 | 验收 | Kotlin 壳 / Termux | ✅（CLI/分享） | ✅ | Termux 用 linux/arm64；核心验证 android/arm64 |
| linux/amd64 | 开发/自托管 | wl/xclip | ✅ | ✅ | `serve` 主目标 |
| linux/arm64 | 构建 | 同 Linux | ✅ | ✅ | VPS/树莓派 |
| darwin/arm64 | best effort | 暂 noop | ✅ | ✅ | 不阻塞验收 |

### 14.2 build tags

- `//go:build windows`：Win32 剪贴板、DPAPI、路径规则；
- `//go:build linux && !android`：Wayland/X11 子进程；
- `//go:build android`：Kotlin 回调桥（无 cgo）；注意 Go 的 `android` 同时满足 `linux` tag，
  所以 Linux 实现必须显式排除 `android`；
- 其他平台：`noop` 剪贴板 + `file-0600` KeyStore（警告）。

### 14.3 Windows 细节

- 剪贴板：`OpenClipboard(NULL)` → `GetClipboardData(CF_UNICODETEXT/CF_DIB)`；
  写：`EmptyClipboard` → `GlobalAlloc(GMEM_MOVEABLE)` → `SetClipboardData`；
  监听：创建 message-only window，`AddClipboardFormatListener`，消息循环在独立 goroutine
  （`runtime.LockOSThread`）。无 CGO，使用 `syscall.NewLazyDLL` 或 `x/sys/windows`。
- DIB→PNG：解析 `BITMAPINFOHEADER`（含 BI_RGB/BI_BITFIELDS、32/24/16/8bpp），
  处理自底向上行序、4 字节对齐；PNG 用 `image/png`。
- 路径：保留名/尾点/非法字符清洗；长路径（>260）用 `\\?\` 前缀；
- 服务/开机自启：MVP 不做 Windows Service；提供“启动文件夹”快捷方式文档。

### 14.4 Linux 细节

- Wayland 优先（`WAYLAND_DISPLAY`），否则 X11（`DISPLAY`）；都没有 → noop；
- 子进程：`wl-paste`/`wl-copy`/`xclip`；每次读取有 2s 超时；输出限制大小；
- 图片 MIME 用 `-t image/png`；文本用 `--no-newline` 防止加换行；
- `wl-copy`/`xclip` 需要常驻进程持有 selection，不能写完立即 kill；Go 侧保留子进程句柄，
  下次写入前替换；
- 无头服务器 `serve` 不初始化剪贴板，避免依赖；
- 文件权限/`O_NOFOLLOW`/`rename` 语义按 POSIX。

### 14.5 Android 两阶段

**阶段 A（W-14a，验收最低线）**：Termux CLI。Termux 是 Android 上的 Linux 用户态，
实际发布 `GOOS=linux GOARCH=arm64` 静态二进制；同时用 `GOOS=android GOARCH=arm64`
编译核心，提前发现 Android 构建标签/API 差异。剪贴板通过
`termux-clipboard-get/set`（若存在），否则 noop；文件通过共享目录；
relay/直连全功能。CI 两个 GOOS 都编译。

**阶段 B（W-14b，APK）**：

- Go core 用 `gomobile bind` 生成 AAR；Kotlin/Java 壳提供：
  - `ClipboardManager` 读写/监听（前台 + 分享 Intent）；
  - 前台服务（`FOREGROUND_SERVICE_DATA_SYNC`）保持 relay 长轮询；
  - `ContentResolver` 处理分享文件，复制到 app cache 后交给 Go；
  - 通知栏“发送到 <device>”。
- Go 侧只暴露小接口：

```go
// mobile 包（gomobile 友好，避免复杂类型）
type Bridge struct{}
func (b *Bridge) Start(dataDir, configJSON string) error
func (b *Bridge) SendFile(path, peer string) (string, error)
func (b *Bridge) SendText(text string) error
func (b *Bridge) SetClipboardCallback(cb ClipboardCallback)
func (b *Bridge) Devices() string // JSON
func (b *Bridge) Stop()
```

- 后台限制：Android 10+ 不能后台读剪贴板；APK 以后台服务收文件/通知为主，
  剪贴板发送靠用户在前台/分享触发。
- 权限：网络、前台服务、通知、读取分享 URI（`READ_MEDIA_*` 视版本）。

### 14.6 交叉编译注意

- 纯 Go（`CGO_ENABLED=0`）；`modernc.org/sqlite` 已验证 windows/amd64、android/arm64；
- `os/user` 在交叉编译时可能走纯 Go 实现，避免依赖 cgo；
- 时间/路径/换行不假设平台；测试覆盖 `\` 与 `/`；
- 文件锁：SQLite 自带；不要用 `flock`（Windows 不支持）。

---

## 15. 决策复核（D1-D3）

### 15.1 D1：E2E 优先，服务器不可读 —— 维持

- 直连：TLS 1.3 双向认证 + 钉扎；应用层 AES-256-GCM；
- relay：ECIES 密文 drop，服务端无密钥；
- 服务端不存文件名/MIME/明文哈希；日志脱敏；
- 残余风险：流量分析（大小/时间/mailbox 标签）、服务器拒绝服务/删除数据。
  这些不影响机密性，README 会写明。
- **细化**：TLS 1.3 是身份与密钥交换层，业务帧再做 AES-GCM，确保 D1 的算法承诺
  不被 Go 的 cipher 选择（ChaCha20）破坏。

### 15.2 D2：时效自动过期 —— 维持并细化

- 默认 TTL：剪贴板 24h（历史）/ 单次 10min；文件 drop 24h；服务端硬上限 7d；
- 双方都检查：发送端写入 `expires_at`，接收端解密后再次检查；服务端按自己的时钟清理；
- 过期后：服务端删除密文 + 行；本地删除临时文件/历史（`pinned` 除外）；
- `burn_after_read` 是 D2 的补充，默认关闭；
- 清理是 best-effort：崩溃/断电可能留下孤儿文件，启动 janitor 兜底；
- 不做“到期前提醒”（MVP）。

### 15.3 D3：总览缺失 —— 提议新增

`00-overview.md` 标题写“复核总览 D1-D3”，但正文只有 D1、D2。为避免 W-02 骨架
在关键平台上返工，本设计提议：

> **D3：单二进制、`CGO_ENABLED=0`、纯 Go 存储（`modernc.org/sqlite`），
> windows/amd64 与 android/arm64 必须可构建；不依赖系统 SQLite、外部守护进程或 CGO 工具链。**

理由：

- Windows 用户不应安装 MinGW；Android 交叉编译不应依赖 NDK；
- `modernc.org/sqlite` 在 go1.23.1 下三目标交叉编译通过（本地探针，2026-12-13）；
- 代价：SQLite 性能略低于 CGO 版、二进制增大（约 10 MB）；对本产品可接受；
- 备选：`mattn/go-sqlite3`（需 CGO，违反跨平台验收）或 bbolt（无 SQL，issue 要求 SQLite）。
- **例外**：W-14 的 `gomobile bind` 生成 JNI 壳时需要 CGO；这是 Android 打包工具链的
  要求，Go core / 桌面 / CLI 仍保持 `CGO_ENABLED=0`。D3 的“可构建”指核心与 CLI。

**若协调者的 D3 是其他内容（例如“nexus 直传优先”），请以协调者为准；本设计的模块边界
不依赖该选择。** 这是本次评审最需要确认的一项。

### 15.4 新增技术裁决（ADR）

| ID | 裁决 | 备选 | 理由 |
|---|---|---|---|
| A1 | TLS 1.3 + SPKI 钉扎做直连握手 | Noise XX / 自研签名 ECDH | 标准库、审计充分、X25519+AES-GCM、exporter 可用 |
| A2 | 帧级 AES-256-GCM 二次封装 | 只依赖 TLS | 保证算法承诺、块级认证、可测试 |
| A3 | 异步 drop 用 ECIES | 服务端参与握手 | 接收方离线、服务器零知识 |
| A4 | 固定 256 KiB 分块 | CDC/4 MiB | 简单、移动友好、manifest 可控 |
| A5 | 控制消息 JSON + 数据二进制 | protobuf/CBOR | 零依赖、可调试；性能瓶颈在数据面 |
| A6 | 本地临时明文 + 0600，历史加密 | 全量静态加密 | MVP I/O 与复杂度；威胁模型明确 |
| A7 | relay 只做密文信箱，不做实时隧道 | WebSocket 透明转发 | 简单、quicktunnel 友好、零知识 |
| A8 | Android 先 CLI 后 APK | 一开始 gomobile | 降低 W-14 风险；CI 可先验收 |
| A9 | 短码只做会合，SAS 做认证 | PAKE（SPAKE2） | 不引入密码学依赖；40bit+限流+SAS 足够 |
| A10 | 终端 QR 用 URI/外部 qrencode | 内置 QR 编码库 | 少一个依赖；移动端由 Kotlin 生成 |

---

## 16. 里程碑映射

| 工作项 | 交付 | 主要文件/包 | 验收 |
|---|---|---|---|
| W-02 骨架 | go.mod、cmd、config、store 迁移、frame 编解码、接口空实现、CI、PLATFORMS | `cmd/gopaste`, `internal/{app,config,store,wire,secure,transport}`, `.github/workflows/ci.yml` | `go build/vet/test` 三平台绿 |
| W-10 E2E | 身份/证书、钉扎 TLS、exporter Sealer、ECIES、配对/SAS | `identity`, `secure`, `pairing` | 向量/篡改/钉扎测试；密钥不落盘检查 |
| W-11 传输 | nexus 适配、direct、relay server/client、长轮询、续传 | `transport/*`, `relay/*` | 直连+relay E2E；断网续传 |
| W-12 剪贴板 | Windows/Linux 后端、watcher、回声抑制、图片 | `clipboard/*`, `transfer` 小对象 | 双机文本/图片互通；无乒乓 |
| W-13 文件 | 分块/调度/续传/原子落盘/路径安全 | `transfer`, `store` | 10 GiB 中断续传；哈希一致 |
| W-14 移动 | Android CLI + gomobile AAR/Kotlin 壳/分享 | `mobile`, `clipboard/android`, `cmd` | android/arm64 CI；真机分享/接收 |
| W-15 e2e | 全链路、性能、故障注入、文档 | `testkit`, `docs` | 矩阵全绿；基准达标 |

- W-02 必须先把 `docs/PLATFORMS.md` 与 CI 落地，后续每个 W 都跑同一矩阵。
- W-10 之前不写业务 UI；CLI 足够验收。

---

## 17. 风险与开放问题

| # | 风险/问题 | 影响 | 缓解/需要确认 |
|---|---|---|---|
| Q1 | nexus 实际 API 未知（CLI 参数/JSON 字段/是否支持双向流） | W-11 阻塞 | 先做适配层 + 假 CLI 契约测试；请协调者给 nexus 接口样例 |
| Q2 | quicktunnel 是否支持长轮询/大请求体/流式上传 | relay 兜底体验 | MVP 用 PATCH 分片 + 普通 HTTP；必要时直连 VPS |
| Q3 | Android 10+ 后台剪贴板限制 | “无感同步”不可达 | 以前台服务/分享入口为主；文档写明 |
| Q4 | “密钥不落盘”是否包括长期身份私钥 | 安全评审分歧 | 本设计：长期密钥经 OS keystore 封装落盘；会话密钥绝不落盘。若要求严格零落盘，需每次启动重新配对 |
| Q5 | D3 缺失 | 骨架选型 | 提议 D3（§15.3），请协调者确认 |
| Q6 | Linux 无 keyring 时的 KeyStore | 身份密钥保护弱 | 默认 0600 + 警告；支持口令模式 |
| Q7 | relay 默认开放上传的滥用风险 | 磁盘/带宽 | 默认 `auth=token`（首次 `serve` 生成）；限流/配额/TTL |
| Q8 | 大文件 manifest 体积（4 万块 ≈ 2.6 MB） | 内存/传输 | 限制 10 GiB；后续可改 Merkle 树/按需哈希 |
| Q9 | Windows 剪贴板在 CI 无交互桌面 | 测试覆盖不足 | 真实桌面手动验收；纯逻辑单测覆盖 DIB/路径 |
| Q10 | SAS 6 位仅约 20 bit | 在线暴力？ | 配对会话 120s、3 次失败即取消、人工比对；短码模式 5 次锁定 |
| Q11 | 时间漂移导致误过期 | 传输失败 | 服务端时钟为准；直连允许 ±5min；TTL 下限 60s |
| Q12 | 同名文件覆盖 | 数据丢失 | 默认加后缀，不覆盖；`--force` 显式 |

---

## 18. 附录

### A. Drop 容器示例（伪代码）

```go
type dropHeader struct {
    Magic      [4]byte  // "GPDP"
    Version    uint8    // 1
    Flags      uint8    // bit0 link, bit1 burn
    HeaderLen  uint16
    Recipient  [32]byte
    Sender     [32]byte
    Ephemeral  [32]byte
    Salt       [16]byte
    DropID     [16]byte
    CreatedMS  int64
    ExpiresMS  int64
}

func NewDropWriter(w io.Writer, recipient, sender model.Peer,
    dropID [16]byte, m wire.Manifest, linkKey []byte) (*DropWriter, error) {
    var eph *ecdh.PrivateKey
    var shared []byte
    info := "gopaste drop v1" + fpRaw(recipient) + fpRaw(sender) + string(dropID[:])
    if linkKey != nil {
        shared = linkKey // 链接模式：FK 直接作为 IKM
        info = "gopaste link v1" + string(dropID[:])
    } else {
        eph, _ = ecdh.X25519().GenerateKey(rand.Reader)
        shared, _ = eph.ECDH(recipient.X25519)
    }
    salt := random16()
    kek := hkdf32(shared, salt, info)
    mk := hkdf32(kek, nil, "gopaste manifest v1")
    // 1) 写 header；2) seal manifest with random 12B nonce, AAD=header；
    // 3) 每块 ck=hkdf32(kek,nil,"gopaste chunk v1"+be64(i))，
    //    nonce=be64(i)+zero32，AAD=headerHash+be32(i)+final+be32(n)。
}

// WriteChunk 由调用方按 idx 顺序调用；只缓冲一个 chunk。
func (d *DropWriter) WriteChunk(idx int, p []byte) error { /* seal + write */ }
```

### B. HKDF 参数

| 用途 | secret | salt | info | 长度 |
|---|---|---|---|---|
| 会话 c2s | exporter | transferID | `gopaste c2s v1` | 32 |
| 会话 s2c | exporter | transferID | `gopaste s2c v1` | 32 |
| SAS | exporter | nil | `gopaste sas v1` | 8 |
| drop KEK（设备） | ECDH | random16 | `gopaste drop v1`+fp+id | 32 |
| drop KEK（链接） | FK | random16 | `gopaste link v1`+dropID | 32 |
| manifest | KEK | nil | `gopaste manifest v1` | 32 |
| chunk i | KEK | nil | `gopaste chunk v1`+be64(i) | 32 |
| 本地剪贴板 | LDK | nil | `gopaste clipboard v1` | 32 |

### C. 参考资料

- RFC 8446（TLS 1.3）、RFC 7748（X25519）、RFC 5869（HKDF）、
  RFC 5116（AEAD）、NIST SP 800-38D（GCM）、RFC 8032（Ed25519）；
- Go `crypto/tls`、`crypto/ecdh`、`crypto/ed25519` 文档；
- `modernc.org/sqlite`（纯 Go SQLite）；
- 舰队同类设计：`quicktunnel/docs/coordinator/00-overview.md`、
  `nexus-ui/README.md`（nexus CLI JSON 数据源）。

### D. 待协调者确认的 5 个问题

1. **Q5/D3**：是否采纳 §15.3 的 D3（CGO-free + 纯 Go SQLite）？若原意是别的 D3，请给出。
2. **Q1**：nexus 的稳定接口（`ls/connect/publish` 的 JSON 契约）能否提供样例/仓库？
3. **Q4**：长期身份私钥“OS keystore 封装落盘”是否满足“密钥不落盘”的评审口径？
4. **Q2**：quicktunnel 是否支持 PATCH 分片上传与 25s 长轮询？是否需要 TCP 透传模式？
5. **Q3/Q8**：Android 首版是否接受“CLI/Termux + 分享入口”作为 W-14 验收，
   还是必须直接交付 APK？10 GiB 单文件上限是否合适？

---

> 本设计刻意把“协议/密码/存储”写成可实现的具体形状，而不是原则性描述；
> 若评审只改默认值（TTL、窗口、大小），不影响接口与骨架。
