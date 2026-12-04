# 路由器
路由器有几个职责：
* 当 `--atenet-dataplane=envoy`（默认）时提供 Envoy xDS 配置。 
对于 `--atenet-dataplane=agentgateway`，sidecar 使用静态 ConfigMap 并
 atenet 不启动 xDS 服务器。
* 数据平面的 ext_proc 服务器。为了使部署和调试更容易，我们将一起运行该组件
 与路由器一起使用，但这稍后将被分割成它自己的组件。 
* ext_proc 将调用 ATE gRPC API 以获取一组相关后端（特定于工作线程 IP）并
 相应地路由流量
 * 确保 ATE API 的接口是可插拔的，以便我们可以使用模拟 ATE API 进行测试。
* 为 Envoy 部署运行 xDS 服务器，该服务器定义 ATE 的集群信息。 
* xDS 配置将配置 Envoy 将流量发送到 ext_proc
* 因临时原因无法立即满足演员要求的公园请求
 工作池饱和，重试恢复，直到参与者可路由或
 有界等待过去，而不是快速失败。参见
 [文档/概念/request-parking.md](../../../../docs/concepts/request-parking.md)。
* 在 SIGTERM 上优雅地排出：翻转 `/readyz`，以便服务停止发送
 新连接，等待端点传播（`--drain-delay`），耗尽
 dataplane 已建立的连接（仅 Envoy — 通过其管理 API 驱动；
 agentgateway 管理自己的终止），优雅地停止 ext_proc
 服务器因此停放的请求正常完成（`--drain-timeout`，源自
 停车预算），然后写入一个排水完成标记来释放
 dataplane 容器的 `preStop` 挂钩。请参见 `drain.go` 和 `envoydrain.go`。
* 在出口上验证参与者身份：在每个 CONNECT 上，出口
 网关的 ext_proc 处理程序重新验证参与者的客户端证书
 参与者身份 CA，从其 SPIFFE URI SAN 读取参与者，并检查
 使用 ATE API 表明参与者存在并且正在运行。
