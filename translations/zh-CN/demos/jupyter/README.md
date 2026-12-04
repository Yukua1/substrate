---
title: "Jupyter Notebook"
linkTitle: "Jupyter Notebook"
weight: 3
estimated_time: "10 mins"
card_icon: "fa-solid fa-book-open"
description: >
  Run an unmodified Jupyter Notebook container that checkpoints on suspend and resumes on browser access.
---
# Jupyter 笔记本演示
该演示在 Agent Substrate 上运行 Jupyter Notebook。它展示了未修改的容器映像 (`quay.io/jupyter/base-notebook`) 如何作为 Substrate actor 运行，在通过浏览器访问时在挂起时检查点并恢复。
## 先决条件
- 安装了 Agent Substrate 的 Kubernetes 集群，如 [快速入门](../../docs/get-started/quickstart.md) 或 [Operator 安装指南](../../docs/guides/operator-install.md) 中所述。
- `atenet-router`配置有`--ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client`（`ATE_INGRESS_ALLOWED_SPIFFE_IDS`）；请参阅[演员的进入](../../docs/guides/operator-install.md#ingress-to-actors)。
- `ate-setup deploy demo` 的快照位置（`SNAPSHOT_LOCATION`，请参阅[快照存储](../../docs/guides/operator-install.md#snapshot-storage)）和映像存储库（`KO_DOCKER_REPO` 或 `--config` 中的 `ko.dockerRepo`）。在 [kind](https://kind.sigs.k8s.io/) 上，`export ATE_INSTALL_KIND=true` 自动配置本地默认值（`gs://ate-snapshots/` 和 `localhost:5001`）。
## 部署 Jupyter Notebook 演示
```bash
go run ./cmd/ate-setup deploy demo jupyter
```

## 创建并访问您的 Jupyter Actor
部署基础架构和模板后，您可以创建 Jupyter Notebook 的实例（参与者）。
### 1. 创建演员
首先，确保您已安装 `kubectl-ate` CLI：
```bash
go install ./cmd/kubectl-ate
```

部署在 `ate-demo-jupyter` 中创建了 `jupyter` actor 模板
空间。在那里创建你的 `jupyter-notebook` actor（`--template` 命名
演员空间中的模板）：
```bash
kubectl ate create actor jupyter-notebook -a ate-demo-jupyter --template jupyter
```

### 2.通过代理访问Jupyter
1. **启动本地actor代理：**
让它在单独的终端中运行：   
```bash
   kubectl ate proxy actor jupyter-notebook 8888:80 -a ate-demo-jupyter
   
```

2. **从命令行验证或打开浏览器：**
查询 Jupyter 服务器 `/api` 端点以唤醒 actor 并确认其正在服务（`HEAD /lab` 通过 `curl -I` 返回 `405 Method Not Allowed`）：   
```bash
   curl -s http://localhost:8888/api
   
```

或者打开网络浏览器并访问 `http://localhost:8888/lab`。
JupyterLab 界面无需密码即可打开，因为模板通过了 `--ServerApp.token=''` 和 `--ServerApp.password=''`。
创建一个新笔记本并尝试运行：
```python
print("hello world")
```

### 3. 暂停和恢复笔记本
使用完笔记本后，检查点并暂停 actor：
```bash
kubectl ate suspend actor jupyter-notebook -a ate-demo-jupyter
```

检查演员状态以确认其已暂停：
```bash
kubectl ate get actor jupyter-notebook -a ate-demo-jupyter
```
`STATE` 列显示 `ACTOR_STATE_SUSPENDED`。
要**恢复**笔记本，您可以通过 CLI 显式恢复它：
```bash
kubectl ate resume actor jupyter-notebook -a ate-demo-jupyter
```

或者在 actor 暂停时在浏览器中刷新 `http://localhost:8888/lab`（或运行 `curl -s http://localhost:8888/api`）。 `atenet-router` 自动从快照恢复参与者并处理请求。
## 清理
停止代理终端中的 `kubectl ate proxy actor` 进程，然后卸载演示部署。这将删除演示的 actor、`jupyter` actor 模板、`ate-demo-jupyter` atespace、`jupyter` `WorkerPool` 和 `ate-demo-jupyter` 命名空间：
```bash
go run ./cmd/ate-setup delete demo jupyter
```
