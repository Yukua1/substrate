---
title: "Multi-Template WorkerPool"
linkTitle: "Multi-Template WorkerPool"
weight: 4
estimated_time: "5 mins"
card_icon: "fa-solid fa-layer-group"
description: >
  Share a single WorkerPool across multiple ActorTemplates and atespaces using label selectors.
---
# 多模板演示
该演示显示**两个不同的 actor 模板运行两个不同的二进制文件
可以共享单个 `WorkerPool` - 即使模板位于不同的空间**。
每个模板通过 `workerSelector` 控制池中的标签选择器
针对池的标签 — 池选择是集群范围内的，不受 atespace 限制
或命名空间。
## 先决条件
- 安装了 Agent Substrate 的 Kubernetes 集群，如 [快速入门](../../docs/get-started/quickstart.md) 或 [Operator 安装指南](../../docs/guides/operator-install.md) 中所述。
- `atenet-router`配置有`--ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client`（`ATE_INGRESS_ALLOWED_SPIFFE_IDS`）；请参阅[演员的进入](../../docs/guides/operator-install.md#ingress-to-actors)。
- `ate-setup deploy demo` 的快照位置（`SNAPSHOT_LOCATION`，请参阅[快照存储](../../docs/guides/operator-install.md#snapshot-storage)）和映像存储库（`KO_DOCKER_REPO` 或 `--config` 中的 `ko.dockerRepo`）。在 [kind](https://kind.sigs.k8s.io/) 上，`export ATE_INSTALL_KIND=true` 自动配置本地默认值（`gs://ate-snapshots/` 和 `localhost:5001`）。
## 如何在 Agent Substrate 上运行
### 1. 构建和部署
```bash
go run ./cmd/ate-setup deploy demo multi-template
```

该命令将：
- 使用 `ko` 构建 `counter` 和 `fspersist` 图像。
- 在`ate-demo-multi-template-pool`中创建一个`WorkerPool`（`shared-pool`）
 命名空间（`multi-template.yaml.tmpl`）。
- 创建 2 个 atespaces — `ate-demo-multi-template-counter` 和
 `ate-demo-multi-template-fspersist` — 以及每个中的演员模板：
 `counter` (`counter-template.yaml.tmpl`) 和 `fspersist`
 (`fspersist-template.yaml.tmpl`)，两者都通过相同的方式选择池
 `workerSelector` 标签并与 `kubectl ate create actor-template` 一起应用。
- 等到两个模板的黄金快照都构建完成。
### 2.为每个模板创建一个演员
每个 actor 进入其模板的 atespace（`--template` 命名模板，在 actor 的 atespace 中解析）：
```bash
# Install the CLI as a kubectl plugin if not already installed
go install ./cmd/kubectl-ate

# Create two actors from different templates, one per atespace.
kubectl ate create actor c1 -a ate-demo-multi-template-counter --template counter
kubectl ate create actor f1 -a ate-demo-multi-template-fspersist --template fspersist
```

### 3. 演员代理
为每个参与者启动本地代理：
```bash
kubectl ate proxy actor c1 8000:80 -a ate-demo-multi-template-counter &
PROXY_C1=$!
kubectl ate proxy actor f1 8001:80 -a ate-demo-multi-template-fspersist &
PROXY_F1=$!
```

## 如何使用
当您通过代理发送 HTTP 请求时，`atenet-router` 会自动将 Actor 激活（恢复）到可用的工作 Pod 上并路由流量：
```bash
# counter binary
curl -s http://localhost:8000
# -> preserved memory count: 1 | preserved file counter: 1 | preserved rootfs counter: 1

# fspersist binary
curl -s http://localhost:8001
# -> pod: <ip>
#    --- history ---
#    pod=<ip> | count=0 | time=<timestamp>
```

确认两个演员都落在 `shared-pool` 中的工人身上：
```bash
kubectl ate get workers
```

`counter` actor 在每个请求上增加其内存中、持久卷 (`/home/counter/a.txt`) 和 rootfs (`/rootfs-counter.txt`) 计数器，而 `fspersist` 在每个请求上在其历史文件中添加一行。挂起并重新请求参与者会在整个快照/恢复周期中保留该状态：
```bash
kubectl ate suspend actor f1 -a ate-demo-multi-template-fspersist
curl -s http://localhost:8001  # history persists; count keeps climbing
```

## 如何卸载
停止后台代理进程并删除演示。这将删除参与者、模板、atespace，然后删除池及其命名空间：
```bash
kill "$PROXY_C1" "$PROXY_F1"
go run ./cmd/ate-setup delete demo multi-template
```
