# 演员 DNS
Actor DNS relays DNS requests from the actor to the external world.

## 代码结构
### 接力
- `Relay`——每个 Ateworker 一个，包含上游解析器，用于创建每个 Actor 的 `Server`。
- `Relay.Serve()` —— 创建一个每 Actor `Server`，用于管理 Actor 的 DNS 请求，并根据 Actor 的出口策略进行检查（请参阅[出口策略](#egress-policy)）。返回 `*Server`。
### 服务器
`Server` 是 DNS 流量的每个 Actor 状态，包括每个 Actor 并发限制（`maxInFlightDNS` 和 `maxDNSConnections`）。
- `Server.pendingRequests` 地图（仅限 UDP）：
 - 为每个正在进行的 UDP 查询分配重写的 `upstreamID` (`uint16`)，以避免共享出口套接字上不同参与者源端口之间的事务 ID 冲突（并防止可预测的上游 ID）。 
- 映射 `upstreamID` -> 待处理请求条目：
 - `clientRequestID` (`uint16`) 和 `clientAddr` (`net.Addr`) 恢复原始 ID 并将响应路由回去。 
- 询问元数据（`QNAME`、`QTYPE`、`QCLASS`）以验证响应是否与查询匹配（RFC 5452）。 
- `upstreamIdx` 和 `deferredResp` 用于跟踪多上游故障转移（`SERVFAIL`、`NOTIMP`、`REFUSED` 或超时），并在所有上游发生故障时返回最后的故障响应。 
- `expiry` 时间戳，用于使过时条目超时并通过定期扫描标记触发故障转移。
- `Server.Stop()`——取消正在进行的工作、关闭套接字并停止提供 DNS 请求。
### 实施细节
#### UDP 处理
- `udphandler.go`：`struct udpHandler`
- 每个 `Server` 两个 goroutine（加上一个用于超时/故障转移的扫描代码）：
 - **入口读取器**：从面向参与者的网关 `net.PacketConn` 读取数据报，运行 `onUDPRequest()`（验证查询，将事务 ID 重写为 `upstreamID`，并将条目记录在 `pendingRequests` 中），并在出口套接字上发送查询。 
- **出口读取器**：从未连接的工作命名空间 `net.PacketConn` 读取数据报，运行 `onUDPResponse()` 以匹配并验证 `pendingRequests`，故障转移到下一个上游或恢复 `clientRequestID` 并将答案写回 `clientAddr`。
#### TCP 处理
- `tcphandler.go`：`struct tcpHandler`
- 成帧：TCP 流上的每个 DNS 消息都以 2 字节大端长度为前缀（`uint16`，RFC 1035 §4.2.2）。
- 每个连接专用的上游流（根据 RFC 7766 §6.2.1.1 提供管道和无序响应支持）：
 - 每个接受的 TCP 连接的两个 goroutine 共享每个连接下游写入互斥体：
 - **下游读取器**：循环从 actor 连接读取长度前缀帧并调用 `onTCPRequest()`。 
- 如果转发：将未修改的帧直接写入专用上游 TCP 连接。 
- 如果使用合成回复（`FORMERR`、`NOTIMP`、`NXDOMAIN`）拒绝：将帧错误响应直接写入写入互斥体下的参与者连接，而不联系上游。 
- 在客户端 `EOF` 上：半关闭上游写入端 (`CloseWrite()`)，以便进行中的管道响应可以完成耗尽。 
- **上游读取器**：循环从上游 TCP 连接读取长度前缀的帧，通过 `onTCPResponse()` 验证每个帧，并将有效响应写回到写入互斥体下的参与者连接。
#### DNS协议层
`dnshandler.go`: `struct dnsHandler`
UDP 和 TCP 调用 DNS 协议层 (`golang.org/x/net/dns/dnsmessage`)，该层检查数据包并返回与传输无关的决策：
- 共享请求验证（`validateRequest`）：
 - **丢弃**：数据包 `< 12` 字节或 `QR == 1`（查询上设置的响应位）。 
- **回复**（没有上游往返的综合响应）：
 - `FORMERR` (`RCode = 1`)：格式错误的标题/问题或 `QDCOUNT != 1`。 
- `NOTIMP`（`RCode = 4`）：`OpCode != 0`（非标准查询）或区域传输`QTYPE`（`AXFR`、`IXFR`）。 
- `NXDOMAIN` (`RCode = 3`)：Actor 的出口策略不允许（请参阅[出口策略](#egress-policy)）。 `NXDOMAIN` 而不是 `REFUSED`，因此存根解析器继续搜索下一个 `resolv.conf` 后缀； glibc 和 musl 中止对 `REFUSED` 的查找。权限部分携带根 `SOA` 记录，其中 `TTL` 和 `MINIMUM` 为 0，因此解析器不会缓存策略更改后的拒绝 (RFC 2308 §5)。
- `onUDPRequest(raw []byte, clientAddr net.Addr, upstreams []string)` -> `action`：
 - 获取 `inFlight` 插槽，运行 `validateRequest()`，并在 `actionForward` 上使用重写的 `upstreamID` 将查询记录在 `pendingRequests` 中。
- `onUDPResponse(raw []byte, from net.Addr)` -> `action`：
 - 验证 `QR == 1`，解析标头 + 问题，并与 `pendingRequests` 进行匹配（验证 `upstreamID`、预期上游源并匹配 `QNAME`/`QTYPE`/`QCLASS`）。 
- 返回 **Drop**、**Failover**（在 `SERVFAIL`、`NOTIMP` 或 `REFUSED` 上，当回退上游仍然存在时）或 **Deliver**（恢复 `clientRequestID` 并返回 `clientAddr`）。
- `onTCPRequest(raw []byte)` -> `action`：
 - 运行 `validateRequest()` 并返回 **Drop**、**Reply** 或 **Forward**（未修改的帧）。
- `onTCPResponse(raw []byte)` -> `action`：
 - 验证 `QR == 1` 并解析标头 + 问题，返回 **Drop** 或 **Deliver**。
#### 出口政策
`policy.go` 和 `evaluator.go`：DNS 绕过出口网关，因此中继本身强制执行 Actor 的出口策略。
- `PolicySource` supplies the Actor's `EgressPolicy`. The ateworker passes atunnel's per-Actor source, which caches the policy for a few seconds so a policy created, updated, or deleted while the Actor runs takes effect without a restart, and keeps serving the stale cached entry if `atelet` is temporarily unreachable.
- `evaluator` (`evaluator.go`) compiles the hostname and wildcard patterns from an `EgressPolicy`'s `http`, `https`, and `tls_passthrough` rules and evaluates normalized `QNAME`s via `allowsHostname(qname)`.
- `egressPolicyCheck` adapts the source to the `dnsHandler`'s `queryPolicy` hook, caching the compiled `*evaluator` for the current `*ateletpb.EgressPolicy` pointer and consulting it for every query. Fetching uses the `Server`'s context, so `Stop()` cancels a fetch in progress.
- `allowQuery` evaluates a single `dnsmessage.Question` against a policy using `evaluator`.
- `metrics` (`metrics.go`) counts each decision on `ate.dns.queries`, by `ate.dns.decision`.
