# Kind 上的出口协议测试
统一出口网关拦截HTTPS策略规则的TLS。它呈现
发送给参与者的出口 CA 证书并验证原始证书
它的上游连接。端到端网络测试使用由以下机构签名的本地源
集群服务-DNS CA，因此网关必须信任该 CA 及其
正常的公共根源。
CI 工作流程安装两个出口 ActorTemplates，添加服务 DNS CA
使用 `hack/setup-e2e-egress-tls-kind.sh` 到网关的上游根，并且
在 gVisor 和 microVM 上运行网络套件。下面的命令重现
本地设置。
## 先决条件
按照[开发快速入门](../../README.md#quickstart-development)
适用于 Go、Docker、`kubectl` 和 Kind。 microVM 通道还需要 KVM 和
在[本地运行 microVM 运行时](microvm-local.md) 中进行设置。
## 安装集群和灯具
```bash
./hack/create-kind-cluster.sh
kubectl config use-context kind-kind
ATE_CREDENTIAL_PROVIDER='{"name":"k8s.io"}' go run ./cmd/ate-setup --kind deploy ate-system
```

部署两个出口 ActorTemplate 并将本地来源信任添加到当前
网关：
```bash
ATE_CREDENTIAL_PROVIDER='{"name":"k8s.io"}' go run ./cmd/ate-setup --kind deploy demo egress
ATE_CREDENTIAL_PROVIDER='{"name":"k8s.io"}' go run ./cmd/ate-setup --kind deploy demo egress-microvm
./hack/setup-e2e-egress-tls-kind.sh
```

信任设置保留公共根，添加服务 DNS CA，并等待
即将推出的出口部署。测试源使用其服务 DNS 名称
对于 SNI。参与者通过其网关验证网关的铸造证书
预计出口信任包。
## 运行网络测试
运行 gVisor 通道：
```bash
hack/run-e2e-kind.sh ./internal/e2e/suites/networking -run '^TestActorEgress' -v -args --no-color
```

在同一集群上按顺序运行 microVM 通道：
```bash
E2E_SANDBOX_CLASS=microvm hack/run-e2e-kind.sh ./internal/e2e/suites/networking -run '^TestActorEgress|^TestMicroVMClockAfterDelayedRestore' -v -args --no-color
```

HTTPS 协议测试检查对本地 TLS 的已验证 HTTP/1.1 请求
起源于端口 8443。WebSocket 测试检查 `ws` 和 `wss`
在源端收到任何消息之前，升级会被 HTTP 403 拒绝。
延迟恢复测试会在 Actor 完成后颁发新的原始证书
暂停，然后检查恢复的 microVM 是否可以完成 TLS 请求。
## 故障排除
```bash
kubectl --context kind-kind get pods -n ate-system -o wide
kubectl --context kind-kind get workerpools -A
kubectl --context kind-kind get pods -A -l ate.dev/worker-pool -o wide
kubectl --context kind-kind -n ate-system logs deploy/atenet-egress -c envoy --tail=300
```

对于 AgentGateway，最后一个命令使用 `-c agentgateway`。对于本地 TLS
失败，检查 `setup-e2e-egress-tls-kind.sh` 是否完成并且测试是否完成
URL 使用源的服务 DNS 名称。
如果 AgentGateway 入口路由器返回带有“动态后端”的 HTTP 503
解析为环回或链接本地地址`，检查其
`config.backend.allowDynamicLoopback` 设置。路由器启用此功能是因为
通过经过身份验证的隧道连接到达参与者本地目的地，
不在路由器本身上。出口网关禁用此设置。
更改此启动设置需要重新启动路由器；一个配置映射
单独重新加载并不适用它。