* 授权针对参与者的 `EgressPolicy` 的出口：每个请求
 网关可以读取的内容取决于其 `Host` 和参与者拨打的端口，
 最具体的获胜规则；不终止的 TLS 由 SNI 决定
 在客户端你好。没有政策的演员就没有隧道。参见
 [出口腿](#egress-legs)。
* 为任意端口入口提供服务：客户端到达其他参与者上的端口
 通过发送 HTTP CONNECT 到其默认值 (80)
 `<actor-dns>:<port>` 在 `--port-connect-tls` 上，而不是
 以其他方式命名端口。 Envoy 终止 CONNECT 并重新注入
 将隧道字节传输到运行相同 ext_proc 的内部侦听器中路径作为普通流量，因此长寿命隧道内的每个请求仍然
 如果移动了工作人员，则恢复演员并独立地重新路由。仅
 现在支持通过隧道的 HTTP(S) 流量 - 请参阅 `xds.go` 的
 `connect_terminate_tls`/`main_internal` 听众和
 `ingress.Handler.HandleRequestHeaders`。
## 包
ext_proc 服务器处理两个流量方向，并且它们应用相反
信任模型——出口从客户端证书中派生出参与者身份
网关根据参与者身份 CA 进行验证，入口处理每个请求
标头作为未经身份验证的客户端输入 - 因此两者分开保存
无法相互访问的包：
* `extproc` — 多路复用器，仅此而已。它终止 ext_proc 流，
 决定请求到达的方向，分派到 `Handler`
 注册该方向，并记录延迟和结果。它还拥有
 两个处理程序共享的词汇表（`RequestMetadata`、`Result`、`ReqError`）。 
它既不导入任何处理程序包。
* `ingress` — 恢复、停放和前往演员工作人员的路线。
* `egress` — 基于证书的出站参与者身份验证
 CONNECT，以及隧道内支腿上的 `EgressPolicy` 强制执行。
方向由数据平面表示接受的过滤器链决定
请求（`xds.filter_chain_name`，出口网关的 Envoy 属性
配置为发送），而不是请求本身中的任何内容，因此客户端
无法通过制作一条路径来选择出口路径。 `router` 本身进行接线。
## 出口腿
出口网关从三个 Envoy 过滤器调用相同的 ext_proc sidecar
链条，以及链条
name (`xds.filter_chain_name`) 告诉处理程序它位于哪条腿上：
|腿（过滤链）|哪里 |看到 |决定|
| ---| ---| ---| ---|
| `egress` |外部连接|演员证书，演员拨打的`IP:port` |每个 TCP 连接：身份，并且参与者有一个带有规则的策略 |
| `egress_cleartext` |参与者以明文形式发送的 HTTP | `Host`、方法、标头、拨打的 `IP:port` | **每个请求**，`http` 规则 |
| `egress_tls_mitm` | TLS 网关终止 |与明文相同，加上连接的 SNI | **每个请求**，`https` 规则 |
请求分支决定其 `Host`、DNS 名称或 IP 文字上的请求，
以及参与者拨打的端口：明文链上的 `http` 规则，
MITM链上的`https`规则，最具体的匹配获胜作为API
描述。在 MITM 链上，连接的 SNI 和端口必须属于
首先是 `https` 规则，这是 API 在
客户您好。答案（`dev.ate.egress:dial`）选择路线，有
今天只有一个：被监管的名字，回答为`dev.ate.egress:host`，
通过 `dynamic_forward_proxy` 解析并拨号，使用 TLS
在 TLS 线路上重新始发至该站点。没有一条路没有答案，并且
没有名字就没有名字路线。
规则命名的端口和网关拨打的端口是参与者的端口
拨打的，从来没有请求的 `Host` 中的端口。外链共享
将权限与内部侦听器连接为 `dev.ate.connect.authority`，并且
请求腿与其匹配 `ports`；不共享它的数据平面
没有港口执法。
CONNECT 分支根据每个连接进行决定：它拒绝没有策略的参与者
有规则。对于其余部分，它对目标的策略 SNI 规则进行哈希处理
port，将它们存储在该哈希下的线程本地存储中，并将
内部侦听器演员拨打的端口，如 `envoy.upstream.dynamic_port`，
和哈希值，如 `dev.ate.policy.egress.hash`。在客户端您好
egress-policy 模块读取哈希值，从线程本地获取规则
商店，并选择 `https` 下的链条：`egress_tls_mitm`
规则，`tls_passthrough` 规则下的 `egress_passthrough`，以及 `denied`，其中
当两者都不覆盖 SNI 时，不匹配任何链并关闭连接。的
直通链解析 SNI 并在拨号时将字节中继给它
港口；演员拨打的地址不起作用（参见
`docs/guides/network-egress.md`）。
请求腿上的身份是 `dev.ate.actor.identity`，参与者的 SPIFFE
外链根据已验证的对等证书设置并与之共享的ID
内在的倾听者。 Envoy 从过滤器状态构建每个内部连接
创建其池的隧道的密钥，因此 `mitm_internal` 将其池键入
身份、CONNECT 权限和策略哈希：隧道仅共享一个池
当所有三者都匹配时，并且没有隧道继承另一个隧道的身份、权限或
规则。里面什么也没有
隧道可以写任何一个；没有身份的标注会被拒绝。
通过每个参与者的缓存读取策略（`--egress-policy-cache-ttl`，10 秒
默认情况下； 0 禁用它）。 TTL 正是决定的陈旧程度：
创建、更新或删除对一个 TTL 内的新请求可见，并且
删除的策略成为拒绝。条目以 atespace 和演员姓名为键，
因此，以同名重新创作的演员是由其前任演员决定的
政策直至条目过期。每一项政策的否定都会回答一个固定的问题
`egress denied`机身；原因在 sidecar 的日志中。
凭据注入 (`replace_headers`) 在两个请求腿上运行：标头
请求携带的内容被提供商的凭证替换，并且
没有它的请求将被原封不动地转发。参见
`docs/guides/egress-credential-injection.md`。
## 添加数据平面属性
代理附带的过滤器状态对象和请求属性
请求在 `extproc/attributes.go` 中声明一次。例外的是
仅路由器生成的 Envoy 配置读取的密钥，该配置保留在 `xds.go` 中。
|关键|方向 |目的|
| ---| ---| ---|
| `dev.ate.target.actor` |入口 |通过 CONNECT 重新进入携带参与者路由目标 |
| `dev.ate.connect.authority` |入口、出口 |在重新进入时携带外部 CONNECT 权限：入口上的目标端口选择、请求线路与出口上的 `ports` 匹配的拨号端口 |
| `dev.ate.actor.identity` |出口 |将经过身份验证的参与者身份传送到策略 ext_proc、日志和其他 ext_proc 服务 |
| `dev.ate.policy.egress` |出口 |动态元数据：拨号端口的 CONNECT 分支的 SNI 规则，出口策略模块通过哈希值存储该规则 |
| `dev.ate.policy.egress.hash` |出口 |过滤器状态：内部侦听器通过 | 查找这些 SNI 规则的哈希值
| `dev.ate.egress:dialed_port` |出口 |动态元数据：CONNECT 分支的答案、直通链拨打已解析 SNI 的端口 |
| `dev.ate.egress:dial` |出口 |动态元数据：请求分支的答案 `name`，它选择路线 |
| `dev.ate.egress:host` |出口 |动态元数据：决定请求的名称，转发代理在参与者拨打的端口上拨打该名称 |
| `dev.ate.egress.filter_chain` |出口 |过滤器状态： egress-policy 模块的判决，选择内部过滤器链 |
| `dev.ate.extproc.direction` |出口 |为没有 Envoy 过滤器链的数据平面选择出口处理程序 |
| `dev.ate.tunnel.{key,worker,actor,port}` |入口 |过滤器状态：`actor_connect` 中携带的路由决策（在 `xds.go` 中声明）|
### 命名它
拥有的新密钥基板植根于 `dev.ate.`，然后是一条虚线路径命名
它携带的东西：`dev.ate.<area>.<thing>`，或`dev.ate.<thing>`（当有时）
没有要消除歧义的区域。这些密钥位于代理拥有的命名空间中
携带它们 — Envoy 过滤器状态、agentgateway CEL — 并与任何内容共享
否则，部署会与底层一起配置，因此反向 DNS 根是
是什么阻止它们发生碰撞。
别人拥有的密钥保留“他们的”反向 DNS 根；不要将其重新放置在
`dev.ate.` 使集合看起来统一。 `xds.filter_chain_name` 是 Envoy 自己的
属性并保留在 Envoy 的命名空间中。由供应商扩展定义的密钥
或者通过附加的 ext_proc 服务，部署拼接属于该服务
供应商自己的根源，与给出基板 `dev.ate.` 的推理相同。的
前缀是关于谁可以重命名密钥的声明，因此错误意味着
底物正在重命名它不拥有的东西，或者保留一个它从未拥有的名称
保留。
### 连接起来
1. **在 `extproc/attributes.go` 中声明常量**。
2. **在数据平面中设置。**
3. **请求它。** ext_proc 仅接收其过滤器中指定的属性
 `request_attributes`。已设置但未请求的密钥毫无意义地到达
 根本没有，它读起来与从未设置过的密钥相同。
4. **通过 `RequestMetadata.Attribute` 阅读**。
### 保持值得信赖
属性的可信度取决于其来源。演员目标携带
客户端选择的参与者参考，而 CONNECT 权限则携带
仅请求目标端口穿过隧道重新进入。安全敏感
属性（例如参与者身份）必须来自数据平面验证
状态而不是客户端标头。
## 模式
一个二进制文件服务于两个方向，每个实例一个。 `--mode`（必填）
选择哪个：
| `--mode` | ext_proc 处理程序 | xDS 服务器 | Kubernetes 接入 |
| ---| ---| ---| ---|
| `ingress` |入口 |是的 |是的 |
| `egress` |出口 |没有|无 |
多路复用器拒绝此实例未开始服务的方向（404）
而不是退回到另一个处理程序，该处理程序将通过
错误的信任模式。
入口和出口分开部署 — `atenet-router` 位于
入口数据平面，`atenet-egress` 出口网关。
`--atenet-dataplane` 为两个部署选择数据平面。每个网关都有
它自己的静态配置，因为入口和出口独立扩展。
## 内核套接字缓冲区
读取缓慢的客户端会使 Envoy 中继给它的字节在
内核的套接字队列。该内存被记入 Envoy 容器，但是
Envoy 的统计数据中缺失。路由器将 `TCP_NOTSENT_LOWAT` 设置为
Envoy 入口路由器的 TCP 套接字上的 16 KiB，通过 xDS
配置：TLS 侦听器从客户端接受的配置以及它的配置
拨号至隧道。然后，缓慢的读取器将数据备份到 Envoy 的缓冲区后面
限制而不是在内核中。
该选项在侦听套接字上设置，并且它接受的连接
继承它。内部侦听器和集群没有内核套接字并获取
没有。路由器未设置 `SO_SNDBUF` 或 `SO_RCVBUF`：固定缓冲区大小
关闭内核的自动调整并限制缓冲区附近的连接
每次往返的尺寸。
## Ingress客户端认证和授权
Envoy 入口路由器仅为 TLS 侦听器提供服务，并且每个客户端都必须
出示 SPIFFE 证书。代理网关数据平面未进行身份验证
客户还没有。
配置用于验证客户端证书的 CA
`--ingress-client-ca-file` 标志，指向包含 root 的 PEM 文件
证书。
目前唯一的“授权”策略是检查客户端的 SPIFFE ID
针对静态白名单。 允许列表中的任何 ID 都可以使用入口路由器
联系任何演员。 GA后可能会添加更丰富的授权策略。 使用
用于设置允许列表的 `--ingress-allowed-spiffe-ids` 标志（以逗号分隔）
列表）。如果允许列表为空，Envoy 路由器不提供任何侦听器，因此不会
流量通过它到达演员。
### 常用设置
默认安装将 `--ingress-client-ca-file` 设置为信任包
底物的 pod 身份签名者，`podidentity.podcert.ate.dev/identity`。那
签名者使用 SPIFFE ID 颁发证书
`spiffe://cluster.local/ns/<namespace>/sa/<serviceaccount>`。
路由器的服务证书来自
`servicedns.podcert.ate.dev/identity` 签名者。客户对此进行验证
签名者的 ClusterTrustBundle，带有服务器名称
`atenet-router.ate-system.svc`。
**自定义 CA。** 安装程序可以将 `--ingress-client-ca-file` 指向以下 CA：
他们自己的选择。然后，客户端从该 CA 获取证书，但是
安装程序提供它们，白名单包含它颁发的 SPIFFE ID。
**集群中的客户端，Pod 身份 CA。** 挂载客户端证书
`podCertificate` 预计卷，以及路由器的服务 CA
`clusterTrustBundle`预计体积：
```yaml
volumes:
- name: router-client
  projected:
    sources:
    - podCertificate:
        signerName: podidentity.podcert.ate.dev/identity
        keyType: ECDSAP256
        credentialBundlePath: credential-bundle.pem
    - clusterTrustBundle:
        signerName: servicedns.podcert.ate.dev/identity
        labelSelector:
          matchLabels:
            podcert.ate.dev/canarying: live
        path: router-ca.pem
```

将 Pod 的 SPIFFE ID 添加到 `--ingress-allowed-spiffe-ids`。
**集群外的客户端，pod身份CA。** `kubectl ate proxy actor`
通过路由器的 CONNECT 侦听器将本地 TCP 端口转发给参与者。它
出示证书
`spiffe://cluster.local/ns/ate-system/sa/atenet-client`，因此 ID 必须位于
`--ingress-allowed-spiffe-ids`。它请求证书的方式
`internal/podidentity` 的作用是： podidentity 的 PodCertificateRequest
指定不存在的 pod、节点和 ServiceAccount 的签名者。
kube-apiserver 仅检查来自 kubelet 的请求，以及签名者
发出指定命名空间和 ServiceAccount 的 SPIFFE ID。客户
保留私钥，从请求的状态读取链，并读取
servicedns ClusterTrustBundle 来验证路由器。
创建 PodCertificateRequests 需要 `ate-system` 中该资源的 RBAC。
该 RBAC 可以为 `ate-system` 中的任何 SPIFFE ID 请求证书，
包括atelet、ate-controller和ate-api-server，所以只授予它
给您信任这些组件的用户。
## 状态页
未经身份验证的 `/statusz` 仪表板默认绑定到 `127.0.0.1:4040`
（`--status-address` 和 `--status-port`）。它不是由路由器发布的
服务。通过 pod port-forward 访问它：
```sh
kubectl -n ate-system port-forward deployment/atenet-router 4040:4040
```

打开`http://127.0.0.1:4040/statusz`（或添加`?format=json`）。装订
`--status-address` 到非环回地址将诊断数据公开给
其他豆荚。
内容：
* 全局标志值
* 命令行参数
* 最近服务的 100 个查询
* 构建标签
健康检查使用 `/healthz`（活跃度）和 `/readyz`（就绪度）对健康状况进行检查
侦听器，由 `--health-listen-addr`（默认 `:9091`）配置。对于 GKE
网关，将任何使用端口 4040 的 `HealthCheckPolicy` 和 `/statusz` 迁移到端口
9091 和 `/readyz`，因此排空 Pod 也会停止接收流量。
[GKE 直接探测 Pod IP](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources#configure_health_checks)，
所以9091端口不需要被路由器服务发布。