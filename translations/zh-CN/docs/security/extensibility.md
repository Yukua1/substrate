---
title: "Extending Substrate"
linkTitle: "Extending Substrate"
weight: 3
description: >
  Augment or replace the built-in ingress and egress gateways with custom policy enforcement points.
---
# 扩展基板
Substrate 附带内置沙箱、参与者身份以及入口和出口网关。安全供应商和平台团队可以将自己的功能插入网关，以**增强**内置控件或**替换**它们。
|路径|入口 |出口 |
| --- | --- | --- |
| **增强：** 将您的 `ext_proc` 标注添加到 Substrate 的网关 |计划 ([#3259](https://github.com/agent-substrate/substrate/issues/3259)) |可用（实验性）|
| **替换：**自带网关|计划 ([#3258](https://github.com/agent-substrate/substrate/issues/3258)) |部分|
## 增强：添加 ext_proc 标注
您可以添加自己的[`ext_proc`](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ext_proc_filter)服务。 Substrate 网关在每次请求时都会调用它。
- **出口：** 设置 `--experimental-additional-egress-extproc-service`（请参阅 [操作员安装](../guides/operator-install.md#settings)）。将来可能会转换为 API。您的服务在 Substrate 对参与者进行身份验证并应用其 `EgressPolicy` 后运行。它当前接收请求标头和参与者的身份，并且可以拒绝请求或添加标头；如有必要，可以更改此设置。今天它只能看到标题，而看不到正文。
- **入口：**已计划。
## 替换：自带网关
- **出口：** 您可以将参与者指向您自己的策略执行点 (PEP)，而不是 `atenet-egress`。您的 PEP 必须满足 [网络出口合同](../guides/network-egress.md)：它必须验证参与者的证书并拒绝任何无法归因于正在运行的参与者的流量。鼓励但不要求尊重 Substrate 的 `EgressPolicy`。安装程序还没有自带模式。
- **入口：**已计划。 `atenet-router` 的作用不仅仅是过滤流量：它唤醒暂停的参与者并将请求路由到其工作人员。替换路由器需要通过 Substrate ext_proc 或 Substrate API 调用 Substrate 来执行这些步骤。
如果您更换网关，则其强制执行的身份验证和授权将由您负责。
## 获取集成帮助
我们希望帮助您集成，并且我们正在讨论将 Substrate 扩展到网关之外的其他方法。在 CNCF Slack 上的 [#substrate-dev](https://cloud-native.slack.com/archives/C0B6M3E2J3D) 中与我们交谈，[打开 GitHub 问题](https://github.com/agent-substrate/substrate/issues/new)，或参加每周的[社区会议](../../README.md#community)。