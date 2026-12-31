# Route64 + Mihomo：Codex Windows 部署手册

> 无密钥、可转发版｜2026 年 12 月 31 日

## 1. 任务目标

你是本机 Codex。根据用户自己下载的 Route64 WireGuard 配置，在其 Windows 电脑部署 Mihomo，实现按域名与目的 IP 的可控分流、独立 IPv4/IPv6 出口与托盘式简单控制。先分阶段验证，再启用自动连接；不使用他人账户，不绕过服务限制，不变更未经授权的网络。

## 2. 先取得用户自己的输入

让用户登录 https://manager.route64.org/，选可用地区与合适节点，开通独立免费 IPv6 tunnelbroker；如果需要 IPv4，再选官方 Static IP、IPv4 /32、Routed 模式、WireGuard，并确认实际价格及续期。下载每个隧道对应的 .conf 至用户本机。不要提前支付、开通收费资源或切换网络。

每份 .conf 都必须作为独立的完整参数来源，而不只是替换密钥。必须以该账户下载文件为准：Interface.Address（分配 IP 和前缀）、Interface.PrivateKey、Peer.PublicKey、Peer.Endpoint（服务器地址与端口）、Peer.PresharedKey（若存在）、Peer.AllowedIPs、MTU、DNS、PersistentKeepalive（若存在）。公钥不是密码，但也不要混用其他账户的 peer；同一设备组不要重复使用一份密钥。

配置文件和工作目录限本机访问：禁止把真实密钥、PSK、完整 .conf、完整 YAML、真实出口 IP 或环境变量发送到聊天、GitHub、第三方模型、日志或截图。只允许 Codex 在用户授权的本机范围内处理；若工具会回显文件内容，使用本机自动解析并生成 YAML，只输出字段存在性与脱敏摘要。

## 3. 安装与配置

从官方 release https://github.com/MetaCubeX/mihomo/releases 获取与 Windows 架构匹配的稳定版本，官方 SHA256 可用时比对；核对版本与来源。不要运行来源不明的安装脚本。以前测试通过的版本为 v1.19.36，新版本须重新验收。安装路径可为 Program Files 下的独立目录，二进制和配置须限制普通用户写入，配置含密钥，权限仅限账户及必要管理员/SYSTEM。

采用 Mihomo 内置 WireGuard outbound，不再并行启动系统 WireGuard 隧道。为 v4 与 v6 分别建立节点，例如 R64-IPv4、R64-IPv6。如果只有 v6，明确 IPv4 的处理方式，由用户确认，不谎称完整双栈。

转换字段：Address → ip（IPv4）/ ipv6（IPv6），按当前 Mihomo 文档要求处理前缀；PrivateKey → private-key；Peer.Endpoint 拆成 server/port（IPv6 endpoint 注意方括号）；PublicKey → public-key；PSK → pre-shared-key；MTU → mtu；PersistentKeepalive → persistent-keepalive；启用 UDP。优先采用服务商完整原始出口配置，按官方文档确认 allowed-ips 对应地址族和 peer，流量分流由 Mihomo rules 负责，不能把原先 Windows 路由的 AllowedIPs 巨表机械套用。

参考 WireGuard 语法（含官方转换示例）：https://wiki.metacubex.one/en/config/proxies/wg/

建议初始配置：mode: rule；allow-lan: false；mixed-port: 7897（如冲突换空闲端口，仅本机）；ipv6: true（具备 v6 时）。使用 TUN 顶层配置，auto-route、auto-detect-interface、strict-route、dns-hijack 按 Windows 版本和官方文档配置。TUN 需要管理员授权；不要改系统安全策略或开放远程控制端口。

规则按优先级：本地环回、局域网与隧道 endpoint 直连并避免递归；明确常见国内站点的 DOMAIN-SUFFIX 直连；GEOSITE,CN 直连；GEOIP,CN 直连；对其余授权流量按地址族选择对应 WireGuard 节点（制定 IPv6 处理策略并实际检查 IPv6 规则是否命中，默认 IPv4 路由在最后）。地理库通过官方来源更新，校验文件下载完整；域名可能使用跨境 CDN，按实际规则命中情况校正。

DNS：国内域名使用国内可用 DNS（如 223.5.5.5、119.29.29.29），其他授权流量使用选定的 DNS 并确保路径符合规则。采用 nameserver-policy、direct-nameserver 和 proxy-server-nameserver 等当前官方字段；原方案使用 redir-host，若更换 fake-ip 须重测。不要强制假定浏览器 DoH 都受 TUN DNS 控制。

官方规则 https://wiki.metacubex.one/en/config/rules/ ｜TUN https://wiki.metacubex.one/en/config/inbound/tun/ ｜DNS https://wiki.metacubex.one/en/config/dns/ ｜数据源 https://github.com/MetaCubeX/meta-rules-dat

## 4. 验收与回滚（务必完成）

A. 记录当前网络、DNS、代理、路由和现有 VPN 状态；保留原有效连接配置，准备不依赖网络的本机停止/回滚方法。先验证 Mihomo CLI 的帮助与配置检查命令（常用 -t -d <配置目录> -f <配置文件>，以实际版本为准），不输出私钥，不改动原网络。

B. 用户确认切换时机后，停止现有冲突隧道，启动新配置；若 Codex 远程连接可能中断，让用户自行切换或控制本机。切换前不要移除旧方案。观察连接、TUN、DNS 和 WireGuard 状态；握手成功不是路由正确的证明。

C. 分别验证国内下载/网页的实际 DIRECT 规则命中，以及目标服务 IPv4、IPv6 的出口地址是否匹配各自账户分配值。使用正常公开 IP 检测服务，核对结果只报 PASS/FAIL，不公开真实 IP。IPv4/IPv6 各自强制测试；不能仅靠网页打开判断；同时测试 LAN、DNS A/AAAA、停用后的网络恢复、重启后状态以及多个网站的正常访问。任何失败都停止并回滚。

D. 可选做同一文件、同一来源、同一大小的分流前后下载速度对照；明确测试时间和节点，不保证提速。

## 5. 可视化与持续使用

优先使用与 Mihomo 兼容、来源可信的托盘 GUI，或让 Codex 用 C# WinForms 开发独立轻量启动器（不内嵌密钥，不修改核心）。界面包含连接/断开、连接状态、开机启动、启动时自动连接、启动后最小化到托盘三个可勾选选项。设置本地保存，进程单实例，仅操作自己创建的核心进程；保持旧配置可恢复。

需要开机启动时，在用户同意后注册限定当前用户登录触发的 Task Scheduler 任务，高权限仅用于必要 TUN 操作，任务动作指向受 ACL 保护的程序。不要设置无条件强制接管网络。退出时优雅停止自己的核心，验证网路回滚。用户要求关闭时可取消自启并卸载独立程序，保留用户备份配置。

交付：最终可运行 EXE/可信 GUI、安装位置、三项设置状态、简洁操作说明、正式验收记录（不含真实账号数据）。将通用源码与占位符模板保存在项目中，可开源；配置、密钥、用户路径、日志、真实地址不进入 Git。未测试项明确写“未测试”。

## 输入模板说明

请参照 [route64-inputs.example.json](route64-inputs.example.json) 识别每个隧道的输入字段。真实配置必须保存在仓库之外，按本机授权范围从服务商生成的配置解析，不要把模板作为实际配置或直接套用未经检查的默认值。
