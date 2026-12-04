---
title: "Network Egress"
linkTitle: "Network Egress"
weight: 8
description: >
  How atunnel and the egress gateway tunnel, authenticate, and apply policy to outbound actor traffic.
---

# Network Egress Contract

最后更新：2026 年 11 月 16 日
## 概述
Agent Substrate 强制要求来自参与者的所有出站流量（发送到 TCP 或 UDP 目标端口 53 的流量除外）必须经过出口策略执行点 (PEP)。该 PEP 可以（可选）根据底层本机出口策略检查、过滤或重定向流量。本文档描述了底层 PEP 和出口 PEP 之间的合同。
## 运输
目前，参与者 TCP 流量通过 [`atunnel`](../reference/glossary.md#components) 退出沙箱并转发到 PEP。 DNS 是例外：沙箱网关上端口 53 的 TCP 和 UDP 流量会绕过 PEP，并由沙箱的 DNS 中继应答，仅当查询的主机名与参与者出口策略中的主机或主机通配符匹配时，该中继才会将查询转发到工作容器 Pod 的解析器；来自没有策略的参与者的查询，或者对于不符合任何规则的主机名的查询，将得到 `NXDOMAIN` 的答复。所有其他协议均被阻止。 `atunnel` 在启动时配置了 PEP 的网络地址和端口，并使用该地址打开到 PEP 的 mTLS HTTP/1.1 或 HTTP/2 CONNECT 隧道（由 ALPN 协商）。 CONNECT 请求目标和 HTTP/1.1 `Host` 标头 (HTTP/2 `:authority`) 设置为 `atunnel` 从参与者的 TCP 连接派生的原始目标 IP 和端口。 Actor 网络目前仅支持 IPv4。
在流量到达出口 PEP 之前，ateworker 会拒绝发往 IPv4 链路本地范围 `169.254.0.0/16` 或 IPv6 链路本地范围 `fe80::/10` 的数据包。内部参与者网络 `169.254.17.0/30` 不受限制，因为它承载参与者网关、DNS 中继、入口和唤醒探测的流量。本地主机流量保留在参与者沙箱内，并且不会遍历 PEP。对非链路本地目的地的访问仍然由底层出口策略控制，并且在 `WorkerPool` 边界处由 Kubernetes NetworkPolicy 控制。
The PEP connects on the actor's behalf, so it MUST NOT connect to a loopback, link-local, or unspecified address under any rule, including `*`. It MUST check the address after resolving the hostname, because an actor can point a public name at any address.

## 拒绝响应和政策变更
[支持的流量表](egress-traffic.md) 定义允许的协议。
对于明文 HTTP 请求和授权拦截的 TLS 上的 HTTP 请求
连接，被策略拒绝的请求必须接收 HTTP 403。WebSocket 升级，
其他 HTTP 升级以及隧道内参与者发起的 CONNECT 请求必须
也会收到 HTTP 403，无论目的地是否允许。
这适用于明文 HTTP 和拦截的 HTTPS，包括混合大小写的 HTTP
升级token，不影响隧道外层CONNECT。 PEP 不得打开上游连接
或对这些被拒绝的请求应用凭证效果。响应机构是
特定于实施的。
TLS 直通授权持续该连接。政策必须更新
缓存的策略决策过期后应用于新连接；它不需要
终止已授权的连接。如果不再有新的 ClientHello
匹配直通规则，PEP 不得传递 TLS 连接。
如果 HTTPS 规则与 SNI 和原始目标端口匹配，PEP 可以
拦截连接并根据该规则授权每个 HTTP 请求。
否则，PEP 必须在 ClientHello 处关闭连接，而不完成
TLS 握手、返回 HTTP 响应或打开上游连接。
单独的 HTTP 规则不得授权 TLS。
丢失或无效的 SNI 还必须在未完成 TLS 的情况下关闭连接。
不受支持的协议可能会在没有 HTTP 响应的情况下关闭连接。
DNS 授权发生在 PEP 之前，并且独立于协议和
正在拨打的端口。删除主机名的每条规则可能会阻止解析
在连接到达 PEP 之前；拒绝并不承诺 HTTP
状态或特定解析器错误字符串。
## 信任边界
在 Substrate 中，我们认为源自参与者的所有内容都是不可信的。出口 PEP 不得信任来自参与者本身的任何决定或证明；相反，它必须只信任通过底层控制的通道承载的信息（例如，参与者证书和隧道生成的 CONNECT 请求）。例如，PEP 不得将参与者提供的 HTTP 主机名或 TLS SNI 视为原始目的地具有该名称的证据。 PEP 可以使用主机名作为策略输入，但是当授权基于该主机名时，它必须将流量路由到授权的主机名，而不是使用主机名从 CONNECT 请求授权任意 IP 地址。
## 服务器端 TLS
出口 PEP 必须使用对配置的 PEP 主机名有效的证书来提供 TLS 服务，并链接到 `atunnel` 信任的 CA。 `atunnel` 使用配置的 PEP 主机名作为 TLS 服务器名称，并且如果无法验证 PEP 的证书，则必须拒绝连接。
## 客户端授权
连接到 PEP 时，`atunnel` 必须提供特定于参与者的客户端证书。在参与者的工作负载开始之前，`atunnel` 生成私钥并通过节点本地 atelet 从底层请求短期证书，从那时起，出口就处于活动状态：工作负载可能需要网络准备就绪，因此出口不会像入口那样等待唤醒探测。私钥保留在 `atunnel` 中。该证书通过其atespace、名称和UID 来识别参与者，其范围仅限于`atunnel` 用途。
PEP 在接受 CONNECT 请求之前必须要求并验证客户端证书。它必须根据 Actor Identity CA 验证证书链和生命周期，要求客户端身份验证使用，并且需要一个有效的 `ActorIdentity` 扩展，该扩展的 atespace、actor 名称、actor UID 和用途都存在。当前分机OID为`1.3.6.1.4.1.11129.2.12.2`；它是在 Google 的企业编号下分配的，并会在 CNCF 捐赠完成后发生变化。目的必须是 `atunnel`，并且证书的参与者 URI SAN 必须标识与扩展相同的参与者。然后，PEP 必须向 ate-api-server 确认该 actor 仍然存在，其当前 UID 与证书匹配，并且它被放置在一个工作线程上：`RESUMING`（在那里启动或恢复）或 `RUNNING`。如果这些检查中的任何一个失败，PEP 必须拒绝 CONNECT 请求。
```text
CURRENT CONNECT EGRESS PATH (one tunnel per actor TCP connection except destination port 53)

  Actor sandbox                 Worker pod / ateworker                  Egress PEP                     Authorized upstream
  +------------------+          +--------------------------+        +-------------------------+    +------------------+
  | Actor process    |          | nftables                 |        | mTLS listener           |    | Target selected  |
  | (untrusted)      |          | TCP REDIRECT             |        | + CONNECT terminator    |    | under policy     |
  +--------+---------+          +------------+-------------+        +------------+------------+    +--------+---------+
           | connect(IP:port)                |                                   |                          |
           +-------------------------------->|                                   |                          |
                                             | SO_ORIGINAL_DST                   |                          |
                                             v                                   |                          |
                                +------------+-------------+                     |                          |
                                | atunnel                  |                     |                          |
                                | (trusted tunnel client)  |                     |                          |
                                +------------+-------------+                     |                          |
                                             |                                   |                          |
                                             | TLS 1.2+ mutual authentication    |                          |
                                             | actor-specific client certificate |                          |
                                             +---------------------------------->| verify certificate and   |
                                             |                                   | authorize current actor  |
                                             |                                   |                          |
                                             | HTTP/1.1 CONNECT IP:port          |                          |
                                             | Host: IP:port                     |                          |
                                             +---------------------------------->| validate destination;    |
                                             |                                   | evaluate egress policy   |
                                             |                                   |                          |
                                             | HTTP/1.1 2xx                      |                          |
                                             |<----------------------------------+                          |
                                             |                                   | CIDR/all policy:         |
                                             |                                   | dial now;                |
                                             |                                   | hostname policy:         |
                                             |                                   | inspect inner request    |
                                             |                                   | before dialing           |
                                             |                                   +------------------------->|
                                             |                                   |                          |
           |<================ raw bidirectional bytes inside CONNECT ===========>|<========================>|
           |             (PEP may pass through, inspect, redirect, or MITM according to policy)             |
```
