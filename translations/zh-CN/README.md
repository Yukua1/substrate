<div align="center">
<picture>
 <source media="(prefers-color-scheme: dark)" srcset="logo/ate-logo-with-border.svg">
 <img src="logo/ate-logo.svg" alt="Agent Substrate logo: a green octopus with agent puppets" width="260">
</picture>
# Agent Substrate
**为 Kubernetes 上数百万代理提供零信任沙箱。**
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Release](https://img.shields.io/github/v/release/agent-substrate/substrate)](https://github.com/agent-substrate/substrate/releases)
[![CI](https://github.com/agent-substrate/substrate/actions/workflows/pr-workflow.yaml/badge.svg?branch=main)](https://github.com/agent-substrate/substrate/actions/workflows/pr-workflow.yaml?query=branch%3Amain)
[![govulncheck](https://github.com/agent-substrate/substrate/actions/workflows/govulncheck.yaml/badge.svg)](https://github.com/agent-substrate/substrate/actions/workflows/govulncheck.yaml)
[![GitHub stars](https://img.shields.io/github/stars/agent-substrate/substrate?style=flat)](https://github.com/agent-substrate/substrate/stargazers)

[快速入门](#quickstart-development) · [安全](docs/security/security.md) · [架构](docs/concepts/architecture.md) · [贡献](CONTRIBUTING.md)
<a href="https://ate.dev">
 <img src="docs/assets/readme-hero.svg" alt="Agents are idle most of the time. Agent Substrate suspends idle agents and resumes them on request onto a small pool of warm worker pods." width="900">
</a>
</div>
## 什么是Agent Substrate？
Agent Substrate 是一个针对沙盒代理的安全强化、零信任运行时，旨在安全运行数百万个代理和工具，其密度比标准容器高 10 倍。 Substrate 专为自主代理时代而设计，可在 500 毫秒内快速恢复操作，每秒激活次数超过 500 次。代理获得独立的计算、身份、网络和存储。不可信代码无法访问敏感凭据。它支持多种沙箱技术，包括 microVM 和 gVisor，同时实现所有沙箱的一致生命周期和管理。
Agent Substrate 的核心是将更大的“参与者”集（有状态工作负载，例如代理）映射到较小的就绪“工作人员”池上。由于智能体一生中的大部分时间都在等待模型、工具或人类，因此 Substrate 会对内存中的空闲参与者进行快照，并在请求到达时恢复它们。
Substrate 是一个低意见运行时，而不是代理 SDK。它运行的工作负载不一定是人工智能代理，尽管自治的、不受信任的、大部分空闲的代理是其隔离和调度模型的目标。它在标准 Kubernetes 上运行：Pod、自动缩放、网络策略。它添加了特定于代理的调度、快照、身份和网络中介。这允许代理、推理、训练和强化学习工作负载共享一个基础设施平面。
## 安全模型
Substrate 将每个参与者视为不可信且相互敌对的，因此租户可以共享物理节点而无需共享安全边界。每个控件都在冷启动和恢复预算内运行。有关安全原则和威胁模型的完整列表，请参阅[安全指南](docs/security/security.md)。
* **始终沙箱化、VM 级边界：** 每个参与者都在专用的 [gVisor](https://gvisor.dev/) (`runsc`) 或 [Cloud Hypervisor](https://www.cloudhypervisor.org/) microVM 沙箱内运行，具有隔离的计算、网络和存储。不支持普通 Linux 容器。
* **每代理加密身份：** 默认情况下，每个活动参与者都会收到一个短期 [SPIFFE](https://spiffe.io/) X.509 证书，并且当出口策略需要时，出口网关可以按需创建每参与者 JWT。两者都带有参与者身份和atespace（Substrate命名空间分组），并且被设计为与外部身份系统联合。
* **沙箱中的零凭证：** 参与者从不持有参与者身份 JWT/证书、API 密钥或云令牌。内置出口网关 ([`atenet-egress`](docs/guides/egress-credential-injection.md)) 将凭据注入到沙箱外部已批准的出站请求中，因此提示注入或受损的代理不会泄露任何内容。
* **默认拒绝网络：** Actor 从专用网络堆栈开始，除了通过入口路由器 (`atenet-router`) 之外没有入站路径，没有横向 Actor 到 Actor 或控制平面访问，以及出站流量 [受出口网关限制](docs/guides/egress-traffic.md)。
* **边缘可插入策略：** 出口网关充当完全可替换的外部策略执行点 (PEP)，允许您附加自己的授权、DLP、提示注入扫描或云 IAM 策略引擎，而无需将策略代码放置在不受信任的沙箱内。
## 性能和多路复用
[![Agent Substrate演示](https://img.youtube.com/vi/ZEzkCFJkzjY/hq1.jpg)](https://www.youtube.com/watch?v=ZEzkCFJkzjY)
*观看 Agent Substrate 集群在 8 个物理 Pod 中复用约 250 个有状态参与者。*
该演示重点介绍了 Substrate 的核心开发人员体验和“代理基础设施”功能：
1. **Actor Teleport：** 在需要时，将 Actor 暂停并恢复到池中任何可用的 Worker 上。
2. **全状态持久性：** 在快照中捕获工作内存 (RAM) 和文件系统状态，并在整个休眠周期中完整恢复，而不会丢失正在进行的会话或工具状态。
3. **10x–30x 超额订阅：** 将大量有状态参与者的注册表复用到一小部分温暖的工作 Pod 上，仅在代理积极思考或执行工具时才为计算付费。
要在您自己的集群中重现此演示，请参阅**[计数器演示](demos/counter/README.md)**。有关更多演练，请访问 **[agent-substrate YouTube 频道](https://www.youtube.com/channel/UCN9PPqlTtVxlcpbQ-NWpfZQ)**。
## 明星历史
<a href="https://www.star-history.com/?repos=agent-substrate%2Fsubstrate&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=agent-substrate/substrate&type=date&theme=dark&legend=top-left">
    <img alt="Star history chart for agent-substrate/substrate" src="https://api.star-history.com/svg?repos=agent-substrate/substrate&type=date&legend=top-left">
  </picture>
</a>

## 框架无关和兼容性
Agent Substrate is **framework and agent harness agnostic**. Because it runs standard OCI container images inside gVisor or microVM sandboxes and enforces security outside the workload, it hosts agents built on any stack without SDK changes:

* **代理开发工具包 (ADK)：** 将调用之间的会话状态保留为参与者状态。
* **LangChain：** LangChain 代理和工具调用的嵌入式执行环境。
* **Claude Code、Codex 和 Antigravity：** 高密度、有状态的编码环境，可跨会话保持系统和文件系统状态，同时隔离不受信任的代码执行。
* **模型上下文协议 (MCP)：** 将沙盒 MCP 服务器部署为具有每个参与者身份和出口控制的 Substrate Actor。
## 生态系统和示例
* **[Agent Executor](https://github.com/google/ax)：** 分布式代理运行时，演示在 Agent Substrate 上构建安全、超可扩展的代理工具（请参阅[公告博客](https://cloud.google.com/blog/products/ai-machine-learning/agent-executor-googles-distributed-agent-runtime) 和[集成指南](https://github.com/google/ax#2-deploy-the-control-plane)）。
* **[kagent](https://github.com/kagent-dev/kagent)：** CNCF 沙盒项目和 Kubernetes 原生框架，用于构建、部署和管理 AI 代理，使用 Agent Substrate 运行沙盒、有状态代理工作负载（请参阅[公告博客](https://kagent.dev/blog/the-future-of-kagent)）。
## 状态和兼容性
Agent Substrate 已达到 1.0。我们致力于公共 API、CLI 和配置格式的兼容性和稳定性。我们将继续添加新功能，但在没有重大版本更新的情况下，我们不会破坏现有的 API 或配置格式。有关更多详细信息，请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 中的“兼容性和架构演变”。
### 支持的 Kubernetes 版本
目前我们的目标是支持 Kubernetes 的[最新稳定版本](https://kubernetes.io/releases/) 以及之前的次要版本。
## 社区
For announcements, technical discussions, and community support, please join
the **[ate-dev](https://groups.google.com/g/ate-dev)** Google Group.

我们每周四上午 10:00 至 11:00（太平洋标准时间）举办一次社区会议。
- 视频通话链接：https://meet.google.com/uhq-cxvn-dhy
- 或拨打：（美国）+1 253-289-6971 PIN 码：787 664 574 59#
- 更多电话号码：https://tel.meet/uhq-cxvn-dhy?pin=9044088223662
- [会议笔记](https://docs.google.com/document/d/1obSIvfcafLNniLYTQCcT2eCgxHqa2AQ3Ga7YTsju49s) 每周同步会议
- 所有社区会议的[录音和笔录](https://drive.google.com/corp/drive/u/0/folders/1rX1S6vPxPrR8dA1lEBuBEXkGKjHtG-mL)
我们在 CNCF slack 中也有通道； [在此请求邀请](https://slack.cncf.io/)
如果您无权访问。
- [#substrate-users](https://cloud-native.slack.com/archives/C0B6RCAJULW) 讨论使用基质。
- [#substrate-dev](https://cloud-native.slack.com/archives/C0B6M3E2J3D) 讨论开发基板。
## 开发中
请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解有关贡献的指南
该项目。 我们欢迎各种贡献，但该项目非常
年轻。 我们当前的重点是构建核心系统和演示，所以我们
可能无法审查或合并与这些贡献不一致的贡献
近期目标。
## 快速入门（开发）
快速搭建完整环境：
1. 确保您的开发计算机上安装并配置了 [Go](https://go.dev/doc/install)、[`kubectl`](https://kubernetes.io/docs/tasks/tools/) 和 [`docker`](https://www.docker.com/)。我们将通过 Go 自动管理其他依赖项，包括 [`kind`](https://kind.sigs.k8s.io/)。 
运行超过一千个沙箱的 Linux 主机还需要更大的内核邻居表（`net.ipv4.neigh.default.gc_thresh1/2/3` = 4096/16384/32768）；当主机处于默认值 1024 时，`hack/create-kind-cluster.sh` 会发出警告。
2. 运行以下步骤：
```shell
# create cluster and local registry
hack/create-kind-cluster.sh

# make ate-setup target the kind cluster; set this in every shell that runs
# ate-setup, including for the demo walkthroughs
export ATE_INSTALL_KIND=true

# install Substrate
go run ./cmd/ate-setup deploy ate-system --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client

# install counter demo
go run ./cmd/ate-setup deploy demo counter

# install kubectl-ate
go install ./cmd/kubectl-ate

# create a counter actor in the demo's atespace (--template names the
# actor template, resolved in the actor's atespace)
kubectl ate create actor my-counter-1 -a ate-demo-counter --template counter

# serve a local proxy on port 8000 that sends requests to the actor through the
# network router
kubectl ate proxy actor my-counter-1 -a ate-demo-counter
```

> [!重要]
> `{"name":"k8s.io"}` 使用空的、
> 默认拒绝命名空间策略。在演员获得证书之前
> 注入，授予其 atespace 可以读取其 Secrets 的名称空间；看到
> [启用](docs/guides/egress-credential-injection.md#enable-it)。
3. 在**单独的终端**中，发送 HTTP 请求以递增计数器：
```shell
curl -X POST -i http://localhost:8000/
```

### 自定义设置和部署
您可以使用以下命令部署或清理特定的 Agent Substrate 组件
安装脚本。有关所有选项，请参见 `go run ./cmd/ate-setup`。
```bash
# Re-deploy only ate-apiserver of the ATE system
go run ./cmd/ate-setup deploy apiserver

# Delete everything (core system and all demos)
go run ./cmd/ate-setup delete all
```

### 拆除本地 `kind` 资源
如果需要删除本地 `kind` 集群及其注册表（如果它是由 `hack/create-kind-cluster.sh` 创建的）：
```bash
./hack/delete-kind-cluster.sh
```

### GKE 快速入门
要在 Google Kubernetes Engine 上部署，请遵循官方
[GKE 安装指南](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate)。
它列出了先决条件并提供了一行安装程序命令。的
安装程序的源代码和详细选项位于
[基板-gke](https://github.com/ai-on-gke/substrate-gke)。
## 演示
We provide several sample applications demonstrating Agent Substrate's capabilities:

1. **[Counter Demo](demos/counter/README.md)**：一个有状态的 Go HTTP 服务器，演示跨挂起/恢复的状态保存，以及按需 Actor 恢复和通过 Substrate 路由器进行路由。
2. **[沙盒演示（反重力）](demos/sandbox/README.md)**：安全的沙盒执行环境（运行 Alpine Linux），允许任意 shell 执行，同时保留跨会话的文件系统状态。
3. **[Claude Code Multiplex](demos/claude-code-multiplex/README.md)**：通过将多个 Claude Code 代理复用到有限的工作人员池上来演示超额订阅物理硬件。
4. **[多模板](demos/multi-template/README.md)**：运行不同二进制文件的两个 `ActorTemplate` 共享一个 `WorkerPool`，即使模板位于不同的空间中。
5. **[请求停放](demos/parking/README.md)**：超额订阅池，其中路由器保留入站请求，直到工作线程释放，而不是返回 `503`。
### Documentation & Guides
* [Architecture](docs/concepts/architecture.md): How the control plane, node supervisor, and networking stack fit together.
* [API Configuration Guide](docs/reference/api-guide.md): Detailed reference for configuring WorkerPools, ActorTemplates, Secrets, and Volumes.
* [Full CLI Documentation](docs/reference/kubectl-ate.md): Installation and usage for `kubectl-ate`.
* [Glossary](docs/reference/glossary.md): Core terms (Actor, Atespace, ActorTemplate, WorkerPool, Worker, ate-api-server, atenet, atelet, ateworker) and how they relate.
* [Integration Repositories](docs/project/integration-repos.md): Where integrations live, how their repositories are named, and how fixes flow back to core.
* [Observability Guide](docs/guides/observability.md): Guide to actor logging, metrics, and distributed tracing.
* [Extending Substrate](docs/security/extensibility.md): How to augment or replace the built-in ingress and egress gateways.
* [Authentication Guide](docs/guides/authentication.md): Which credential people, pods and CI jobs should use with the Substrate API, and how to trust more JWT issuers.
* [Actor JWTs](docs/guides/actor-jwts.md): What an actor JWT contains, how relying parties verify it, and how to rotate the signing key.
* [Federating actor JWTs](docs/guides/actor-jwt-federation.md): Serve the actor JWT issuer publicly and set up a relying party outside the cluster to trust it.
* [Rotating the actor JWT signing key](docs/guides/actor-jwt-key-rotation.md): The rotation steps, how long to wait between them, and replacing a compromised key.
* [Egress Traffic](docs/guides/egress-traffic.md): Which protocols an Actor may reach the outside world with and which are blocked.
* [Enabling man-in-the-middle (MITM) interception for Actor Egress policy](docs/guides/egress-trust-bundle.md): Egress policies such as header injection depend on MITM interception of Actor traffic. This guide explains how an Actor should be configured to enable interception.
* [Request Parking](docs/concepts/request-parking.md): How the router parks requests through transient worker-pool saturation.
* [Sandbox Asset Cache](docs/concepts/sandbox-asset-cache.md): How a node caches the sandbox binaries actors run on, decides which runtimes it needs, and evicts to a budget.
* [Upgrade Runbook](docs/guides/upgrade.md): Upgrade a running install to a newer supported release, and roll back if needed.
* [Node Storage](docs/guides/node-storage.md): How to give snapshot I/O its own disk.
* [Security Guide](docs/security/security.md): Security overview, security principles, and threat modeling.
* [Benchmarking Guide](docs/guides/benchmarking.md): Locust-based load tests, monitoring stack, and the orchestrated benchmark harness.

## 旅游
### 命令
* `cmd/ateapi`：核心控制平面 API 服务器，公开 gRPC 端点来管理参与者和工作人员生命周期。
* `cmd/atelet`：节点级 DaemonSet，用于监督物理工作 Pod、协调快照并管理状态传输。
* `cmd/atecontroller`：协调 WorkerPool 自定义资源的 Kubernetes 控制器。
* `cmd/ate-idp-server`：提供依赖方用于验证参与者 JWT 的 OpenID 发现文档和密钥集。
* `cmd/atenet`：提供 Envoy 路由和代理 sidecar 的组合网络控制器。
* `cmd/ateworker-gvisor`：一个内部 Pod 助手，在沙盒工作 Pod 内运行，以执行 `runsc` 检查点和恢复命令。
* `cmd/ateworker-microvm`：`ateworker-gvisor` 的 microVM 对等体，将 actor 作为云管理程序 VM 运行。
* `cmd/podcertcontroller`：一个“polyfill”，为 Pod 证书签名者提供
 最终将在上游 Kubernetes 中发布（具有不同的名称）。
* `cmd/kubectl-ate`：用于管理 Agent Substrate 资源的 CLI 工具。请参阅其[自述文件](docs/reference/kubectl-ate.md)。
* `cmd/benchmarking`：负载测试使用的合成工作负载，包括 `glutton`，它按需消耗 RAM、磁盘和文件描述符。
* `demos/`：演示 Agent Substrate 功能的示例应用程序。