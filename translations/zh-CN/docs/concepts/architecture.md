---
title: "Architecture"
linkTitle: "Architecture"
weight: 1
description: >
  The components of Agent Substrate and how actors, workers, and the control plane interact.
---
# 代理底层架构
## 概述
Agent Substrate 是一个针对沙盒代理的安全强化、零信任运行时，旨在安全运行数百万个代理和工具，其密度比标准容器高 10 倍。 Substrate 专为自主代理时代而设计，可在 500 毫秒内快速恢复操作，每秒激活次数超过 500 次。代理获得独立的计算、身份、网络和存储。不可信代码无法访问敏感凭据。它支持多种沙箱技术，包括 microVM 和 gVisor，同时实现所有沙箱的一致生命周期和管理。
Agent Substrate 的核心是映射一组更大的“参与者”（诸如此类的应用程序）
作为代理人）到一小部分准备好的“工人”上，依靠
事实上，类似代理的应用程序大部分时间都处于空闲状态
实现重度复用。 它提供了管理演员的功能
生命周期（例如创建/销毁、暂停/恢复），将参与者实际分配给工作人员
时间，并将传入流量路由给他们。

## 问题陈述
代理和“类似代理”的工作负载通常非常突发，花费了大部分时间
他们等待输入或事件的时间，然后处理这些事件，然后继续
回到等待。 他们真正花在工作上的时间往往很短，
他们等待的时间可能是无限的。 因为他们经常跑步
不受信任的逻辑，它们通常在沙箱中运行，这意味着它们通常是
单租户实例，而且数量很多。
## 核心概念和方法
### 术语：“演员”
Agent Substrate 致力于解决“类似代理”工作负载的这些问题。
我们经常简单地说“代理”，但重要的是要澄清“类似代理”
工作负载不一定是真正的人工智能代理。 在大多数文档中我们
相反，使用术语“参与者”来指代类似代理的工作负载的实例。
### 将 Actor 生命周期与 Worker 解耦（Kubernetes Pod）
由于许多代理运行不受信任的代码，因此我们需要在某些代理的沙箱中运行它们
排序。 Agent Substrate 旨在支持多种沙箱技术
[gVisor](http://gvisor.dev) 和 microVM，例如
[Kata Containers](https://katacontainers.io/) 是受欢迎的选择。两者都
其中恰好支持挂起和恢复的概念，这是 Agent Substrate 功能的核心。
Agent Substrate 从暂停和恢复开始。 当演员闲着的时候，我们
暂停它，这会释放它正在消耗的资源。 当活动来临时
在需要处理的情况下，我们恢复演员。 为了避免延迟
通过 Kubernetes 调度程序，我们预先启动长时间运行的“worker”
Pod，只是等待工作的沙箱。 当事件发生时，我们
将其分配给一个工作人员，该工作人员将恢复该工作人员中的演员。 我们现在可以
将大量的 Actor 复用到少量的 Worker 上，这
使我们能够实现更高的密度和效率，同时还减少
延迟。
### 集中控制平面
Agent Substrate 包括一个小型、集中的控制平面组件，
专注于参与者（代理沙箱）的高规模、QPS 和低延迟暂停/恢复操作。它依赖 Kubernetes 控制平面进行基础设施和工作线程 (Pod) 调配，这些低频操作与 Kubernetes 在基础设施生命周期管理和工作负载资源隔离方面的优势非常契合。
### 代理感知路由
为了实现actor的按需恢复，我们需要能够捕获和
检查网络流量。 Agent Substrate 包括一个轻量级、
基底感知网络代理，可以检查传入流量并触发
根据需要恢复演员。
### 权衡和设计考虑
当然，天下没有免费的午餐，这些方法已经
权衡。
首先，我们用一个问题（许多空闲 Pod 消耗资源）来换取另一个问题。
以这种规模进行挂起和恢复会引入大数据管理
问题。 我们需要存储数百万参与者的状态，这些状态可以更新
经常。 Agent Substrate 平衡快速局部重新激活与持久性
远程存储：`atelet` 保留参与者最新快照的节点本地副本
挂起后，该节点上的后续恢复避免对象存储
往返，但本地副本是短暂的（仅保留到
`--snapshot-detach-delay`) 和异步暂停风险状态丢失，如果节点
在后台上传完成之前失败（请参阅 [Actor 生命周期](#actor-lifecycle)）。
其次，专门的控制平面必须与 Kubernetes 干净地集成
同时强化自己的安全边界。 `ate-api-server` 认证
调用者通过 mTLS 和 OIDC 授权每个 atespace 的每个 RPC
OpenFGA 模型，而 `atecontroller` 协调声明性 `WorkerPool` CRD
进入 Kubernetes 部署。
第三，随着参与者在工作人员上和工作人员之外复用，操作员需要
参与者级别和池级别的可见性。 Agent Substrate 发出 OpenTelemetry
跨其组件的指标、结构化日志和生命周期事件，以便
操作员可以监控工作人员容量、跟踪暂停/恢复延迟，以及
通过容器日志关联参与者一生中的活动（请参阅
[可观测性](../guides/observability.md)指南)。
## 北极星指标
Agent Substrate 是一项雄心勃勃的努力。 让我们专注于正确的事情
问题，我们已经确定了一些北极星指标和目标。
* 激活延迟：从收到唤醒事件到唤醒事件发生的时间
 代理可以接收流量。 
- 目标：95% 时为 100 毫秒
 * 规模：可支持的代理总数（活动的和空闲的）
 在单个集群中。 
- 目标：10亿
 * 吞吐量：每秒可处理的唤醒事件数
 单个集群。 
- 目标：1000/秒
## 角色
有几种不同的角色与系统交互：
1) **集群管理员**：这些人拥有 Kubernetes 集群并
 对其整体健康状况和性能负责。 如果代理
 Substrate 需要更多容量，这些人负责管理诸如
 集群自动缩放、节点配置等。 他们可能不知道
 需要直接与 Agent Substrate 进行大量交互（如果有的话）。
