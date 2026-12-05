# singbox

面向 Linux 服务器的 `sing-box`（`>= 1.12.0`，Snell v5 需 `>= 1.14.0`）单文件节点与服务管理脚本（当前版本：`2.1.0`）。

本脚本专注于提供精简、确定性的服务端运维能力，内置独占文件锁、变更前配置语法校验、事务级原子替换与失败自动回滚机制，避免异常中断或无效配置导致服务不可用。

## 适用范围与运行环境

- **脚本版本**：`2.1.0`
- **内核要求**：`sing-box >= 1.12.0`；使用 Snell v5 协议时需 `sing-box >= 1.14.0`
- **支持架构**：`x86_64`（`amd64`）、`aarch64`（`arm64`）、`armv7l`（`armv7`）、`riscv64`、`loongarch64`（`loong64`）
- **Init 系统**：支持 `systemd`、`OpenRC`，亦可在无 Init 守护进程的容器环境中以前台进程及 PID 文件方式独立运行
- **包管理器与依赖**：自动识别 `apt-get`、`apk`、`dnf`、`yum`，按需安装 `bash`、`ca-certificates`、`curl`、`jq`、`tar`、`coreutils`（`sha256sum`、`base64`、`timeout`）、`util-linux`（`flock`）、`iproute2` / `iproute`（`ss`）及 `procps` / `procps-ng`

## 安装与执行

以 `root` 权限执行以下命令安装管理脚本至 `/usr/local/bin/s` 并进入交互界面：

```bash
(curl -LfsS https://raw.githubusercontent.com/haoch1/singbox/main/singbox.sh -o /usr/local/bin/s || wget -q https://raw.githubusercontent.com/haoch1/singbox/main/singbox.sh -O /usr/local/bin/s) && chmod +x /usr/local/bin/s && s
```

安装完成后，可通过命令 `s` 启动交互式管理菜单，或使用命令行参数直接执行特定操作。

## 支持协议与默认规格

| 协议类型 | 传输层 | 默认监听端口 | 最低核心版本 | 默认安全与参数规格 | 导出格式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VLESS** | TCP | `1080/TCP` | `1.12.0` | Reality + `xtls-rprx-vision`，默认 SNI 为 `www.bing.com` | `vless://` 分享链接 |
| **Shadowsocks 2022** | TCP / UDP | `8080/TCP、UDP` | `1.12.0` | `2022-blake3-aes-128-gcm`，自动生成 16 字节 Base64 密钥 | `ss://` 分享链接 |
| **AnyTLS** | TCP | `1080/TCP` | `1.12.0` | 内置 RSA-2048 自签名 TLS 证书（有效期 120 个月，`insecure=1`）与默认填充策略 | `anytls://` 分享链接 |
| **Snell** | TCP | `1080/TCP` | `1.14.0` | 固定采用 `version: 5` 协议规范，自动生成 64 位十六进制随机 PSK，服务端同时承载 TCP 与 UDP 转发 | `snell://` 分享链接及核心连接参数 |

### Snell v5 客户端配置参考

鉴于部分客户端对 `snell://` URI 协议头的解析支持尚不完备，在 Mihomo / Clash 等客户端中可直接参考以下 YAML 结构配置节点参数：

```yaml
- name: Snell-1080
  type: snell
  server: 1.2.3.4
  port: 1080
  psk: <64位十六进制PSK>
  version: 5
  udp: true
```

## 内核适配与核心特性

### 1. 默认配置规范（适配 sing-box 1.12+ / 1.14+）

脚本初始化生成的默认配置文件 `/usr/local/etc/sing-box/config.json` 严格遵循新版内核 Schema 约束：

- 显式声明 `local` 类型 DNS 服务器及解析策略 `prefer_ipv4`
- 显式指定 `route.default_domain_resolver` 为 `local`，消除新版内核下的弃用字段警告
- 出站保持最小化 `direct` 配置，入站节点均由管理元数据与事务流程统一编排

### 2. 核心安装包选择、校验与更新回滚

执行核心安装或升级时，脚本从官方 `SagerNet/sing-box` Releases 拉取目标版本（默认最新版本）：

