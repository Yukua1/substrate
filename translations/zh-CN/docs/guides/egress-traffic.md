---
title: "Egress Traffic"
linkTitle: "Egress Traffic"
weight: 7
aliases:
  - "/docs/guides/egress/"
description: >
  Supported outbound actor protocols, DNS relay filtering, and what actors see when egress is refused.
---
# 出口流量
本文档指定 [GA](https://github.com/agent-substrate/substrate/milestone/3) 支持的出口流量。
Actor TCP 出口（沙箱网关的 DNS 除外）被重定向到隧道，
这会打开一条通往出口网关的 CONNECT 隧道。出口网关应用策略。
基于 UDP 和 TCP 的 DNS 进入沙箱的 DNS 中继，转发查询
仅当查询的主机名与主机匹配或
参与者的出口策略中的主机通配符。来自没有身份的演员的查询
策略或任何规则都不允许的主机名，答案为 `NXDOMAIN`。
参与者运行时创建、更新或删除的策略适用于其 DNS
大约5秒内。
> [!注意]
> 参与者将被拒绝的名称视为普通解析器失败，例如
> `wget: bad address 'api.github.com'` 或 `curl: (6) Could not resolve host`。
> 没有记录被拒绝的名字。如果外部名称无法解析，请检查
> 演员的出口政策有一个规则
> `kubectl ate get egress-policy <actor-name> -a <atespace> -o yaml`。
出口网关缓存每个参与者的 `--egress-policy-cache-ttl` 策略
（默认 10 秒）。策略更改适用于新请求和连接
在那段时间内的网关。
> [!警告]
> 最佳实践是使用 UUID 命名每个 actor，并且切勿重复使用 actor
> 删除后的名称。策略被临时缓存并重用名称
> 可能导致应用已删除的同名参与者的策略
> ([#3267](https://github.com/agent-substrate/substrate/issues/3267))。什么都没有
> 在 Substrate 中强制跨时间的名称唯一性：在 actor `atespace1/foo` 之后
> 被删除后，可以创建一个新的 actor 作为 `atespace1/foo`。
其他 UDP 和其他流量被 nftables 拒绝并且永远不会到达出口
网关。
这也适用于参与者自己的遥测：参与者内部的 OpenTelemetry SDK
在参与者拥有 `http` 出口规则之前，无法到达收集器。参见
[Actor 遥测需要出口策略](observability.md#actor-telemetry-needs-an-egress-policy)。
## TCP
|港口|交通 |行为 |路径|演员被拒绝时看到了什么|
| :----| :----| :----| :----| :----|
|任何| HTTP(S) 1.1 / 2 |政策调控支持 ​​| atunnel -> 出口网关 -> 起源 | `403 Forbidden`。对于 SNI 不匹配 `https` 或 `tls_passthrough` 规则的 HTTPS，网关会在 TLS 握手期间关闭连接，而不会发出 HTTP 响应。 |
|任何| SNI 与 `tls_passthrough` 规则匹配的 TLS |中继到 SNI 主机名而不进行检查，因此 WebSocket、CONNECT 和其中的其他 TCP 可以通过 | atunnel -> 出口网关 -> 起源 |在 TLS 握手期间关闭。 |
|任何| WebSocket |已屏蔽 |隧道 -> 出口网关 | `403 Forbidden` |
|任何|标准 HTTP(S) CONNECT（转发代理隧道）|已屏蔽 |隧道 -> 出口网关 | `403 Forbidden` |
| 53 | 53沙盒网关的 DNS |允许主机名与参与者的出口策略匹配 |沙盒 DNS 中继 -> 工作 Pod 的解析器 | `NXDOMAIN` |
|任何|任何其他 TCP |已屏蔽 |隧道 -> 出口网关 |在连接关闭之前，首先发送的客户端会收到 `400 Bad Request`。如果客户端先等待服务器说话，则连接会在大约 1 秒后关闭且没有数据。只有网关记录拒绝。 |
参见[网络出口合约](network-egress.md#refusal-responses-and-policy-changes)
用于拒绝状态代码、策略刷新语义以及 DNS 之间的区别
拒绝和 HTTP 策略拒绝。
## UDP

| Port | Traffic | Behavior | Path | What the actor sees when refused |
| :---- | :---- | :---- | :---- | :---- |
| 53 | DNS to the sandbox's gateway | Allowed for hostnames matching the actor's egress policy | sandbox DNS relay -> worker pod's resolvers | `NXDOMAIN` |
| any other | Any other UDP | Blocked | n/a | Packets are dropped, not rejected: no ICMP port-unreachable is sent, so the client hangs until its own timeout. |

## 其他协议
ICMP 网络拒绝所有非 TCP 或 UDP 的内容
无法到达。
## 请求支持
如果您希望 Substrate 支持上面阻止的出口流量，请
[提出问题](https://github.com/agent-substrate/substrate/issues/new)
描述您的用例。