2) **Substrate 管理员**：这些人是设置和拥有 Agent 的人
 Kubernetes 集群中的 Substrate 实例。 他们显然知道
 它运行在 Kubernetes 集群中，负责
 为其配置 Kubernetes 资源（例如 WorkerPools）。
3) **代理开发人员**：这些人将代理部署到基底中
 供用户或更高级别的系统使用。他们可能必须意识到
 他们正在使用 Kubernetes（一些概念表示为 CRD，
 例如 WorkerPools），或者他们可能使用更高级别的 API
 它本身在底层使用 Agent Substrate。 ActorTemplates 被管理
 通过底层 API (`kubectl-ate`)，而不是通过 Kubernetes。
4) **代理用户**：这些是与运行在代理中的代理进行交互的人
 基材。 他们可能是构建在其之上的应用程序的最终用户
 Agent Substrate 的，或者它们可能是正在使用的更高级别的系统
 Agent Substrate 作为构建块。他们不需要知道
 他们正在使用 Kubernetes。
## 与 Kubernetes 的关系
Kubernetes 是运行现代工作负载的行业标准平台。 它
旨在支持广泛的工作负载，并且可以扩展到非常大的
集群。 Agent Substrate 利用 Kubernetes 进行基础设施配置和工作人员生命周期管理 (Kubernetes Pods)。它构建在 Pod 和 Pod 自动缩放等 Kubernetes 功能之上，而 Agent Substrate 提供特定于代理的调度和控制，以实现更低的延迟。使用 Kubernetes 作为底层系统，可以对端到端代理部署所需的所有工作负载类型进行一致的基础设施管理，并允许对跨越代理、推理和训练周期的 RL 场景进行整体基础设施优化。
### 为什么我们需要一个专门的 Agent Substrate 控制平面？ 
* 空闲 Pod 仍然消耗资源。 虽然 Kubernetes 具有很强的可扩展性，
 计算能力是有限的并且具有实际成本。 无论我们谈论的是
 CPU 时间、内存空间或只是每个节点的 Pod 数量，类似于代理
 工作量对于效率来说非常糟糕。 