- **智能选包与回退**：依据主机架构与 C 运行库环境（`glibc` / `musl`），优先下载无 CGO 依赖的静态通用包（`sing-box-<version>-linux-<arch>.tar.gz`）；若该构建缺失或校验异常，则自动回退尝试对应 `libc` 变体安装包
- **完整性校验与原子替换**：兼容大小写 SHA-256 摘要校验；下载解压后通过同目录临时文件配合 `mv -f` 原子替换 `/usr/local/bin/sing-box`
- **配置兼容性检查与服务热恢复**：核心文件替换完成后立即对现有 `config.json` 执行 `sing-box check` 校验；若更新前服务处于运行状态，将自动执行服务重启以应用新核心。校验或重启失败时自动回滚至原版本二进制文件，保障现网服务连续性

### 3. 事务化变更与系统集成

- **并发保护**：全部写操作与服务控制操作受 `/run/lock/singbox-manager.lock` 文件锁串行化保护，防止并发修改损坏状态文件
- **端口冲突检查**：在创建节点或修改端口前，同时核查当前内核活动监听套接字（`ss`）及 `config.json` / `nodes.json` 中的历史入站记录，按传输层（TCP / UDP）精确判重
- **事务原子性**：节点增删改及清空操作均先生成候选配置与元数据并执行核心校验，随后备份原状态并写入目标文件、刷新服务单元、触发热加载或重启；任一环节失败立即触发完整回滚
- **系统服务单元**：在 `systemd` 环境下配置 `After=network.target nss-lookup.target network-online.target` 与 `Restart=on-failure`（间隔 3 秒，`LimitNOFILE=1048576`）；在 OpenRC 环境下使用 `supervise-daemon` 托管并记录日志至 `/var/log/sing-box.log`

## 交互式菜单与命令行接口

### 交互菜单功能索引

| 序号 | 功能说明 | 序号 | 功能说明 |
| :--- | :--- | :--- | :--- |
| `[1]` | 添加节点（Vless / Shadowsocks 2022 / AnyTLS / Snell） | `[7]` | 停止 `sing-box` 服务 |
| `[2]` | 查看全部节点配置与连接凭据 / 分享链接 | `[8]` | 重启 `sing-box` 服务 |
| `[3]` | 修改现有节点名称、连接地址、监听端口或安全凭据 | `[9]` | 安装或升级 `sing-box` 核心 |
| `[4]` | 删除指定节点 | `[10]` | 更新管理脚本自身 |
| `[5]` | 清空全部节点并停止服务 | `[11]` | 执行完全卸载清理 |
| `[6]` | 启动 `sing-box` 服务 | `[0]` | 退出脚本 |

### 命令行参数

| 命令 | 说明 |
| :--- | :--- |
| `s` | 进入交互式管理界面 |
| `s --update` | 安装或更新 `sing-box` 核心至最新稳定版 |
| `s --update-script` | 更新管理脚本自身 |
| `s --version` / `s -v` | 输出当前脚本版本信息 |
| `s --help` / `s -h` | 输出命令行帮助信息 |
| `s --uninstall` | 执行完全卸载并清理相关文件 |

## 托管文件清单与卸载策略

脚本运行期间涉及以下系统路径：

| 文件路径 | 用途说明 |
| :--- | :--- |
| `/usr/local/bin/s` | 本管理脚本主程序 |
| `/usr/local/bin/sing-box` | `sing-box` 可执行核心文件 |
| `/usr/local/etc/sing-box/config.json` | `sing-box` 运行时入站、出站、路由与 DNS 配置文件 |
| `/usr/local/etc/sing-box/nodes.json` | 脚本维护的节点元数据文件 |
| `/etc/systemd/system/sing-box.service` | `systemd` 服务单元定义文件 |
| `/etc/init.d/sing-box` | `OpenRC` 服务初始化脚本 |
| `/var/log/sing-box.log` | 核心进程输出日志（OpenRC 及容器独立运行模式） |

执行卸载流程（菜单 `[11]` 或 `s --uninstall`）并通过二次确认后，脚本将依次停止并禁用服务、清理服务单元或进程文件、删除 `/usr/local/etc/sing-box` 配置目录、删除 `/usr/local/bin/sing-box` 核心文件，并移除 `/usr/local/bin/s` 自身，确保无托管文件残留。