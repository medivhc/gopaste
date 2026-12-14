# gopaste 跨平台支持矩阵

> 状态：设计基线（W-01）。实现随 W-02/W-10..W-15 更新本表。
> 相关设计：`docs/DESIGN.md` §13、§14。
> 原则：**CGO_ENABLED=0**；发布物是单个 Go 二进制（Android 另有 APK/AAR）。

## 1. 支持级别

| 级别 | 含义 |
|---|---|
| 验收（Tier 1） | 每个 W 的 CI 必须构建；发布前必须在真实设备上跑端到端 |
| 开发（Tier 2） | CI 构建 + 单元测试；作为开发/自托管环境 |
| 构建（Tier 3） | 只保证 `go build`，不承诺功能/验收 |
| 不承诺 | 可编译则保留，不为它阻塞发布 |

## 2. 矩阵

| GOOS/GOARCH | 级别 | 剪贴板 | 文件 | relay | nexus | 备注 |
|---|---|---|---|---|---|---|
| windows/amd64 | Tier 1 验收 | 原生 Win32（文本/PNG） | ✅ | ✅ | ✅ | 主要桌面目标；无 CGO |
| android/arm64 | Tier 1 验收 | 阶段 A：Termux 工具/noop；阶段 B：Kotlin 壳 | ✅ | ✅ | ✅ | Termux 用 linux/arm64；核心验证 android/arm64；见 §5 |
| linux/amd64 | Tier 2 开发/服务端 | Wayland/X11 子进程 | ✅ | ✅ | ✅ | `gopaste serve` 主目标 |
| linux/arm64 | Tier 3 构建 | 同 Linux | ✅ | ✅ | ✅ | VPS/树莓派；发布前可手动验 |
| darwin/arm64 | Tier 3 构建 | 暂 noop | ✅ | ✅ | ✅ | 不阻塞验收 |

## 3. 构建与检查命令

所有平台（交叉编译）：

```bash
export CGO_ENABLED=0
GOOS=windows GOARCH=amd64  go build ./...
GOOS=android GOARCH=arm64  go build ./...
GOOS=linux   GOARCH=amd64  go build ./...
GOOS=linux   GOARCH=arm64  go build ./...
GOOS=darwin  GOARCH=arm64  go build ./...
```

本机质量门：

```bash
CGO_ENABLED=0 go build ./...
go vet ./...
go test ./...
go test -race ./...        # race detector 需要 CGO，仅测试用，不产出发布物
```

Windows 产物：

```powershell
$env:CGO_ENABLED="0"
go build -o gopaste.exe ./cmd/gopaste
go test ./...
```

Android CLI 产物（Termux 用 linux/arm64；android/arm64 用于核心/APK 兼容检查）：

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 \
  go build -o dist/gopaste-termux-arm64 ./cmd/gopaste
CGO_ENABLED=0 GOOS=android GOARCH=arm64 \
  go build -o dist/gopaste-android-arm64 ./cmd/gopaste
