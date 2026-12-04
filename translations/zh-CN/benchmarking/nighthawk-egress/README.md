# Nighthawk Egress Benchmark

使用 [Nighthawk](https://github.com/envoyproxy/nighthawk) 对 Agent Substrate 出口数据平面 (`atunnel` -> `atenet-egress`) 进行基准测试。
## Architecture

```mermaid
flowchart LR
    client["nighthawk_client<br/>(host)"]
    proxy["kubectl-ate proxy actor<br/>(:19980)"]
    router["atenet-router<br/>(:8444)"]

    subgraph worker["WorkerPod (ateworker-gvisor)"]
        atunnel-ingress["ingress atunnel"]
        actor["Actor: nighthawk/tester<br/>(nighthawk_service :80)"]
        atunnel-egress["egress atunnel"]
    end

    egress["atenet-egress<br/>(HTTP / HTTPS MITM / TLS passthrough)"]
    server["nighthawk-server<br/>(:80, :443, :8443)"]

    client -->|"start test"| proxy
    proxy -->|"CONNECT to nighthawk/tester:80"| router
    router --> atunnel-ingress
    atunnel-ingress --> actor
    actor ==>|"test traffic"| atunnel-egress
    atunnel-egress ==>|"mTLS"| egress
    egress ==> server
```

## 调整
### 配置旋钮（`nighthawk-egress:` 块）
[`benchmarking/automation/tests.yaml`](../automation/tests.yaml) 中的 `type: nighthawk-egress` 条目在其 `nighthawk-egress:` 块中设置两个旋钮：
|旋钮|默认|意义|
|---|---|---|
| `envoyCpu` |必填| `deployment/atenet-egress` 中 `envoy` 和 `ext-proc` 以及 Envoy `--concurrency` 的 CPU 请求和限制。 |
| `mode` |必填| `http`、`mitm` 或 `passthrough`。 |
## 先决条件
Actor、工作池和 `nighthawk-server` 的大小超出了具有一个 Envoy 工作线程的 `atenet-egress`，因此运行测量的是网关，而不是负载生成器或源服务器。 `--cordon-system-infra-components` 使网关远离运行负载的节点。集群需要 [系统基础设施隔离](../../docs/concepts/architecture.md#system-infra-isolation) 的两个受污染节点池和一个默认池：
|节点池|尺寸示例|运行 |保存在那里 |
|---|---|---|---|
| `ate-system-infra` | 1 个 `c3-standard-22` | `atenet-egress`，被测系统，除了其他系统基础设施组件之外，不承载任何测试流量 | `--cordon-system-infra-components`添加的节点选择器和容忍度|
| `ate-postgres` | 1 个 `c3-standard-4` | Postgres |同一面旗帜|
|默认 | 2 x `c3-standard-22`（每个 22 个 vCPU，88 GiB）|带有 `nighthawk/tester` actor、`nighthawk-server` 和 `traffic-driver-invoker` 的工作单元 |其他两个池的 `NoSchedule` 污染，这些 pod 无法容忍 |
尺寸：
- `traffic-driver-template.yaml.tmpl` 为 `nighthawk/tester` 沙箱提供 16 个 vCPU 和 8 GiB，因此 `nighthawk_service` 运行下面示例 `nighthawk_client` 命令要求的 16 个工作线程 (`--concurrency 16`)，而无需 CPU 限制。
- `traffic-driver.yaml.tmpl` 为工作 Pod 请求 12 个 vCPU 和 8 GiB，并且没有设置限制，因此只有参与者自己的限制限制了负载生成器。该请求适合系统 DaemonSet 旁边的 `c3-standard-22` 节点。 Worker pod 和 `nighthawk-server` 一起请求 18 个 vCPU，因此调度程序可能会将它们放在同一个节点上；该基准测试接受这一点。
- `nighthawk-server.yaml` 与 `--concurrency 8` 一起运行 `nighthawk_test_server` 并请求 6 个 vCPU，因此 `:80`、`:443` 和 `:8443` 上的上游 HTTP 和 TLS 在网关之前不会饱和。
1. **部署了 Agent Substrate 的多节点基准集群**：
 - **现有集群**（配置了 `.ate-dev-env.sh`）：     
```bash
     E2E_ATE_ENVOY_CONCURRENCY=1 go run ./cmd/ate-setup deploy ate-system \
       --cordon-system-infra-components \
       --credential-provider='{"name":"k8s.io"}' \
       --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client
     
```
- `E2E_ATE_ENVOY_CONCURRENCY` 设置 `atenet-egress` Envoy 工作线程计数 (`--concurrency`)。 `E2E_ATE_ENVOY_CONCURRENCY=1` 测量单个 Envoy 核心，上述尺寸适用于该核心。 
- 在 `ate-system` 中配置 CA 捆绑包，以便 `atenet-egress` 信任 `:443` 上的 `nighthawk-server` 的 `servicedns` 证书。该脚本默认为一种上下文，因此命名集群的上下文：     
```bash
     KUBECTL_CONTEXT=<context> hack/setup-e2e-egress-tls-kind.sh
     
```
- 要在较小的集群上运行，请在部署之前降低 `traffic-driver.yaml.tmpl` 和 `nighthawk-server.yaml` 中的 `requests.cpu` 和 `requests.memory`。无限制的工作 Pod 向参与者提供其节点的可分配 CPU 和内存，因此在可分配 vCPU 少于 16 个的节点上，`traffic-driver-template.yaml.tmpl` 中的 `cpuMillicores` 也会降低。在没有两个污染池的集群上，省略 `--cordon-system-infra-components`；然后网关与负载共享节点。
2. **`kubectl-ate`**：`deploy-traffic-driver.sh` 将其从 `./cmd/kubectl-ate` 构建到临时目录中。
3. **Docker** 在本地运行（用于运行 `nighthawk_client`）。
## 设置
### 1.部署`nighthawk-server`
```bash
./benchmarking/nighthawk-egress/deploy.sh
```

### 2. 部署工作池、参与者模板和 `nighthawk/tester` 参与者
```bash
./benchmarking/nighthawk-egress/deploy-traffic-driver.sh
```

### 3. 将端口转发给参与者
在单独的终端中，将本地端口 `19980` 转发到 `nighthawk/tester` actor 中的 `nighthawk_service`。 `kubectl-ate proxy actor` 作为 `spiffe://cluster.local/ns/ate-system/sa/atenet-client` 连接，这是上面部署命令中的 ID：
```bash
go run ./cmd/kubectl-ate proxy actor tester -a nighthawk 19980:80
```

## 运行基准测试
针对转发端口 (`grpc://127.0.0.1:19980`) 运行 `nighthawk_client`，该端口到达 `nighthawk/tester` actor 内的 `nighthawk_service`：
```bash
docker run --rm --network=host --entrypoint /usr/local/bin/nighthawk_client envoyproxy/nighthawk-dev:latest --nighthawk-service grpc://127.0.0.1:19980 --rps 1000 --concurrency 16 --protocol http1 --duration 60  http://nighthawk-server.nighthawk.svc:80
```

Nighthawk 将 `--rps` 乘以 `--concurrency`，因此该命令的目标总共为每秒 16,000 个请求。一个 Envoy 工作线程持有的数据少于该值，因此网关饱和，输出显示其达到的速率。
有关所有命令行选项，请参阅 [Nighthawk CLI 帮助](https://github.com/envoyproxy/nighthawk#using-the-nighthawk-client-cli)。
### 目标 URL 和默认出口策略
|出口模式 |目标网址 |港口|
|---|---|---|
|明文 HTTP | `http://nighthawk-server.nighthawk.svc:80` | `80` |
| HTTPS（TLS 中间人）| `https://nighthawk-server.nighthawk.svc:443` | `443` |
| TLS 直通 | `https://nighthawk-server.nighthawk.svc:8443` | `8443` |
## 清理
删除 `nighthawk/tester` actor、actor 模板、atespace 和工作池：
```bash
./benchmarking/nighthawk-egress/deploy-traffic-driver.sh --delete
```

从 `nighthawk` 中删除 `nighthawk-server`：
```bash
./benchmarking/nighthawk-egress/deploy.sh --delete
```

这两个脚本都不会删除 `nighthawk` 命名空间。在 `deploy-traffic-driver.sh --delete` 之后用 `kubectl delete namespace nighthawk` 删除它，因为 actor、模板和 atespace 存在于 ate API 中，而不是命名空间中。