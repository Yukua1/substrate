---
title: "Claude Code Multiplexing"
linkTitle: "Claude Code Multiplexing"
weight: 7
estimated_time: "15 mins"
card_icon: "fa-solid fa-robot"
description: >
  Multiplex three Claude Code agents onto two worker pods with automatic suspend and resume.
---
# Claude 代码多重演示
三个 Claude-Code 驱动的代理共享两个 Agent Substrate Pod 的演示。仪表板在获取任务时恢复代理，并在任务结束时暂停代理，因此集群运行*比代理更少的 Pod*。
**演练视频（150 秒）：** https://storage.googleapis.com/yojowa-claw-demo-screenshots/multiplex-demo-2026-05-18-captions.webm
该视频显示了端到端的三代理轮换：排队→运行→完成，第三个代理暂停，而另外两个代理运行，以及任务完成时基质循环 Pod 所有权。
> [!注意]
> 该演示有意为三个代理提供**两个 Pod** 来练习基板的挂起/恢复路径。相同的模式规模——三个吊舱中十名特工，二十个吊舱中一百名特工。
## 这显示了什么
- 三个 Claude Code 代理（`luna`、`mars`、`orion`）注册为 Substrate actor。
- 一个 `WorkerPool` 的两个吊舱。
- 一个小型 Web UI，可驱动针对随机空闲代理的“分配任务”，呈现每个代理的排队/运行/已完成徽章状态，并恢复和挂起代理以进行匹配。
- Substrate 处理困难部分：挂起时的状态快照、调度决策、pod 可用时的恢复正确性。
该demo使用ateapi控制平面来管理Actor，不发送
工作负载 HTTP 流量通过 `atenet-router`，因此它不使用
`ate-target-actor` 路由头。
## 观众
本指南假设您了解 Kubernetes 和代理运行时的一般形式（自主性 + LLM API 访问）。它**不**假定之前有 Substrate 经验。
## 先决条件
- 安装了 Agent Substrate 的 k8s 集群，如 [快速入门](../../README.md#quickstart-development) 中所示
 （在 shell 中导出 `ATE_INSTALL_KIND=true`）或 [GKE 快速入门](../../README.md#gke-quickstart)。
- 针对该集群配置的 `kubectl`（仪表板通过 [`client-go`](https://github.com/kubernetes/client-go) 使用操作员的 kubeconfig 进行 Pod 日志读取）。
- 网络到达底层 **api** gRPC 服务 (`api.ate-system:443`)。从集群外部，仪表板自行进行端口转发。如果您将仪表板作为集群中的 Pod 运行，请将其命名空间标记为 `ate.dev/api-access=true`，因为 ate-system 的 NetworkPolicies 仅允许来自标记命名空间的 API 客户端（请参阅 [`ate-system-networkpolicies.yaml`](../../manifests/ate-install/ate-system-networkpolicies.yaml)）。
- **Anthropic API 密钥**（代理称为 Claude）。
- 安装时设置的快照位置 (`SNAPSHOT_LOCATION`)。代理的快照存储在那里。
- Substrate 安装使用的映像注册表 (`KO_DOCKER_REPO`)。部署步骤使用 sha256 固定引用构建工作负载映像并将其推送到该注册表。
- `docker buildx`（部署函数构建工作负载映像 - 基于 Dockerfile 的 `node:20-slim` + Claude 代码包装器，而不是 Go 二进制文件，因此 `ko` 不适用于工作负载本身）。 `docker` 还需要对该注册表的推送访问权限；对于 `gcr.io`，运行 `gcloud auth configure-docker gcr.io`。
## 成分
|路径|目的|
|---|---|
| `demos/claude-code-multiplex/claude-code-multiplex.yaml.tmpl` |命名空间和 WorkerPool 清单 |
| `demos/claude-code-multiplex/agent-*-template.yaml.tmpl` |每个代理一个 protojson ActorTemplate，通过 `kubectl ate create actor-template` 的 ate API 创建 |
| `cmd/ate-setup/internal/demos/claudemultiplex/` |安装程序的演示包，位于 `deploy demo claude-code-multiplex` / `delete demo claude-code-multiplex` 后面 |
| `demos/claude-code-multiplex/workload/` |代理容器镜像源（Dockerfile + 连接 Claude 代码的入口点；由部署步骤构建和推送）|
| `demos/claude-code-multiplex/ui/` |与集群对话的静态仪表板 (`index.html` + `server.go`) |
## 如何运行
### 1. 部署演示
从存储库根目录，使用环境中的 Anthropic 密钥：
```bash
ANTHROPIC_API_KEY=sk-ant-... \
go run ./cmd/ate-setup deploy demo claude-code-multiplex
```

这将创建 `claude-multiplex-demo` 命名空间及其 2-pod `WorkerPool`，然后创建 `claude-multiplex-demo` atespace 和其中名为 `agent-luna`、`agent-mars`、`agent-orion` 的三个 actor 模板，等待每个模板的黄金快照，并创建三个 actor（`luna`、`mars`、`orion`），每个 actor 都有一个允许其到达 `api.anthropic.com:443` 的出口策略。出口网关传递该 TLS，并在没有策略的情况下拒绝来自参与者的所有流量。演员们开始被停职；仪表板恢复它们。在后台，部署函数使用 `docker buildx` 构建工作负载映像，将其推送到 `${KO_DOCKER_REPO}/claude-multiplex-demo-workload`，解析推送的 sha256 摘要，并在应用时将摘要固定引用和 `ANTHROPIC_API_KEY` 替换到代理模板中。
### 2.启动仪表板
仪表板是一个小型 Go HTTP 服务器，它从底层 **ateapi** gRPC 服务（镜像 `demos/sandbox/client/main.go` 中的模式）读取工作线程和参与者状态，并通过 [`client-go`](https://github.com/kubernetes/client-go) 从 Kubernetes API 读取 Pod 日志，并在任务开始和结束时恢复和挂起代理。没有 `kubectl` 进程调用。
从仓库根目录：
```bash
cd demos/claude-code-multiplex/ui
PORT=8090 go run .
```

或者构建一个二进制文件：
```bash
cd demos/claude-code-multiplex/ui
go build -o ui-server .
PORT=8090 ./ui-server
```

无论哪种方式，UI 都在 `http://localhost:8090`（或您选择的任何 `PORT`）上提供。
环境变量：
|瓦尔 |默认|目的|
|---|---|---|
| `PORT` | `8080` |仪表板绑定的 TCP 端口（当两者位于同一主机上时，选择 `≠ ATEAPI_ADDR` 的端口）。 |
| `ATEAPI_ADDR` |空 |底层ateapi gRPC服务的地址。空：仪表板端口转发到 `ate-system` 本身中的 `svc/api`。 |
| `DEMO_NAMESPACE` | `claude-multiplex-demo` |仪表板过滤并读取 pod 日志的 Kubernetes 命名空间。 |
`GET /healthz` 报告 kube 客户端是否获取了集群上下文 (`logs:true|false`) — 对于启动服务器后的快速冒烟测试很有用。
### 3. 驱动演示
单击“分配任务”。 UI 随机选择一个空闲代理并为其分配固定时间的任务。任务及其时间安排仅存在于仪表板中；恢复的代理在循环中运行 `claude --print`（请参阅 [`workload/run.sh`](workload/run.sh)），其日志显示回复。手表：
- 徽章显示 `queued`，直到仪表板恢复代理，然后显示 `running`。如果两个 pod 都持有正在运行任务的代理，则任务将保持 `queued` 状态，直到其中一个 pod 完成。
- 时间到时，徽章会翻转为 `completed`，仪表板会暂停代理，拍摄其状态快照并释放其 pod 以执行下一个任务。
对于三个代理和两个 Pod，最多同时运行两个代理，第三个任务等待 Pod。
## 设置
除了中的设置之外，安装程序还会读取此设置
[docs/guides/operator-install.md](../../docs/guides/operator-install.md#settings)，通过相同的
环境变量和配置文件通道。
|关键|环境变量|旗帜|默认 |适用于 |
|------------------------|----------------------|-------------|------------|------------|
| `demo.anthropicAPIKey` | `ANTHROPIC_API_KEY` | —（无旗帜）| —（秘密）| （全球）|
这是一个秘密，因此它没有标志，并且运行报告会为其打印 `<set>`。
## 上游拦截器在这个演示中起作用
该演示目前在运行时针对两个 Substrate 问题应用了解决方法。有关详细信息和解决方法，请参阅链接的问题线程。
- **`#189`** — Atelet OCI 捆绑间隙（`Args`、`Secret`、符号链接）。
- **`#197` Bug 3** — Atelet 符号链接解析。
## 拆解
从仓库根目录：
```bash
go run ./cmd/ate-setup delete demo claude-code-multiplex
```

这将删除演示的参与者、模板、atespace 和 `claude-multiplex-demo` 命名空间以及部署步骤在其中创建的所有内容。您还可以在各自的终端中停止端口转发和仪表板进程。