---
title: "Quickstart & Installation"
linkTitle: "Quickstart"
weight: 2
aliases:
  - "/docs/getting-started/"
description: >
  Deploy Agent Substrate on a local kind cluster and invoke your first stateful actor.
---
# 快速入门和安装
在本地 [kind](https://kind.sigs.k8s.io/) 集群上部署 Agent Substrate 控制平面和有状态 **Counter** 示例应用程序。
> [!注意]
> **先决条件：** 确保安装 [Go](https://go.dev/doc/install)、[`kubectl`](https://kubernetes.io/docs/tasks/tools/) 和 [Docker](https://www.docker.com/)（[`kind`](https://kind.sigs.k8s.io/) 通过 Go 自动管理）。运行超过一千个沙箱的 Linux 主机还需要更大的内核邻居表（`net.ipv4.neigh.default.gc_thresh1/2/3` = 4096/16384/32768）；当主机处于默认值 1024 时，`hack/create-kind-cluster.sh` 会发出警告。
## 1. 克隆存储库
将存储库（如果还没有）和 `cd` 克隆到其中：
```bash
git clone https://github.com/agent-substrate/substrate.git
cd substrate
```

## 2. 部署 Agent Substrate 并创建 Actor
从存储库根运行以下命令以配置本地 `kind` 集群、安装 Agent Substrate 并创建 `counter` actor：
```bash
# 1. Create a local kind cluster and image registry (IPv4; IP_FAMILY=dual|ipv6 overrides)
hack/create-kind-cluster.sh

# 2. Target the local kind cluster in every shell that runs ate-setup
export ATE_INSTALL_KIND=true

# 3. Install Agent Substrate, PostgreSQL, and snapshot storage (rustfs)
go run ./cmd/ate-setup deploy ate-system --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client

# 4. Deploy the Counter sample application
go run ./cmd/ate-setup deploy demo counter

# 5. Install the kubectl-ate CLI plugin and create a stateful actor
go install ./cmd/kubectl-ate
kubectl ate create actor my-counter-1 -a ate-demo-counter --template counter

# 6. Serve a local proxy on port 8000 that sends requests to the actor through the router
kubectl ate proxy actor my-counter-1 -a ate-demo-counter
```

> [!重要]
> `{"name":"k8s.io"}` 使用空的默认拒绝命名空间策略部署捆绑的凭据提供程序。在参与者可以注入凭证之前，请为其 atespace 授予它可以读取其 Secret 的名称空间；请参阅[出口凭证注入](../guides/egress-credential-injection.md#enable-it)。
**拆卸：** 完成后，使用以下命令删除本地集群和注册表：
```bash
./hack/delete-kind-cluster.sh
```

## 3. 快照和遥测配置
在 `kind` 中，快照存储在集群内与 S3 兼容的 `rustfs` 服务 (`BUCKET_NAME=ate-snapshots`) 中，遥测数据导出到本地 OpenTelemetry Collector (`manifests/ate-install/kind/ate-otel-config.yaml`)：
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ate-otel-config
  namespace: ate-system
data:
  OTEL_EXPORTER_OTLP_ENDPOINT: http://opentelemetry-collector.otel-system.svc:4317
  OTEL_METRIC_EXPORT_INTERVAL: "10000"
  OTEL_METRIC_EXPORT_TIMEOUT: "10000"
  OTEL_LOGS_EXPORTER: otlp
---
# ActorTemplate snapshotConfig from the counter demo
snapshotConfig:
  preferredFidelity: SNAPSHOT_FIDELITY_MEMORY
```

该模板未设置 `storageLocation`，因此其快照位于 ate-api-server 的 `--snapshot-location` 下。类型配置文件指向本地 `rustfs` 存储桶 `gs://ate-snapshots/`。
## 4. 验证您的运行演员
当 `kubectl ate proxy actor` 在第一个终端中运行时，打开 **第二个终端** 并发送 HTTP `POST` 请求来唤醒并增加您的 actor：
```bash
curl -X POST -i http://localhost:8000/
```

多次运行 `curl` 命令 — 每个请求都会路由到 `my-counter-1` 并递增其状态内存计数器。当 Actor 空闲时，Substrate 将其内存和文件系统状态检查点到存储并释放工作 Pod；下一个 `curl` 请求会在 500 毫秒内自动恢复 Actor，且其计数器状态完好无损。
> [!提示]
> **在 Google Kubernetes Engine (GKE) 上运行？** 遵循官方 [GKE 安装指南](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate)。