```

Android APK/AAR（W-14 起）：

```bash
# 需要 Android SDK/NDK 与 gomobile；不进入桌面 CI 的必需路径
gomobile bind -target=android/arm64 -o dist/gopaste.aar ./mobile
```

## 4. 平台验收清单

### 4.1 Windows/amd64（Tier 1）

- [ ] `gopaste init` 生成身份；DPAPI 封装成功；重启后设备 ID 不变
- [ ] `gopaste pair` 扫码 + SAS 确认；重启后仍信任
- [ ] 文本剪贴板双向同步；无回声乒乓
- [ ] PNG 图片双向同步；大图降级为文件
- [ ] 1 GiB 文件发送/接收；中断后 `gopaste recv` 续传
- [ ] relay 断开时回退到直连；直连断开时回退到 relay（若配置）
- [ ] 路径清洗：`CON`、`a:b`、尾部点、同名文件
- [ ] 无管理员权限运行；不写系统目录

### 4.2 Android/arm64（Tier 1）

阶段 A（W-14a，CLI/Termux）：

- [ ] `adb push dist/gopaste-termux-arm64` 后在 Termux 可执行
- [ ] `GOOS=android GOARCH=arm64 go build` 在 CI 通过（核心兼容检查）
- [ ] `init/pair/send/recv` 可用；剪贴板在 Termux 工具存在时可用
- [ ] 通过 nexus/relay 与 Windows 互传文本和文件
- [ ] 后台/锁屏后 relay 长轮询恢复

阶段 B（W-14b，APK）：

- [ ] 分享 Intent 发送文本/文件到指定设备
- [ ] 前台服务接收文件并通知；点击打开
- [ ] Android 10+ 后台剪贴板限制下不崩溃、不承诺无感读取
- [ ] Keystore 封装身份；应用私有目录权限正确
- [ ] 无网络/无 relay 时给出可理解错误

### 4.3 Linux/amd64（Tier 2）

- [ ] `gopaste serve` 启动；`/v1/healthz` 正常
- [ ] relay drop 创建/上传/下载/过期/配额
- [ ] Wayland 与 X11 剪贴板各跑一次（可用 Xvfb/Weston）
- [ ] systemd 用户服务示例（文档）
- [ ] 无头模式不因缺少剪贴板工具而失败

### 4.4 构建级（Tier 3）

- [ ] linux/arm64、darwin/arm64 `go build ./...` 通过
- [ ] 不引入 CGO；`ldd` 无动态依赖（Linux 静态构建时）

## 5. Android 两阶段说明

| 阶段 | 形态 | 剪贴板 | 验收 |
|---|---|---|---|
| W-14a | `android/arm64` CLI（Termux/adb） | Termux API 或 noop | CI 编译 + 真机 CLI 冒烟 |
| W-14b | APK（gomobile AAR + Kotlin 壳） | Android ClipboardManager（前台/分享） | 真机分享/接收 + 通知 |

- Android 10+ 限制后台读剪贴板；不承诺“后台无感复制即同步”。
- 文件访问走 `ContentResolver`，Go 侧只拿临时文件路径；不申请全盘存储权限。
- 首版 APK 可不含开机自启；以前台服务 + 通知为主。

## 6. 平台差异与已知限制

| 项 | Windows | Linux | Android |
|---|---|---|---|
| 剪贴板文本 | CF_UNICODETEXT | wl-copy/xclip | ClipboardManager |
| 剪贴板图片 | CF_DIB/CF_DIBV5 → PNG | image/png | ClipData + URI |
| 监听方式 | 消息窗口 + 格式监听 | 子进程 watch | 前台服务/分享 |
| 身份密钥保护 | DPAPI | 0600 + 可选口令 | Android Keystore |
| 路径规则 | 保留名/非法字符/长路径 | `O_NOFOLLOW` | app 私有目录 |
| 后台常驻 | 启动文件夹（文档） | systemd 用户服务 | 前台服务通知 |
| 未实现 | Windows 服务 | 无 GUI 托盘 | 无 iOS |

## 7. CI 映射

| job | 平台 | 内容 | 阻塞发布 |
|---|---|---|---|
| `test` | ubuntu-latest | build/vet/test -race/fuzz | 是 |
| `windows` | windows-latest | build/vet/test + exe | 是 |
| `android` | ubuntu-latest | `GOOS=android GOARCH=arm64` build + 测试编译；`GOOS=linux GOARCH=arm64` Termux CLI | 是 |
| `cross` | ubuntu-latest | linux/arm64、darwin/arm64 build | 否（告警） |
| `android-apk` | W-14 增加 | gomobile bind + Gradle（可选） | W-14 起是 |

- 发布物/交叉编译 job 设置 `CGO_ENABLED=0`；`test` job 的 `-race` 与 W-14 的
  `gomobile bind` 是仅有的两个 CGO 例外（都不产出桌面发布物）。
- Windows 剪贴板集成测试用 build tag `integration`，无交互桌面时 skip；
  发布前人工在真实桌面跑 §4.1 清单。

## 8. 发布门（每个 W 合并前）

1. `go build ./...`、`go vet ./...`、`go test ./...` 本机通过；
2. CI 的 `test` + `windows` + `android` 三个 job 绿；
3. 涉及的 Tier 1 平台完成对应验收清单；
4. 本文档更新“最近验证”日期与设备/系统版本；
5. 不 push main；分支 PR 标题带 W-xx。

## 9. 最近验证记录

| 日期 | 平台 | 内容 | 结果 |
|---|---|---|---|
| 2026-12-13 | linux/amd64（go1.23.1） | `modernc.org/sqlite v1.64.0` 纯 Go 交叉编译探针：windows/amd64、android/arm64、linux/amd64 | 通过 |
| 2026-12-13 | — | W-01 设计评审；尚无应用代码/CI | 设计基线 |
