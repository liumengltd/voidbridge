# 虚桥穿透 VoidBridge

Cloudflare Tunnel 的可视化管理端。把 cloudflared 的下载、登录、隧道创建、DNS 绑定、
开机自启和在线更新收进一个界面；一份后端，四种外壳：命令行、飞牛 fnOS 应用、
Windows / macOS 桌面端。

> **本仓库只做分发，不托管源码。**
> 这里只有这一份 README，没有任何代码；安装包都在本仓库的 **Releases** 里。
> 需要源码请另行联系作者，不要在本仓库提 PR / Issue。

---

## 能做什么

| 能力 | 说明 |
|---|---|
| cloudflared 管理 | 检测 / 下载 / 升级，按平台与架构选包；已存在则复用 |
| 账号授权 | Cloudflare Token 或证书登录，凭据加密落盘；新账号可从远端拉取已有隧道与路由 |
| 隧道 | 新建、查看连接数与状态、启动 / 停止、删除 |
| 域名绑定 | 在 Cloudflare DNS 里创建或更新指向隧道的记录 |
| 访问保护 | 外部 API / MCP 默认不启动，需在「API / MCP」页面手动启动；启动前强制设置访问密钥（仅展示一次、不再回显，可重置）；已配置密钥后随应用启动自动开启，可手动「禁用 API / MCP」阻止自动启用，禁用后可点「启用服务」一键解除并启动；启动后外部请求必须携带密钥 |
| 开机自启 | Windows / macOS / Linux 各自用系统原生机制 |
| 在线更新 | 双源（Gitee 主 + GitHub 备）检查，自动下载替换并重启 |
| 配置备份 | WebDAV / S3 兼容存储，AES-256-GCM 加密打包，可一键恢复 |
| 双向同步 | 备份驱动也可作为两台机器之间的配置同步通道 |
| AI Agent 接口 | 内置 MCP 服务（HTTP `POST /mcp` 默认关闭，需在页面启动并携带访问密钥；`voidbridge mcp` stdio 直接访问本机数据），AI 客户端可管理账号、隧道、路由、边缘安全与日志 |

---

## 下载

所有安装包都在 **[Releases](../../releases)** 页，按平台选：

| 平台 | 典型文件 | 说明 |
|---|---|---|
| Windows 10/11 x64 | `VoidBridge-<版本>-windows-x64-setup.exe` | 安装包，可选「为所有用户安装」或「仅为我安装」（后者无需管理员权限） |
| Windows 10/11 x64 | `VoidBridge-<版本>-windows-x64.zip` | 便携版，解压即用，不需要管理员权限 |
| Windows 11 arm64 | `VoidBridge-<版本>-windows-arm64-setup.exe` | ARM64 安装包，可选「为所有用户安装」或「仅为我安装」（后者无需管理员权限） |
| Windows 11 arm64 | `VoidBridge-<版本>-windows-arm64.zip` | ARM64 便携版，解压即用 |
| Linux x64 | `voidbridge_<版本>_amd64.deb` | Debian / Ubuntu，装到 `/usr/lib` |
| Linux x64 | `voidbridge-<版本>-linux-amd64.tar.gz` | 便携版，解压后直接运行 |
| Linux arm64 | `voidbridge_<版本>_arm64.deb` | Debian / Ubuntu（aarch64），装到 `/usr/lib` |
| Linux arm64 | `voidbridge-<版本>-linux-arm64.tar.gz` | 便携版（aarch64），解压后直接运行 |
| macOS x64 / arm64 | `VoidBridge-<版本>-macos-universal.dmg` | 通用包（Intel 与 Apple Silicon 通用），拖进 `Applications` |
| 飞牛 fnOS x86 | `VoidBridge-<版本>-x86-bundled.fpk` | 应用中心「手动安装」，仅 x86_64，已内置 cloudflared |
| 飞牛 fnOS ARM | `VoidBridge-<版本>-arm-bundled.fpk` | 应用中心「手动安装」，仅 aarch64，已内置 cloudflared |
| 飞牛 fnOS 双架构 | `VoidBridge-<版本>-all-bundled.fpk` | 应用中心「手动安装」，单包同时含 x86_64 + aarch64，按设备架构自动选择，已内置 cloudflared |

> 具体文件名以 Releases 里的实际资产为准。每个版本都会同时发布到 GitHub 与 Gitee，
> 两边的包完全相同，国内下载走 Gitee 更快。

---

## 快速上手

1. 装好并启动程序（桌面端会自动开窗口；命令行 / fnOS 版用浏览器打开下面这个地址）。
2. 打开 `http://127.0.0.1:20129`（只监听本机回环，不对外暴露）。
3. 按向导走：填 Cloudflare 账号 → 授权 → 建隧道 → 绑域名 → 启动。
4. 在「状态」页确认隧道连接正常，域名能访问即完成。

fnOS 用户：装好后在应用中心里启动，再从同一网络的浏览器访问 `http://<NAS 地址>:20129`。

---

## 升级与回滚

- 程序会检查 Releases 里的新版本；发现新版可直接在界面里下载替换并重启。
- Gitee 与 GitHub 互为备份：一边限流或不可达时自动换另一边，并取两边的**最高版本**。
- 升级前建议在「配置」页做一次备份（云端或本地）。升级出问题时可用备份恢复。

---

## 支持

- 提问请附上版本号（界面「关于 / 状态」页可见）、操作系统与现象描述。
- 本仓库只是分发通道，没有源码、没有构建脚本，也不接受代码贡献。
