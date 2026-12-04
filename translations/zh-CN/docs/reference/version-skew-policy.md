---
title: "Version Skew Policy"
linkTitle: "Version Skew Policy"
weight: 5
description: >
  Which component releases may run together, and the order to upgrade them in.
---
# 版本倾斜策略
[兼容性政策](https://docs.google.com/document/d/1obSIvfcafLNniLYTQCcT2eCgxHqa2AQ3Ga7YTsju49s/edit?usp=sharing&resourcekey=0-5VqJ13Vj1QctB7SnnfmtkQ) 说明了两个版本之间可能发生的变化。
<!-- TODO: Link the compatibility policy in the repository once it is checked in. -->
该文档说明了底层组件的哪些版本可以一起运行，以及它们的升级顺序，以便仅发生受支持的组合。 [升级操作手册](../guides/upgrade.md) 实现了它，并且可能会添加自己的限制。
## Scope

当两个版本之间的每个更改在兼容性策略下兼容时，这两个版本是兼容的。本文档涵盖了在两个兼容版本之间移动安装以及发生这种情况时存在的组件的混合。在不兼容的版本之间，重新安装。
该政策从 1.0.0 开始适用。从 1.0.0 开始，一个主要版本的补丁和次要版本是兼容的。
下面，N和N+1是两个连续的兼容版本。版本的所有组件都是根据一次提交构建的，并带有一个版本字符串。
补丁版本不添加公共或内部 API 字段，也没有架构迁移。
## 成分
* `ate-api-server`：服务公共API，调用`atelet`，与数据库对话。
* `ate-idp-server`：发布验证参与者 JWT 的密钥。它仅与 `ate-api-server` 共享 actor JWT 密钥池，并随之升级。
* `ate-controller`：将 WorkerPools 渲染到 Deployment 中，向 `ate-api-server` 注册工作人员。
* `atelet`：每个节点一个 pod (DaemonSet)，驱动其节点上的 `ateworker` 进程。
* Workers：WorkerPool 的 Pod，运行 `ateworker` 和 Actor。
* `atenet`：路由器和出口网关。
* `podcertificate-controller`：签署相互呈现的证书组件。
* 客户端：`kubectl-ate` 以及使用公共 API 的任何其他客户端。
更多内容请参见[architecture.md](../concepts/architecture.md)。
## 支持的版本偏差
订购的组件为：`podcertificate-controller`、`atelet`、工人、`ate-api-server`、`ate-controller`、`atenet`、客户端。
* 某个组件的版本可能比此顺序中其后的任何组件都要新。
* 组件不得比其之前的任何组件更新。
* 当组件滚动时，其自己的副本、节点或 Pod 位于 N 和 N+1。 
* API 模式不共享。在每个 `ate-api-server` 副本位于 N+1 之前，请求可以到达 N 个副本，该副本会拒绝 N+1 中的新字段。因此，在 `ate-api-server` 完成滚动之前，客户端不得使用 N+1 中的新字段。 
* 数据库模式是共享的。第一个 N+1 `ate-api-server` 副本会迁移它，因此 N 和 N+1 处的 `ate-api-server` 副本在 `ate-api-server` 滚动时使用 N+1 数据库架构。
因此，在从 N 到 N+1 的升级过程中，新的 `atelet` 在其节点上驱动旧的 `ateworker` 进程，新的 `atelet` 调用旧的 `ate-api-server`，旧的 `ate-controller` 为新的工作人员渲染部署，旧的 `ate-controller` 和客户端与新的 `ate-api-server` 通信。
不支持反向对：特别是，工作程序不得比其节点上的 `atelet` 新，并且 `ate-api-server` 不得比任何工作程序新。 `ate-api-server` 通过 `atelet` 到达工人，而新的 `ate-api-server` 可能依赖于现有字段背后的新工人行为，因此工人先行。
## 发布的要求
仅当每个版本都保留以下规则时，上述倾斜规则才有效。
### Worker Pod 模板
`ate-controller` 工人升级后。因此，工作人员使用部署 `ate-controller` N 渲染启动 `ateworker` N+1 图像。
在一个专业中，`ate-controller` 为同一个 WorkerPool 呈现相同的 Worker Pod 模板。新的 `ateworker` 行为来自图像或新的 WorkerPool 字段，而不是来自模板。因此，`ateworker` 接受模板为整个专业传递的标志和环境，并且在升级或回滚中，没有 WorkerPool 在 `ate-controller` 的步骤中滚动。
### API 字段
这些规则说明组件如何处理它不知道的 protobuf 字段。
服务器：
* `ate-api-server` 使用 `INVALID_ARGUMENT` 拒绝携带它不知道的字段的请求。
* `ate-api-server` 在读取存储对象时删除它不知道的字段，并为缩减的对象提供服务。此类字段是由较新的副本在 `ate-api-server` 滚动期间或回滚之前写入的，并且此版本无法验证它。拒绝它会使该对象不可读。保留它将服务于本版本无法验证的领域。
* `atelet` 拒绝它不知道的字段。它的调用者 `ate-api-server` 和 `ateworker` 在按受支持的顺序进行升级或回滚期间永远不会比它更新，因此未知字段意味着未遵循升级顺序。
* `ateworker` 拒绝它不知道的字段。它的调用者 `atelet` 可能是较新的一个版本，因此 `atelet` 仅从 `ateworker` 获悉该版本之后的次要版本发送一个新字段（两步版本）。
客户：
* 读取对象、更改对象并将其写回的客户端会保留未知字段。较旧的客户端不得删除较新的服务器仍然可以理解的字段。
* `kubectl-ate` 拒绝包含它不知道的字段的清单文件，就像服务器对创建所做的那样。
只要调用者比其服务器更新，服务器就会在一个次要版本中学习新字段，并且调用者仅从下一个次要版本（两步版本）中发送它。
### CRD
N+1 CRD 与 `ate-controller` N+1 一起应用。在针对 N 个 CRD 以 N+1 运行之前升级的组件。 `atelet` 就是其中之一，它监视 WorkerPool 和 SandboxConfig。因此，这些组件必须在没有新 CRD 字段或类型的情况下工作。在升级完成之前，用户不得设置新的 CRD 字段。
在兼容版本之间，CRD 更改仅添加可选字段。 CRD 提供一种版本，无需转换。因此，从 N+1 进行回滚，再次应用 N 个 CRD，会从每个对象中删除 N 个不知道的每个字段。
### 沙盒配置
每个沙箱类都有一个默认的 SandboxConfig，例如 `gvisor-default`，它列出了集群可以运行的沙箱版本。更改沙箱版本的版本会添加新版本，将 `defaultVersion` 指向它，并保留上一版本的版本，除非该版本存在已知漏洞。
保留版本的资产必须保持可获取，因此版本不会覆盖它们。升级应用这些列表。这不会更改 pod 模板，因此工作人员不会滚动。
在没有内存状态的情况下启动的 Actor（无论是新启动还是冷启动）都会获得默认版本。恢复内存状态的参与者会获取拍摄快照时使用的版本，并保留在该版本上，直到下次在没有内存状态的情况下启动。如果该版本消失，它将冷启动，保留其文件并丢失其内存。回滚再次应用 N 列表，从而删除 N+1 个版本。
在 gVisor 上，每个没有内存状态的恢复都在工作线程的默认 `runsc` 下运行。升级或回滚后，`runsc` 可能会读取另一个 `runsc` 版本编写的 `fscheckpoint` 捆绑包。 Substrate 不会检查它是否可以，并且失败的恢复会使 actor 崩溃。
<!-- TODO: Link the SandboxConfig upgrade guide, which covers the details. -->
### 数据库架构
架构使用 `ate-api-server` 进行更新，并且迁移遵循 [postgresql-schema-evolution.md](../dev/postgresql-schema-evolution.md)：每次迁移都继续适用于之前的 `ate-api-server` 二进制文件。迁移永远不会回滚。
### 节点和快照中的数据
这仅涵盖 Substrate 自己的数据。沙箱运行时的检查点文件遵循运行时自己的规则：跨运行时版本的恢复仅保留文件系统。在 gVisor 上，`runsc` 将这些文件系统写入 `fscheckpoint` 捆绑包（请参阅 [SandboxConfig](#sandboxconfig)）。在 microVM 上，`ateworker-microvm` 将它们写入为 tar 文件，这些文件是 Substrate 自己的数据，并遵循以下快照规则。
本节介绍一个版本写入和另一个版本读取的数据，无论是不同的组件还是升级或回滚后的同一组件。 Substrate 的数据根据​​其生命周期分为两种。
* 节点上的数据：目录布局和文件 `atelet` 保存在那里。 
* N 写的内容，N+1 可以读。 N+1 写的内容，N 可以读。 
* 因此，布局更改需要两次小版本：第一个读取旧布局和新布局，但仍写入旧布局，下一个写入新布局。这使得回滚成为可能。这两个步骤都不能进入补丁版本：升级可以跳过补丁版本，回滚可以落在其中任何一个补丁版本上。 
* `atelet` 将每个角色的目录传递给 RPC 中的 `ateworker`。 `ateworker` 还读取 `atelet` 在 `internal/nodepath` 中的路径下写入的一些文件（例如 `sandbox-runtimes.json`），并拒绝其中不认识的字段。因此，这些文件中的新字段遵循 RPC 的两步规则：`ateworker` 在一个小版本中学习它，而 `atelet` 从下一个版本中写入它。 `atelet` 和 `ateworker` 用于相互连接的套接字在一个专业内不会改变。
* 快照中的数据：`manifest.json`，`atelet` 写入和读取。 
* 在一个主要版本中，一个版本会读取该主要版本的任何早期版本写入的快照数据。 
* 新字段必须可以安全地忽略。版本会忽略它不知道的清单字段，因此在 N+1 处拍摄的快照在回滚到 N 后仍然可以恢复。
### 系统包
The upgrade applies the rest of the system bundle last, and a rollback does not undo it. So a component at N+1 must work with these resources at N, and a component at N must work with them at N+1.

仅删除某些内容的更改（例如拒绝流量的 NetworkPolicy）可以在此步骤中进行。新组件需要运行的任何内容（例如新的 Secret 或允许其流量的规则）都在该组件自己的步骤中传送。
## 支持的升级顺序
要从 N 移动到 N+1，请按此顺序等待每个步骤完成：
1.`podcertificate-controller`。
2. `atelet`，逐个节点。
3. 每个WorkerPool的`spec.workerImage`，滚动它的worker。
4.`ate-api-server`和`ate-idp-server`。第一个 N+1 `ate-api-server` 副本迁移架构。
5. CRD，然后是 `ate-controller`。
6.`atenet`。
7.SandboxConfig准入策略和默认SandboxConfig。
8. 底层系统包的其余部分：上面没有部署的步骤。
9. 客户。
从 N+1 到 N 的回滚与版本 N 的反向列表相同，只是架构迁移和步骤 8 没有撤消。客户端在 `ate-api-server` 返回之前停止发送 N+1 字段，并且 `atelet` 仅在每个工作人员返回 N 后才返回。不支持回滚超过 N 的位置。
### 跳过发布
可以跳过补丁发布：`x.y.1`可以直接升级到`x.y.5`。
次要版本不能：要从 `x.1` 到 `x.3`，请先升级到 `x.2`。两个版本步骤和数据库架构演变都假设每次升级都会移动一个次要版本。
## 超出本政策范围
Agent Substrate 升级不会更改 Kubernetes 版本、数据库引擎、节点操作系统、CSI 驱动程序和 Actor 映像。
## 测试
在版本被削减之前，先前兼容版本的安装会按照上面的顺序升级到它，并运行和回滚参与者。
## 例外情况
正如兼容性政策中所述。