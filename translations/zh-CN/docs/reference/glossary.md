---
title: "Glossary"
linkTitle: "Glossary"
weight: 4
card_icon: "fa-solid fa-book"
aliases:
  - "/docs/concepts/glossary/"
description: >
  Definitions of core terms, resources, and components across Agent Substrate.
---
# Agent Substrate术语表
本文档定义了 Agent Substrate 中使用的核心术语。
有关各部分如何组合在一起的信息，请参阅[架构](../concepts/architecture.md) 和
[API指南](api-guide.md)。
## 命名和前缀
- **ATE 与 Agent Substrate**：**Agent Substrate** 是
 整体平台和运行时，而**`ate`**（最初是*代理任务/
 执行引擎*) 是跨 Kubernetes 命名空间使用的内部前缀
 (`ate-system`)、控制平面二进制文件(`ate-api-server`、`atecontroller`)、
 节点和 pod 守护进程（`atelet`、`ateworker`）、网络组件（`atenet`、
 `atunnel`)、HTTP 路由标头 (`ate-target-actor`) 和 `kubectl-ate`
 CLI 插件。
## 资源（声明性）
- **ActorTemplate**（使用API资源）：演员“类”的定义：
 容器映像和快照配置。创建一个
 `ActorTemplate` 触发创建[黄金快照](#snapshots)
 默认。将 `snapshotConfig.goldenSnapshotConfig.mode` 设置为
 `GOLDEN_SNAPSHOT_MODE_DISABLED` 跳过它。模板是
 视为不可变：您为新版本创建一个新模板，而不是
 而不是编辑现有的。它类似于 Pod 模板，但对于
 可检查点的工作负载。 ActorTemplates 通过以下方式创建和管理
 底层 gRPC API（例如 `kubectl ate create actor-template`）并存储在
 控制平面数据库；它们不是 Kubernetes 对象。
- **WorkerPool** (Kubernetes CRD)：声明热计算容量，一组
 预先启动的工作单元。它通过以下方式协调到 Kubernetes `Deployment` 中：
 [atecontroller](#components)。
- **SandboxConfig** (Kubernetes CRD)：集群范围内的资源，包含
 一个运行时系列的沙箱二进制文件（gVisor `runsc` 二进制文件，或
 microVM 内核/固件/配置）。每个 `WorkerPool` 解析一个 `SandboxConfig`
 对于其沙箱类，可以通过显式 `configRef` 或通过类
 默认。新的或冷启动的参与者会获取配置的默认版本。一个
 内存恢复获取拍摄快照时使用的版本。
## 记录（动态，在控制平面存储中）
这些存在于控制平面数据库中，因为它们更改得太频繁
对于etcd。
- **Atespace**：Actor所属的隔离边界，前半部分
 其身份：Actor 由 `(atespace, name)` 寻址，因此相同
 名称可以存在于两个空间中。 Atespace 是全局范围的，而不是 Kubernetes
 命名空间。 `ActorTemplate` 和 `Tag` 也生活在一个空间中，而
 `WorkerPool` 存在于 Kubernetes 命名空间中。一个必须先于任何一个存在
 可以在其中创建资源，并且只能删除一次其参与者，
 演员模板和标签都消失了。
- **Actor**：从 `ActorTemplate` 派生的单个实例，由
 DNS-1123 名称。是暂停和恢复的单位，它移动
 其生命周期内工人之间的关系。 Actor 记录跟踪其生命周期
 状态和快照参考。
- **标签**：从挂起的状态创建的持久的、atespace范围的快照记录
 演员（或由 `ate-api-server` 获取模板的黄金快照）。每个标签
 在对象存储中保存自己的快照副本，并且可以将其范围限定为
 拥有 atespace 或跨 atespace 发布。
- **Worker**：代表 `WorkerPool` 中的一个 Worker Pod 的记录。一名工人
 同时托管多个 Actor，每个 Actor 都在自己的沙箱中，直至达到其 Actor 限制
 及其计算能力。随着时间的推移，更多的数据会在池中复用。
## 成分
- **ate-api-server** （二进制 `ateapi`）：控制平面。它拥有演员
 生命周期，将 Actors 安排到 Workers 上，并协调它们的快照，
 全部由国营商店支持。 `kubectl-ate` CLI 与其对话。
- **atecontroller**：协调 CRD 的 Kubernetes 控制器（例如
 例如，它将 `WorkerPool` 转换为 `Deployment`）。
- **atelet**：节点级管理程序，作为 DaemonSet 运行。它拉图像，
 组装 OCI 包，通过 ateworker 驱动节点上的沙箱生命周期，
 并将快照流式传输到快照存储或从快照存储中传输快照。
- **ateworker**：在每个工作容器内运行并驱动的协调器
 沙箱运行时代表atelet。这将物理 Pod 解耦
 沙盒代理进程的生命周期。它嵌入了网络服务
 称为 `atunnel`，用于处理沙盒 Actor 的网络流量。 
ateworker 是 Substrate 的工作实现，每个沙箱类一个二进制文件
 （`ateworker-gvisor`，`ateworker-microvm`）。
- **atenet**：网络堆栈。它的路由器恢复暂停的演员
 需求并将流量路由到正确的工作单元。
- **podcertcontroller**：颁发组件的短期 pod 证书
 用作其 TLS 身份来验证彼此之间的连接
 （相互 TLS）。
- **kubectl-ate**：一个 `kubectl` 插件 CLI，用于管理 Actor 生命周期和
 列出工人。
## 生命周期
- **挂起**：将正在运行的 Actor 休眠到快照中。演员是
 在其 Worker 上设置检查点，然后将其释放。快照文件保留在
 节点 VM，以便以下 Resume 可以在本地从它们恢复（直到 `atelet`
 或恢复将它们分离），并且也上传到外部存储：
 同步挂起会在快照返回之前上传快照，而
 捕获本地快照后，异步挂起（默认）返回
 `atelet` 在后台上传。暂停已经存在的 Actor
 暂停返回原样。
- **恢复**：通过将暂停的 Actor 恢复到 Worker 上来激活它。的
 公共路径从快照恢复而不是冷启动。
## 卷
- **DurableDir 卷**：挂载到一个或多个容器中的目录
 其内容由 [`VOLUMES` 快照保真度](#snapshots) 保留
 因此独立于进程在挂起/恢复中生存
 内存或其他 rootfs 写入。一个卷可以安装到多个
 容器，可能位于不同的路径。这是每个演员的
 应用程序数据表面。
`ActorTemplate` 可以在任一沙箱类上声明多个。
## 快照
- **快照保真度**：快照保存的状态层，顺序最低
 至最高；每个级别都包括其下面的级别。 
- **`VOLUMES`**：仅支持的附加卷的内容
 快照 — 当前为 `DurableDir` 卷。进程内存和rootfs
 更改被丢弃。用于以较低的成本持久保存应用程序数据
 无需内存映像的成本。恢复时容器启动
 重新从 OCI 映像恢复 `DurableDir` 内容。 
- **`ROOTFS`**：卷加上自启动以来所做的根文件系统更改。 
进程内存被丢弃； on 从以下位置恢复容器冷启动
 OCI 映像及其 rootfs 写回原位。 
- **`MEMORY`**：卷、rootfs 更改和进程内存。习惯于
 捕获恢复热所需的一切。
保真度仅描述快照*保存*的内容。一个模板设置一个
 级别，`preferredFidelity`，其演员的每个快照的上限：
 [Suspend](#lifecycle) 保留在节点上的节点本地检查点和
 快照上传到快照存储。这是最好的
 努力：系统永远不会打包超过该级别的内容，并且可能会打包
 当无法捕获图层或捕获图层成本太高时，会减少
 时间。无论如何，原地恢复的进程都会保留其内存。
- **黄金快照**：通常捕获一次的初始检查点，当
 `ActorTemplate` 是从工作负载的临时“黄金”启动创建的。 
禁用黄金快照创建的模板不会创建黄金快照。由
 默认情况下，该模板的 Actor 首先从该共享中恢复
 快照可用时进行快照，否则冷启动。它被捕获于
 模板的 `preferredFidelity`（默认为 `MEMORY`）。
- **最后快照**：最近的每个 Actor 快照，写在挂起和
 用于在下一个恢复中恢复该特定的 Actor。
- **快照存储**：快照所在的对象存储（GCS 或 S3）
 持久化，因此 Actor 状态在集群中是持久且可移植的。
## 网络
- **Actor路由头**：高阶系统将流量发送到
 基板路由器采用 `ate-target-actor: <atespace>/<actor>`。路由器
 使用此标头来定位并恢复 Actor。