* Kubernetes API 服务器并非设计用于处理数百万资源。 
它擅长跨多个控制器异步协调资源，
 但它不太擅长存储大量离散资源，
 或用于处理大量写入流量。 
* 在 Kubernetes 上调度工作负载需要多个异步进程
 收敛，再加上几个网络跃点，再加上图像拉取和其他步骤，
 这可以加起来。 让 Pod 在几秒钟内运行起来非常棒
 当 Pod 将运行数小时或数天时，但对于将运行的工作负载
 对于毫秒到低位秒，这种延迟是不可接受的。 
* 状态管理困难。 Kubernetes 提供了 API 来管理
 状态（PersistentVolumes），但它不是为数百万卷设计的，
 数据量差异很大，高附加和分离
 速度。
为 Actor 使用专门的 Agent Substrate 控制平面使我们能够实现大规模和低延迟的控制。我们仍然依赖 Kubernetes 进行基础设施配置，例如工作 Pod 和工作负载隔离，而这正是 Kubernetes 所擅长的。
## 高层设计
Substrate 管理员将 Agent Substrate 部署到 Kubernetes 集群中。 他们
配置将用于执行参与者的 WorkerPool 并准备
使用的基板的控制平面。 Worker Pod 已启动，等待
作业。
代理开发人员定义一个 ActorTemplate（一个 ate API 资源），它描述了它的内容
意味着实例化该参与者 - 要运行什么 OCI 映像、它有多少内存
需求、行为参数等。Agent Substrate 使用 ActorTemplate
创建演员的“黄金快照”，用于快速启动
未来该演员的实例。
代理用户（或更高级别的系统）发出实例化请求
演员。 它们指定要使用的 ActorTemplate 以及其他参数。 的
Agent Substrate 在其控制平面存储中创建一条 Actor 记录，该记录
跟踪该参与者的状态（挂起或运行）。
当针对该 actor 实例的请求传入时，Agent Substrate 的代理
拦截请求。 它在控制平面中查找以确定是否
actor当前是否正在运行。 如果没有，它将演员分配给工人，
其中涉及告诉节点级组件（“atelet”）恢复
actor对该节点上的worker的最新快照。 那么请求是
转发给演员。
最终，用户（或更高级别的系统）完成了演员的工作，或者它
已经闲置了一段时间了。 它可以请求Agent Substrate暂停
演员，拍摄快照并释放工人。 下次请求时
为该演员出场，它将再次恢复，可能在不同的地方
工人。
## API 资源模型
Agent Substrate 根据资源将资源分为两组
持久性要求和状态转换的频率。
### 系统配置（声明式）
这些资源定义了系统的预期状态。它们用于
管理操作和参与者环境定义。
* **WorkerPool** (Kubernetes CRD)：定义“温”计算池
 容量。它管理一组已初始化并准备就绪的备用工作节点
 接收恢复的演员状态。可选 `spec.template` 字段配置
 Worker Pod 节点选择、容忍度、优先级和节点关联性。
* **SandboxConfig** (Kubernetes CRD)：集群范围的资源，列出了
 沙箱类的沙箱运行时版本和资产（`gvisor` 或
 `microvm`）。每个 `WorkerPool` 解析其类的 `SandboxConfig`。
* **ActorTemplate**（使用 API 资源）：一个不可变的定义
 演员版。它封装了容器镜像、配置和
 生成“黄金”快照所需的环境。 Actor 模板是
 通过底层 gRPC API 创建和管理（例如`kubectl ate
 创建参与者模板`）并存储在控制平面状态存储中；他们
 不是 Kubernetes 对象。
