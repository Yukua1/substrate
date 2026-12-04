---
title: "Interactive Sandbox"
linkTitle: "Interactive Sandbox"
weight: 2
estimated_time: "5 mins"
card_icon: "fa-solid fa-terminal"
description: >
  Execute interactive shell commands inside an isolated Alpine container with stateful snapshots.
---
# 沙盒演示
该目录包含在 Agent Substrate 上运行的有状态沙箱执行环境的演示。
它在沙盒隔离容器（Alpine Linux）中运行命令，并在挂起和恢复期间保留容器文件系统和内存状态。 `sandbox-client` 将每个命令作为 `sh -c` 发送到 `/process`，这会为每个请求生成一个新的子进程，因此工作目录更改 (`cd`) 和 shell 变量在命令之间重置，而写入容器内的文件在请求和快照中保持不变。
> [!警告]
> **安全免责声明：** 该演示不受任何授权检查的保护，沙箱参与者将执行任何客户端提供的命令而不进行验证。不要在生产中部署此配置或将其暴露给不受信任的网络。
## 成分
1. **沙盒服务器 (`main.go`)**：在 Agent Substrate actor 内运行的应用程序。它公开了一个 `/process` 端点，该端点在新的子进程中运行每个命令，而容器中的文件跨请求持续存在。
2. **沙箱客户端 (`client/`)**：一个 CLI REPL 工具，允许您与沙箱参与者交互交互。
## Prerequisites

- A Kubernetes cluster with Agent Substrate installed as in the [Quickstart](../../docs/get-started/quickstart.md) or [Operator Install Guide](../../docs/guides/operator-install.md).
- `atenet-router` configured with `--ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client` (`ATE_INGRESS_ALLOWED_SPIFFE_IDS`); see [Ingress to actors](../../docs/guides/operator-install.md#ingress-to-actors).
- A snapshot location (`SNAPSHOT_LOCATION`, see [Snapshot storage](../../docs/guides/operator-install.md#snapshot-storage)) and image repository (`KO_DOCKER_REPO`, or `ko.dockerRepo` in `--config`) for `ate-setup deploy demo`. On [kind](https://kind.sigs.k8s.io/), `export ATE_INSTALL_KIND=true` configures local defaults (`gs://ate-snapshots/` and `localhost:5001`) automatically.
- `kubectl-ate` CLI installed (`go install ./cmd/kubectl-ate`).

## How to Run on Agent Substrate

### 1. Build and Deploy

使用 `ate-setup` 构建映像并将演示部署到集群：
```bash
go run ./cmd/ate-setup deploy demo sandbox
```

该命令将：
- 基于Alpine Linux构建沙箱服务器镜像。
- 创建 `ate-demo-sandbox` 命名空间和 `WorkerPool` (`sandbox.yaml.tmpl`)。
- 创建 `ate-demo-sandbox` atespace 和 `sandbox-template` actor
 其中的模板（`sandbox-template.yaml.tmpl`，应用
 `kubectl ate create actor-template`）。
- 等待模板的黄金快照构建完成。
使用以下命令检查模板：
```bash
kubectl ate get actor-template sandbox-template -a ate-demo-sandbox
```

### 2. 创建沙盒 Actor
使用选定的名称（例如 `my-sandbox-1`）在演示的 atespace 中创建沙箱 actor。 `--template` 在演员的空间中命名模板：
```bash
kubectl ate create actor my-sandbox-1 -a ate-demo-sandbox --template sandbox-template
```

### 3. Actor 的代理
在单独的终端中启动 actor 的本地代理：
```bash
kubectl ate proxy actor my-sandbox-1 -a ate-demo-sandbox
```

## 如何使用客户端
构建并运行客户端 REPL：
```bash
go build -o bin/sandbox-client ./demos/sandbox/client

./bin/sandbox-client --atenet=localhost:8000 --atespace=ate-demo-sandbox --name=my-sandbox-1
```

进入 `sandbox>` 提示符后，您可以运行命令：
```text
sandbox> ls -la
sandbox> pwd
sandbox> echo "Hello" > test.txt
sandbox> cat test.txt
```

输入 `exit` 离开。这将自动触发演员的暂停。
To resume the actor non-interactively and verify `test.txt` persisted across the snapshot, pipe commands into `sandbox-client`:

```bash
printf 'cat test.txt\nexit\n' | \
  ./bin/sandbox-client --atenet=localhost:8000 --atespace=ate-demo-sandbox --name=my-sandbox-1
```

要永久删除暂停的演员：
```bash
kubectl ate delete actor my-sandbox-1 -a ate-demo-sandbox
```

## How to Uninstall

要从集群中删除沙箱演示资源（参与者、模板、atespace、workerpool 和命名空间），请运行：
```bash
go run ./cmd/ate-setup delete demo sandbox
```
