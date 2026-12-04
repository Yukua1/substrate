---
title: "Pluggable Egress Networking"
linkTitle: "Pluggable Egress Networking"
weight: 6
estimated_time: "10 mins"
card_icon: "fa-solid fa-shield-halved"
description: >
  Tunnel and authenticate outbound actor traffic over mTLS using Envoy or agentgateway.
---
# 出口演示 — 可插拔出口网络
该演示展示了 Actor 的出站流量通过一个透明的隧道进行传输。
出口网关**和**由参与者身份验证**，端到端。运行相同的演示
使用 Envoy 或 [agentgateway](https://agentgateway.dev/)。
Actor 是一个微型服务，它接受 `{"url":"..."}`、执行 HTTP `GET` 并返回
上游响应。 Actor 认为它直接拨打纯 HTTP — 但其出口是
被拦截并通过 mTLS 传送到网关，以验证谁在发出请求。
## 它展示了什么
```text
  ┌─────────────────── worker pod ────────────────────┐
  │  Actor (gVisor)                                     │
  │  GET http://<dst-ip>:80/   (plain HTTP)             │
  │        │                                            │
  │        ▼  nftables REDIRECT                         │
  │  atunnel egress  ──(mTLS with the actor's own       │
  │        │            certificate + bare CONNECT)     │
  └────────┼────────────────────────────────────────────┘
           ▼
  ┌──────────── atenet-egress pod ───────────────────┐
  │  Egress Gateway                            │
  │    • downstream mTLS, trusted by actor-id CA      │
  │    • terminates HTTP CONNECT                      │
  │    • verifies Actor identity with the ATE API     │
  │    • forwards to the CONNECT authority            │
  │           │                                       │
  └───────────┼───────────────────────────────────────┘
              ▼
     real destination (the CONNECT authority, an IP:port)
```

1. **指南 1 - 网关接受 CONNECT + mTLS。** `atenet-egress` 终止参与者的 mTLS `CONNECT` 并
 到所请求目的地的隧道。
2. **指南 2 — 透明拦截。** `nftables` 将 actor TCP 出口重定向到 `atunnel`，
 将其包装在 mTLS + `CONNECT` 中。
3. **指南 3 — 仅 HTTP 参与者，证书携带身份。** 参与者仅拨打普通电话
 HTTP。 atunnel 提供演员自己的证书 — 由 ateapi 为每个演员铸造
 actor-identity CA，携带 `ActorIdentity` X.509 扩展 — 并发送裸 `CONNECT`
 根本没有参与者路由标头。
4. **身份认证。** 网关需要客户端签名的证书
 参与者身份 CA，因此非参与者客户端在握手时被拒绝。它授权
 针对 ATE API 的证书并拒绝它，除非经过认证的 **UID** 与真实的、
 `RUNNING`演员。
5. **策略授权。** 通过隧道的内容将根据 Actor 的进行检查
 `EgressPolicy`。网关可以读取的请求（明文 HTTP 或它终止的 TLS）是
 根据请求决定：规则按顺序排列，通过其 `Host` 和演员拨打的地址，
 第一个匹配获胜，请求将发送到该规则检查的内容。 TLS 名称为 `https`
 规则覆盖仅由匹配的 `tls_passthrough` 规则允许。没有政策的演员
 根本没有隧道。
## 选择一个数据平面
数据平面是在安装 `ate-system` 时选择的，而不是在安装此演示时选择的。安装为
在[快速入门](../../README.md#quickstart-development) 或
[GKE 快速入门](../../README.md#gke-quickstart)；对于代理网关，添加
`--atenet-dataplane=agentgateway` 至 `deploy ate-system`。 Actor、ActorTemplate、工作池、
测试和手动演练在其他方面是相同的。
| |特使 |代理网关 |
| ---| ---| ---|
|用 | 选择`--atenet-dataplane=envoy`（默认）| `--atenet-dataplane=agentgateway` |
|出口路由 |动态转发代理 |来自 CONNECT 权威的动态后端 |
|演员认证|同地atenet `ext_proc` |内置`substrateEgress`策略|
|配置| `atenet-egress.yaml` 中的 Envoy 引导程序 |静态代理网关 ConfigMap 覆盖 |
|访问日志 |以 `[egress]` 开头的文本，包括演员 SAN |结构化日志包括`substrate.connect.authority` |
实验性额外出口`ext_proc`服务当前需要Envoy；安装程序
使用 agentgateway 拒绝该选项，而不是默默地忽略它。
## 成分
- **Egress 应用程序 (`main.go`)** — Actor：`POST /` 获取 HTTP(S) URL 并返回状态，
 身体，并遵守协议。 `POST /websocket` 探测 `ws` 或 `wss` 原点； `POST /grpc` 使
 一元和流式 gRPC 调用，如下所述； `POST /connect` 向转发代理发送 HTTP
 CONNECT（以明文或通过 TLS）并返回其答案。
- **出口网关** — `atenet-egress` 部署。 Envoy 使用协同定位的atenet `ext_proc`
 以 `--mode=egress` 开头的容器； agentgateway 使用其内置 `substrateEgress` 策略
 并且不需要那个边车。安装程序呈现匹配的配置和容器。
- **出口选择加入** — `ate-api-server --default-egress-gateway-address=atenet-egress.ate-system.svc:443`
 （设置在 `manifests/ate-install/ate-api-server.yaml` 中）。 ateapi 将地址标记到每个
 atelet `Run`/`Restore`，在集群范围内打开隧道出口。
- **出口策略** — 网关默认拒绝，因此演示 Actor 需要 `EgressPolicy`
 在其获取成功之前。 `kubectl ate create egress-policy` 从清单创建一个
 （下面的步骤 3）`kubectl ate get egress-policy` 读回它； e2e 套件创建他们的
 与`e2e.EnsureEgressPolicy`。 `all` 规则重现策略前的行为。
- **参与者身份信任** — 网关安装 `actor-id-ca-certs` Secret，这是仅证书副本
 `ate-setup` 从 `actor-id-ca-pool` 派生的参与者身份 CA 根（也
 持有 CA 签名密钥并且故意“不”安装在这里）。
## 先决条件
- 安装了 Agent Substrate 的 k8s 集群，如 [快速入门](../../README.md#quickstart-development) 中所示
 （在 shell 中导出 `ATE_INSTALL_KIND=true`）或 [GKE 快速入门](../../README.md#gke-quickstart)，使用数据平面
 [上面选择](#choose-a-dataplane)。出口由上面的 ateapi 标志启用。
- `kubectl` 和 `kubectl-ate` (`go install ./cmd/kubectl-ate`)。
## 部署演示装置
```bash
go run ./cmd/ate-setup deploy demo egress
```

安装应用工作池，创建 `ate-demo-egress` atespace 并
通过 ate 的 `egress` ActorTemplate（底层资源，而不是 CRD）
API，并阻塞直到构建模板的黄金快照：
```bash
kubectl ate get actor-template egress -a ate-demo-egress
```

## 运行自动化测试（最简单）
```bash
./demos/egress/test-egress.sh
```

它检测已部署的数据平面，部署集群内 HTTP 目标，创建并恢复 Actor，
然后断言：
- **积极** — 真实 Actor 的出口到达目标 (`HTTP 200`) *通过网关*
 （目标将网关的 IP 视为其客户端），网关记录 CONNECT。特使的日志
 包括演员证书SAN； AgentGateway的结构化日志包含权限；
- **负面** — 持有有效 *pod* 身份但没有参与者证书的 pod 无法打开
 完全隧道：网关信任参与者身份 CA，因此 mTLS 握手是
 在应答任何 CONNECT 之前被拒绝。
添加 `--cleanup` 以删除脚本创建的所有内容。
### HTTPS 和 WebSocket E2E 测试
两种受支持的出口数据平面都会拦截 HTTPS 策略流量。演员
通过其预计的 CA 捆绑包信任网关；网关验证每个
针对服务 DNS CA 的本地测试源。 [出口协议测试
Runbook](../../docs/dev/mitm-egress-test-runbook.md) 在 Kind 上设置此信任
并运行 HTTP、HTTPS、WebSocket 和延迟恢复测试。
## 手动演练
```bash
# 1. An in-cluster target the Actor will fetch (any HTTP server works).
kubectl create namespace egress-target
kubectl -n egress-target create deployment whoami --image=traefik/whoami
kubectl -n egress-target expose deployment whoami --port=80
TARGET_IP=$(kubectl -n egress-target get svc whoami -o jsonpath='{.spec.clusterIP}')

# 2. Create and resume an Actor in the demo's atespace: --template
#    resolves the template by name within the actor's own atespace.
kubectl ate create actor egress-demo -a ate-demo-egress --template egress
kubectl ate resume actor egress-demo -a ate-demo-egress   # wait for ACTOR_STATE_RUNNING

# 3. Allow the Actor's egress; without a policy the gateway denies everything.
#    Any host or address: cleartext HTTP on any port, and HTTPS on 443,
#    intercepted by the gateway.
kubectl ate create egress-policy egress-demo -a ate-demo-egress -f - <<'EOF'
rules:
- http: {hostnames: ["*"], ports: {all: {}}}
- https: {hostnames: ["*"]}
EOF

# 4. Drive the Actor's egress through the ingress gateway. The gateway caches a
#    missing policy as deny for 10s (--egress-policy-cache-ttl), so a fetch tried
#    before step 3 keeps failing for up to that long after the policy appears.
kubectl ate proxy actor egress-demo 8000:80 -a ate-demo-egress &
curl -s -X POST http://localhost:8000/ \
  -H 'Content-Type: application/json' \
  -d "{\"url\":\"http://${TARGET_IP}:80/\"}"
```

JSON 正文中的 URL 选择 Actor 的出口目的地。
### 观察什么
与特使：
```bash
# The egress gateway logs each tunneled CONNECT against the verified peer certificate:
kubectl -n ate-system logs deploy/atenet-egress -c envoy | grep '\[egress\]'
#   [egress] authority=<TARGET_IP>:80 peer_san=spiffe://substrate-actor.local/worker-for-actor/ate-demo-egress/egress-demo … code=200 …

# The co-located ext_proc sidecar logs the identity decision, including the UID it authorized on:
kubectl -n ate-system logs deploy/atenet-egress -c ext-proc | grep -i 'egress tunnel opened\|egress denied'
#   egress tunnel opened: an address rule allows the destination  leg=egress actor=ate-demo-egress/egress-demo actorUid=… destination=<TARGET_IP>:80 rule=0
```

使用代理网关：
```bash
# The structured access log includes the CONNECT authority:
kubectl -n ate-system logs deploy/atenet-egress -c agentgateway \
  | grep 'substrate.connect.authority'
```

`whoami` 主体显示 `RemoteAddr: <atenet-egress pod IP>` — 证明请求已发出
*通过*网关而不是直接。
## 同一隧道上的 gRPC
`POST /grpc` 与 `{"target":"<ip>:<port>","message":"hello","streamCount":2,"bidiCount":2}` 使
Actor 将该地址作为明文 HTTP/2 gRPC 服务器拨号并返回返回的内容：
```json
{
  "message": "hello",
  "stream": [{"message":"hello","index":0},{"message":"hello","index":1}],
  "bidi":   [{"message":"hello-0","index":0},{"message":"hello-1","index":1}],
  "code":   "OK"
}
```

每个流形状一个 RPC，因为每个形状在网络路径上的失败情况不同：
- **一元 `Echo`** — 始终运行。它的状态在响应正文*之后*到达预告片，其中
 `code` 报告的内容以及删除预告片或降级到 HTTP/1.1 的路径无法做到的内容
 产生。
- **服务器流式 `EchoStream`** — 当 `streamCount` 为正时。多帧超过一帧
 保持打开的连接。
- **双向 `EchoBidi`** — 当 `bidiCount` 为正时。 Actor 仅发送每条消息
 读取前一个的响应后，然后半关闭请求方向，同时
 回应方向仍然开放。一条将两个方向序列化的路径挂在这里
 比回答简短。
网关终止 `CONNECT` 并中继不透明的 TCP，因此所有这些都不会受到影响。一个
失败的 RPC 应答 `502`，并且仍然在同一字段中携带其 gRPC 代码。
`internal/e2e/suites/networking` 根据 `testserver` 夹具的 `grpc` 驱动此端点
子命令（`internal/e2e/fixtures/testserver`，由 `e2e.DeployServerPod` 从共享
服务器 Pod 清单）在 `TestActorEgressGRPC` 中；相同的固定装置，或任何可访问的 h2c gRPC 服务器
来自集群，适用于手动运行。
## 注意/限制
- 网关**验证**身份（这是一个真实的正在运行的演员吗？）并**授权**
 针对演员的 `EgressPolicy` 的目的地。同样的`ext_proc`也可以替代
 `https` 规则允许的带有 HTTPS 上游凭证的占位符请求标头 — 请参阅
 [文档/指南/egress-credential-injection.md](../../docs/guides/egress-credential-injection.md)。
- 身份完全来自参与者证书：读取 atespace、参与者名称和 UID
 `ActorIdentity` 扩展中的 UID 与现场演员相匹配，因此
 证书无法在其参与者被删除并以相同名称重新创建后继续存在。什么都没有
 参与者可以写入 CONNECT 来做出决定。
## 清理
```bash
./demos/egress/test-egress.sh --cleanup
go run ./cmd/ate-setup delete demo egress
```