### 动态实例状态（基于数据库）
这些资源代表了个体的高频、短暂状态。
演员和工人。它们以高性能、低延迟的状态存储
存储（PostgreSQL）支持实时操作。
* **Actor**：ActorTemplate 的特定实例。演员记录曲目
 其全球唯一标识符、物理位置（Worker IP）、生命周期
 状态（例如 `RUNNING` 或 `SUSPENDED`）以及特定于版本的状态元数据。
* **Worker**：WorkerPool 中 Worker Pod 的表示。它跟踪
 工作人员的唯一标识符、状态（`ACTIVE`、`UNAVAILABLE` 或
 `DRAINING`)、容量和分配的资源以及当前的 Actor
 主机（每个由 `ActorAssignment` 子资源表示）。
### 架构原理
Agent Substrate 利用这种双层模型来优化可靠性
和性能：
1. **可扩展性**：减轻高频、大规模管理的负担
 数以百万计的演员到专门的国营商店防止压倒
 主集群控制平面每秒有数千次更新。
2. **延迟**：实现100ms恢复需要低延迟状态
 绕过最终的查找和原子工作分配
 标准 Kubernetes API 服务器的一致性和可变延迟。
3. **治理**：保留基础设施资源（WorkerPools、
 SandboxConfigs）作为 Kubernetes 对象允许平台团队应用
 熟悉底层的 RBAC、审计和策略执行
 基础架构，同时管理工作负载定义 (ActorTemplates)
 相反，通过底层 API 进行身份验证和授权
 调用者本身（参见 [authentication.md](../guides/authentication.md) 和
 [授权.md](../guides/authorization.md))。
### 资源模型
上述 Kubernetes 资源和控制平面记录及其
关系和多重性（UML 类图）：
```mermaid
classDiagram
    namespace kube-apiserver {
        class WorkerPool {
            <<CRD>>
        }
        class SandboxConfig {
            <<CRD>>
        }
        class Deployment
        class WorkerPod {
            ateworker
        }
    }

    namespace ate-api-server {
        class ActorTemplate {
            <<record>>
        }
        class Actor {
            <<record>>
            status.state
            status.snapshots
        }
        class Worker {
            <<record>>
            status.state
            status.ips
        }
        class ActorAssignment {
            <<subresource>>
        }
    }

    ActorTemplate ..> WorkerPool : worker_selector (labels)
    WorkerPool ..> SandboxConfig : sandboxClasses
    WorkerPool ..> Deployment : reconciled by atecontroller
    Deployment "1" *-- "*" WorkerPod : manages
    Actor "*" --> "1" ActorTemplate : actor_template
    Worker "1" *-- "*" ActorAssignment
    ActorAssignment "0..1" --> "1" Actor : actor
    Worker "1" --> "1" WorkerPod : maps to
```

## 系统组件
### 控制平面 (`ate-api-server`)
系统的大脑。它向数据平面和 CLI 公开了 gRPC API
管理参与者的生命周期。
* **State Store**：跟踪参与者到工作人员的映射
 PostgreSQL 存储。
* **调度程序**：为恢复请求选择一个准备好的工作人员。
* **工作流程引擎**：编排多步骤恢复/挂起序列
 （锁获取、存储下载、沙箱恢复）。
* **身份验证和授权**：[身份验证](../guides/authentication.md)
 每个 RPC 和 [授权](../guides/authorization.md) 每个 atespace 都有一个
 嵌入式 OpenFGA 模型。
