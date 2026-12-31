# Route64 + Mihomo 网络方案

> 朋友版｜2026 年 12 月 31 日

## 我现在用的是什么？

Route64 提供 WireGuard 隧道和独立的网络地址，Mihomo 负责自动分流。Windows 上用一个常驻托盘的客户端即可：国内网络尽量直连，其他经授权需要走隧道的网络按规则转发。不需要另租 VPS。

## 成本

- IPv6：Route64 免费 tunnelbroker；仅能提供 IPv6 地址。

- IPv4：我此前开通的单个静态 IPv4 /32 报价约 €3.25／30 天（约人民币 23 元），首次充值门槛约 €5（约 35 元）；当前价格、积分扣除、地区库存以本人账户管理页为准。

- Mihomo：开源软件，无软件订阅费。额外设备、备用节点或更多公网地址可能另收费。

## 为什么值得试

- 静态 IP 在续期期间不必频繁更换；IPv4 + IPv6 可同时使用。

- 域名与 IP 双重分流，国内网站可直接访问，避免把所有国内下载都绕到远端。

- 原方案已在一台 Windows 电脑实测：国内直连、其他指定流量出口均符合预期，托盘开关可用。速度、延迟和可用性因地区、网络和节点而异；并不保证更快或一直可用。

## 怎么开始

在 Route64 自己注册账户，申请自己的 IPv6 隧道；需要 IPv4 时再按管理页报价开通静态 IPv4。分别下载自己的 WireGuard .conf，交给自己电脑上的 Codex 按另一份部署手册配置。不要复制别人的任何密钥或分配地址。

仅用于你本人有权使用的网络与服务，遵守当地规定及各服务条款。

官方入口：Route64 https://route64.org/ ｜管理后台 https://manager.route64.org/ ｜Mihomo https://github.com/MetaCubeX/mihomo/releases

## 给 Codex 的部署说明

请读取 [CODEX-DEPLOY.md](CODEX-DEPLOY.md)。[route64-inputs.example.json](route64-inputs.example.json) 是字段清单示例而非可运行配置，切勿在仓库中填写真实参数。

人民币换算：2026-12-30 [欧洲央行欧元参考汇率](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-cny.en.html)，不是支付报价。本文档为独立经验分享，非 Route64 或 Mihomo 官方项目。