### 节点管理器 (`atelet` + `ateworker`)
节点级子系统管理沙箱的物理执行和快照的移动。
* **atelet**：作为 DaemonSet 在每个节点上运行的轻量级管理程序。它管理本地工作单元并与控制平面通信。
* **ateworker**：在每个物理工作单元 pod 内运行的工作单元容器映像（`ateworker-gvisor` 或 `ateworker-microvm`，每个沙箱类一个）。它为`atelet`提供gRPC接口来触发`RunWorkload`、`CheckpointWorkload`和`RestoreWorkload`操作。这种分离可确保物理 Pod 生命周期与沙盒代理进程保持分离。
* **生命周期管理**：`ateworker` 进程调用沙箱运行时来检查点或恢复物理 Pod 边界内的进程 - 用于 gVisor 的 `runsc` 或用于 microVM 的 Kata + Cloud Hypervisor 堆栈。 （注意：gVisor 后端当前需要带有 `--allow-connected-on-save` 标志的 `runsc` 版本，以解决检查点期间网络恢复中的错误。）
* **存储移动器**：外部快照通过*对象存储插件*移动，这是一个通过其 pod 中的 Unix 套接字为 `objectstore.v1` gRPC API 提供服务的 sidecar。 `atelet`的sidecar（`NodeProvider`）上传并获取快照的文件； `ate-api-server` 的 sidecar (`ControlProvider`) 复制并删除整个快照。两个主进程都不会与快照的对象存储进行对话。树内插件 `cmd/objectstore-plugin` 通过 GCS 或 S3 支持 API； sidecar 上的 `ATE_STORAGE_BACKEND`（未设置或 `gcs` 或带有 `AWS_*` 变量的 `s3`）选择哪个，请参阅 `manifests/ate-install/atelet.yaml`、`ate-api-server.yaml` 和 S3 示例的种类覆盖。相同的 `atelet` sidecar 服务于 `AssetProvider`，它获取每个沙箱资产；仅当插件无法提供 `gs://` 资产时，`atelet` 才会匿名读取该资产，这涵盖了 `gs://gvisor` 等公共存储桶。该插件会在 `atelet` 无法读取的地方暂存每个下载，并仅在其 sha256 匹配时将其复制到 `atelet` 的缓存中；它拒绝快照位置下的任何 URL。 `atelet` 再次验证 sha256，并且没有自己的对象存储凭据或设置。
* **沙箱资产缓存**：`atelet` 保留每个 Actor 运行的沙箱二进制文件的一个节点本地内容寻址缓存，并为每个 Actor 提供硬链接到其中，在写入 Worker 的沙箱运行时文件时将每个本地 Worker 的默认运行时链接到 Worker 的目录下，并逐出字节预算，而不占用 Actor 或 Worker 仍然使用的任何内容。请参阅[沙盒资源缓存](sandbox-asset-cache.md)页面。
### 沙箱类
`WorkerPool` 选择一个**沙箱类**（`spec.sandboxClasses[].name`），每个类都有一个匹配的 `ateworker` 图像。沙箱二进制文件本身并未烘焙到工作映像中。它们在运行时来自 `WorkerPool` 解析其类的集群范围 [`SandboxConfig`](../reference/api-guide.md#3-sandboxconfig-the-sandbox-itself)（显式 `configRef`，否则为类默认值）。每个快照都会记录其所采用的沙箱运行时，并且内存恢复在仍然提供该运行时的工作线程上运行，因此恢复在运行时升级中保持可重现。有关类之间工作负载可见的差异，请参阅[沙盒类](../reference/sandbox-classes.md)。
* **gVisor**（`ateworker-gvisor`，默认值）：在 `runsc` 下运行工作负载以进行内核级沙箱。暂停和恢复使用 gVisor 的沙盒进程树本机检查点/恢复。 `DurableDir` 卷和每个容器的 rootfs 覆盖保存为单独的文件系统检查点包（`fs/` 和 `rootfs/`）。 `MEMORY` 快照将它们从进程检查点中分离出来。 `VOLUMES` 和 `ROOTFS` 快照仅保存 `runsc fscheckpoint` 所需的捆绑包，不带内存，并在冷启动时恢复它们。
* **microVM** (`ateworker-microvm`)：在 [Cloud Hypervisor](https://www.cloudhypervisor.org/) VMM 上的 [Kata Containers](https://katacontainers.io/) 来宾内运行工作负载。暂停和恢复捕获仅内存 VM 快照，并使用 `userfaultfd` 内存需求分页按需恢复。容器 rootfs 写入由主机支持：覆盖层在主机上组装（只读 OCI 映像下层加上每个 actor 可写的上层），并通过单个 virtio-fs 共享提供给来宾，因此它们消耗可回收的主机页面缓存而不是来宾 RAM，并且 `ROOTFS` 和 `MEMORY` 快照将上层作为其自己的 tar 传送（`ROOTFS` 恢复将其放回并冷启动）。 `DurableDir` 卷通过相同的共享进行传输，并且同样作为 tar 进行传送，因此 `VOLUMES` 快照可以在没有任何来宾内存的情况下捕获它们。每个卷都是共享的一个子目录，因此参与者可以拥有多个卷，而无需额外的设备成本。
### 网络堆栈 (`atenet` + `atunnel`)
处理参与者感知的入口路由、按需恢复和策略强制的出口。
* **入口路由**：`atenet-router` 使用 `ext_proc` 外部运行 Envoy
 处理器。高阶系统连接到路由器并提供
 `ate-target-actor` 中的演员目标为 `<atespace>/<actor>`。 
ext_proc 调用控制平面来恢复 Actor 并解析其
 当前的工人分配。 `Host` 保留申请权限并执行
 不选择演员。
* **Worker Tunnel**：解决分配后，`atenet-router` 打开一个
 mTLS `CONNECT` 隧道到端口 8443 上工作线程的 `atunnel` 侦听器。 
由 `ateworker` 托管的 `atunnel` 将请求转发给活动 Actor
 它的私有 veth 接口。 Worker pod 端口 80 不是直接 Actor 入口
 路径。通过 `--upstream-connect=false`，Envoy 路由器可以到达
 `atunnel` 通过端口 443 上的 HTTPS。
* **任意端口入口**：客户端到达 Actor 上除
 它的默认值 (80)，带有 HTTP `CONNECT` 请求，在
 权限（例如 `CONNECT <actor-dns>:9090`），而不是单独的标头
 或领域。 `atenet-router` 在专用侦听器上终止 `CONNECT`
 并通过与以下相同的入口路径重新进入隧道流量
 普通请求，因此长寿命隧道内的每个请求仍然
 恢复 Actor 并在移动工作人员时独立重新路由它。仅
 目前支持通过隧道的 HTTP(S) 流量；原始 TCP 或其他
 非默认端口上的非 HTTP 协议尚无法通过这种方式访问。
* **出口过滤和凭证注入**：来自某个网络的出站流量
 Actor 通过 `atunnel` 到 `atenet-egress` 进行隧道传输，这强制执行
 目的地策略并解决凭证替换效应，而无需
 将环境秘密放入沙箱中（请参阅
 [网络出口合约](../guides/network-egress.md) 和
 [出口凭证注入](../guides/egress-credential-injection.md))。
* **延迟**：通过绕过 Kubernetes 的最终一致性并执行原子物理分配，数据平面针对低延迟激活进行了优化。
### 系统基础设施隔离
系统基础设施组件，例如 ate-api-server、atenet-router、atenet-egress
和 postgres，可以保存在它们自己的节点上，远离工作线程，所以
工人或演员负载的爆发不能让他们挨饿。下
`--cordon-system-infra-components`，这些工作负载选择节点标签并
容忍匹配的 `NoSchedule` 污点：
* `ate.dev/workloadType=ate-system-infra`：每个人共享的一个小池
 除 postgres 之外的系统基础设施工作负载。每个工作负载的副本都是分散的
 尽最大努力跨其节点。
* `ate.dev/workloadType=ate-postgres`：仅用于 postgres 的单节点池，
 在 postgres 卷的区域中。
## 演员生命周期
Actor 的生命周期遵循状态驱动的序列。请求到达
actor通过网络堆栈，如果是的话，它将恢复到worker上
暂停（UML序列图）：
```mermaid
sequenceDiagram
    actor Client
    participant Gateway as atenet-router
    participant API as ate-api-server
    participant Atelet as atelet
    participant Tunnel as ateworker / atunnel
    participant A as Actor
    participant Store as snapshot storage

    Client->>Gateway: HTTP request (ate-target-actor)
    Gateway->>API: ResumeActor(atespace, actor name)
    API->>Atelet: Restore
    Store-->>Atelet: download snapshot
    Atelet->>Tunnel: RestoreWorkload
    Note over Tunnel: restore sandbox and activate Actor network
    Tunnel-->>Atelet: ready
    Atelet-->>API: worker pod IP
    API-->>Gateway: worker assignment
    Gateway->>Tunnel: mTLS CONNECT tunnel to worker port 8443
    Tunnel->>A: forward request to Actor port
    A-->>Tunnel: response
    Tunnel-->>Gateway: response
    Gateway-->>Client: response
    Note over API,Store: later: an explicit SuspendActor checkpoints the actor and frees the worker
```

Actor 的 `state` 通过以下状态移动（UML 状态机图）：
```mermaid
stateDiagram-v2
    [*] --> SUSPENDED : CreateActor
    SUSPENDED --> RESUMING : ResumeActor
    RESUMING --> RUNNING : restore / boot complete
    RUNNING --> SUSPENDING : SuspendActor
    SUSPENDING --> SUSPENDED : checkpoint complete
    SUSPENDED --> [*] : DeleteActor
```

同步和异步`SuspendActor`都经过`SUSPENDING`，
将演员留在 `SUSPENDED` 中，并在 `SUSPENDED` 上保留快照的本地副本
节点（`locality`）。它们的不同之处在于快照上传到对象的时间
存储：
* 异步挂起（默认）后，`SuspendActor` 立即返回
 写入本地检查点时，带有 `PENDING` `durableSnapshot`。 
`atelet`在后台上传快照（`--snapshot-upload-delay`）
 并报告它，这标志着 `durableSnapshot` `COMPLETED`。 
* 同步挂起后，`atelet` 上传之前的快照
 `SuspendActor` 返回，因此 `durableSnapshot` 立即
 `COMPLETED`。 
* 虽然最新快照有 `locality`，但 `ResumeActor` 从
 该节点上的本地文件。暂停后的 `--snapshot-detach-delay`（或
 在 `ResumeActor` 期间，当该节点没有空间时），`atelet` 删除
 本地文件（需要时先上传快照），清除`locality`
 和`status.assignedNode`。
`SUSPENDED` actor 上的 `SuspendActor` 在任一模式下都按原样返回。
### 第一阶段：创造 (`CreateActor`)
用户或框架使用唯一 ID 和对 `CreateActor` 的引用来调用 `CreateActor`
`ActorTemplate`。
* **State**：演员在数据库中注册状态
 `ACTOR_STATE_SUSPENDED`。
* **状态**：记录在数据库中使用元数据进行初始化，并且
 **黄金快照**（版本 0）源自相关的参考
 演员模板。这确保了演员可以立即补充水分，变得温暖
 工人在第一次请求时。
### 第 2 阶段：激活 (`ResumeActor`)
由网关处的入站请求或显式 API 调用触发。
1. **触发**：网关暂停请求并向控制平面请求
 演员的位置。
2. **任务**：控制平面从控制平面中获取一名温暖的工人
 `WorkerPool`。
3. **Hydration**：`atelet` 主管与工作容器内的 `ateworker` 进程协调，将 ActorTemplate 的黄金外部快照（用于首次运行）或 Actor 自己的外部快照（用于重复运行）恢复到沙箱中。
4. **状态**：状态转换为 `ACTOR_STATE_RUNNING`。该演员现在拥有
 活跃的工作人员 IP。
5. **响应**：控制平面将工作分配返回给
 网关。网关打开一条到 `atunnel` 的经过身份验证的隧道
 worker，它将原始请求转发给活动的 Actor。
### 第 3 阶段：休眠 (`SuspendActor`)
由显式 `SuspendActor` 调用触发。
1. **检查点**：`atelet` 指示 `ateworker` 冻结进程并捕获内存+磁盘快照。
2. **持久性**：`atelet` 在本地保存快照副本
 节点并将其上传到持久存储（例如 GCS）。与
 `DURABILITY_MODE_SYNCHRONOUS` 上传在 `SuspendActor` 之前完成
 返回。使用异步默认 `SuspendActor` 返回一次
 本地检查点写入，`atelet`在后台上传。
3. **回收**：物理工人被擦除并返回到`WorkerPool`。
4. **发布**：同步挂起删除外部快照
 Actor 从对象存储中保存在它之前。异步挂起保持
 该快照，因为它自己的尚未持久。它被删除了
 在较新的快照持久后首先挂起，或者通过 `DeleteActor` 挂起。一个
 从标签借用的快照将被保留，因为标签拥有它。
5. **状态**：状态转换回 `ACTOR_STATE_SUSPENDED`，并且 Actor 的
 `status.snapshots` 记录其恢复的外部快照。
快照可以被赋予由 Atespace 拥有和寻址的标签。相同的标签
名称可能存在于不同的 Atespace 中。标签是一个不可变的别名和保留引脚：
它拥有自己的外部快照副本，是在创建时创建的，因此它的寿命比
接受它并发布它的 Actor 允许其他 Atespace 重用，而无需更改其
`atespace/name` 地址。删除标签会删除该副本；一个 Atespace 与
标签在删除之前无法删除。
### 第 4 阶段：恢复 (`RevertActor`) 和删除 (`DeleteActor`)
`ACTOR_STATE_RUNNING` 或 `ACTOR_STATE_CRASHED` 中的 Actor 或具有节点本地最新快照的 `ACTOR_STATE_SUSPENDED` Actor 可以通过 `RevertActor` 在其持久快照中恢复到 `ACTOR_STATE_SUSPENDED`。恢复会终止任何活动沙箱，丢弃任何节点本地检查点或部分正在进行的快照，并保留参与者最后完成的外部快照，以便后续的 `ResumeActor` 从该检查点恢复。
任何状态的参与者（例如`ACTOR_STATE_RUNNING`）都可以从控制平面中删除。该工作流会终止工作线程上正在运行的容器，分离已安装的卷，并在删除记录之前释放工作线程分配。
删除后，参与者的状态（即内存+磁盘快照）将被垃圾收集。
## 状态管理和持久化
快照捕获最多三个 Actor 状态的累积层，由 `ActorTemplate` 上的 `snapshotConfig.preferredFidelity` 控制：
1. **`VOLUMES`**：安装到参与者容器中的 `DurableDir` 卷的内容。 
2. **`ROOTFS`**：`VOLUMES` 加上自启动以来写入每个容器的可写 rootfs 覆盖层的文件。 
3. **`MEMORY`**：`ROOTFS`加上正在运行的进程树和RAM状态（`MEMORY`是默认值）。
`MEMORY` 和 `ROOTFS` 状态与 `ActorTemplate` (`actorTemplateUid`) 相关。 `MEMORY` 状态也与其捕获时使用的 `sandboxRuntime` 版本相关联。在暂停时更改参与者的模板会保留其 `VOLUMES` 数据，并且其下一次恢复会冷启动容器。如果提供快照运行时版本的工作线程没有空间，则恢复会回退到 `ROOTFS` 并在默认运行时冷启动。
快照通过 `objectstore-plugin` 持久存储在对象存储（GCS 或 S3）中。这允许在 Actor 暂停时回收 `WorkerPool` 中的工作线程容量。
## 安全与隔离
请参阅[安全概述](../security/security.md) 和
[威胁模型](../security/threat-model.md) 了解 Agent Substrate 如何隔离
工作负载，对调用者进行身份验证和授权，并强制执行网络和
凭证边界。