---
title: "API Guide"
linkTitle: "API Guide"
weight: 1
card_icon: "fa-solid fa-code"
aliases:
  - "/docs/guides/api-guide/"
description: >
  Define WorkerPools, ActorTemplates, and SandboxConfigs, and call the Control Plane gRPC API.
---
# Substrate API 指南：WorkerPool 和 ActorTemplate
本指南介绍了如何配置 Substrate 资源来部署高密度、有状态代理。
## 1. WorkerPool：物理容量
`WorkerPool` 定义物理“热”计算容量池。它管理着一组备用工作 Pod，这些工作 Pod 已准备好接收和执行参与者状态。
### 规格 (`WorkerPoolSpec`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `replicas` | `int32` | **必需。** 集群中要维护的物理备用 Pod 的数量。 |
| `workerImage` | `string` | **必需。** `ateworker` 进程的容器映像（例如 `ko://go.ate.dev/substrate/cmd/ateworker-gvisor`）。 |
| `sandboxClasses` | `[]WorkerPoolSandboxClass` | **必需。** 池运行的沙盒运行时系列；今天正好有一篇文章。每个条目都有 `name`（**必需**、`gvisor` 或 `microvm`，不可变），用于驱动工作单元 Pod 形状（例如 KVM 设备安装、节点放置）和 `configRef.name`（可选），用于命名同一类的集群范围的 [`SandboxConfig`](#3-sandboxconfig-the-sandbox-itself)。如果没有 `configRef`，池将使用类默认值（请参阅[类默认值](#class-default)）。控制器将结果记录在`status.sandboxClasses`中​​。 Actor 启动的沙箱二进制文件来自 `SandboxConfig`，并由其分配的工作人员解析。 |
| `template` | `WorkerPoolPodTemplate` | **可选。** 工作负载的元数据、调度和资源设置。 |
#### `WorkerPoolPodTemplate` (`spec.template`)
|领域|类型 |工作负载映射|
| :--- | :--- | :--- |
| `labels` | `map[string]string` |生成的部署和 `spec.template.metadata.labels`（最多 64）|
| `annotations` | `map[string]string` |生成的部署和 `spec.template.metadata.annotations`（最多 64）|
| `nodeSelector` | `map[string]string` | `spec.nodeSelector` |
| `tolerations` | `[]Toleration` | `spec.tolerations`（最多 16 个）|
| `priorityClassName` | `string` | `spec.priorityClassName` |
| `nodeAffinity` | `NodeAffinity` | `spec.affinity.nodeAffinity` |
| `resources` | `ResourceRequirements` | `spec.containers[].resources` |
| `serviceAccountName` | `string` | `spec.serviceAccountName`；默认为控制器创建的 `ateworker`。 Worker Pod 永远不会获得 ServiceAccount 令牌。 |
`ate.dev/` 及其子域（例如 `policy.ate.dev/`）中的键是
为控制器保留，不能在 `template.labels` 或
`template.annotations`。元数据键和标签值必须遵循 Kubernetes
语法。
`template.labels` 和 `template.annotations` 仅配置 Kubernetes 工作负载
元数据；它们不会影响演员的调度。演员选择器匹配
`WorkerPool.metadata.labels`，不是 `WorkerPool.spec.template.labels`。
#### 工人安全
Substrate 为每个沙箱运行时设置了固定的功能集。每个工人
删除 `ALL` 容器运行时默认功能并仅添加回该集
下面。这些权限不可按池进行配置。演员容器是
通过`ActorTemplate.containers[].securityContext`单独配置。
工作人员以 UID/GID 0 和 `privileged: false` 的身份运行
`allowPrivilegeEscalation: false`。他们保留 `SYS_ADMIN` 和 `NET_ADMIN`
安装和网络，因此它们仍然需要可信节点和部署
[安全](../security/security.md) 中描述的权限。
|能力| `gvisor` | `microvm` |
| --- | --- | --- |
| `SYS_CHROOT`、`SYS_PTRACE` |未授予； runsc 的沙箱用户命名空间提供自己的 |未授予|
| `SETPCAP` |未授予|保留，以便 virtiofsd 的服务子进程可以删除其边界集（`PR_CAPBSET_DROP` 需要 `CAP_SETPCAP`）|
| `CHOWN`、`FOWNER` |保留用于工作文件系统所有权和模式操作相同的; virtiofsd 也用于来宾文件系统操作 |
| `MKNOD` |未授予；从 Linux 5.8 开始，0:0 覆盖白化不再需要它 |保留用于来宾设备节点创建|
| `DAC_READ_SEARCH` |未授予|未授予； virtiofsd 在文件句柄关闭的情况下运行 (`--inode-file-handles=never`)，只需要它来打开它们 |
| `FSETID` |未授予|为 virtiofsd 的 setgid 文件行为保留 |
| `NET_RAW` |需要打开沙箱的原始套接字 |未授予|
| `IPC_LOCK` |让 runsc 创建每个沙箱的 pin 环，它保存沙箱的资源，以便在沙箱退出后释放它们。如果没有它，沙箱需要更长的时间才能退出 |未授予|
| `SETFCAP`、`SETUID` |需要启动 runsc 的 gofer |保留在virtiofsd的子集中；非 root 来宾文件创建需要 `SETUID` |
| `SETGID` |需要启动 runsc 的 gofer | virtiofsd 需要删除补充组 |
| `DAC_OVERRIDE` |需要挂载 rootfs 覆盖 |相同|
| `NET_ADMIN` |需要建立演员网络|相同|
| `SYS_ADMIN` |需要设置工人的坐骑|相同|
MicroVM 工作线程保留 virtiofsd 的八个默认子功能以保留
来宾文件系统操作。 virtiofsd 使用 `O_PATH` 文件跟踪来宾 inode
描述符而不是文件句柄，这也是它回退到的
默认在worker的overlayfs rootfs上。 virtiofsd 显式使用命名空间
隔离（`pivot_root`，而不是 `chroot`）及其自己的 seccomp 滤波器。
外部工作人员的 seccomp 和 AppArmor 配置文件仍为 `Unconfined`，因此
沙箱运行时可以设置它们的挂载；工人 seccomp 强化是单独的
从这些能力默认值。
#### 工人容量 (`spec.template.resources`)
在 `WorkerPool` 上设置 `resources.limits`（CPU 和内存）会建立每个工作 Pod 的 **容量** — 其 Actor 沙箱共享的信封，取自 `ateworker` 容器的限制。调度程序仅将 Actor 放置在剩余容量为 Actor 声明的资源限制 `>=` 的工作线程上（请参阅 `ActorTemplate` 上的 [Sandbox Right-Sizing](#sandbox-right-sizing-resources)）。
- 工作人员容量是共享预算：分配给工作人员的每个参与者都会从剩余的内容中减去其声明的限制。为池中应托管的演员确定池的 `limits` 大小。
- 工作人员还具有演员限制，由工作人员的 `--max-actors` 标志设置（默认为 1000）。以先用完者为准，安置停止。
- 工作进程为自己保留一些内存限制，并将其余部分报告为容量。每个参与者还可以在其自身限制之外使用其工作人员的内存，例如对于 microVM 的 VMM。工作线程在每个运行时报告此开销，放置根据容量对其进行计数，并显示在工作线程分配的资源中。
- 容量仅针对放置提供建议：声明没有 CPU/内存限制的工作线程报告该维度的容量为零，调度程序将其视为**不受约束**（放置永远不会因丢失数据而阻塞）。实际沙箱大小仍然来自`ActorTemplate`。
### 例子
```yaml
apiVersion: ate.dev/v1
kind: WorkerPool
metadata:
  name: agent-pool
  namespace: ate-demo
  labels:
    workload: secret-agent
spec:
  replicas: 10
  workerImage: ko://go.ate.dev/substrate/cmd/ateworker-gvisor
  sandboxClasses:
  - name: gvisor
    configRef:
      name: gvisor-default
  template:
    labels:
      project: agent-platform
    annotations:
      policy.example.com/exemption: sandbox-host
```

### 设备 (GPU) — 暂时不受支持
Substrate 不会将设备传递给参与者。 GPU 工作单元的设备是
注入到每个 actor 容器中；当设备 API 被删除时
设计的，因为资源名称和计数无法表达哪个容器获得
设备、共享一个设备或恢复到兼容的硬件上。
`nvidia.com/gpu` 池限制现在是普通的扩展资源：它将
GPU 节点上的工作单元并保留该设备，没有其他东西读取它。

### 状态 (`WorkerPoolStatus`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `replicas` | `int32` |从托管 Deployment 镜像的工作单元 Pod 总数。 |
| `selector` | `string` | Worker Pod 的标签选择器。 |
| `sandboxClasses` | `[]WorkerPoolSandboxClassStatus` |每个沙箱类一个条目，包括 `name`、`configRef.name`（正在使用的 `SandboxConfig`）、`pendingConfigRef.name`（瞬态，类正在切换到的配置；请参阅[删除保护](#deletion-protection)）和 `conditions`。当类的规范解析时，`Resolved` 条件是 `True`（原因 `Resolved`）。否则，它是 `False`，原因是 `SandboxConfigNotFound`、`SandboxConfigDeleting`、`SandboxClassMismatch` 或 `DefaultConfigNotFound`，控制器发出警告事件，并且 `configRef` 保留最后解析的配置。如果该类从未解析过，则省略 `configRef`。每次 `configRef` 更改时，控制器都会发出正常 `SandboxConfigSwitched` 事件，命名旧配置和新配置，因此 `kubectl events --for workerpool/NAME` 显示池最近使用的配置。节点端无法同步已解析配置的运行时（例如，无法访问的资产 URL 或 SHA256 不匹配）由atelet 发出，作为工作容器 (`kubectl events --for pod/POD_NAME`) 上的警告 `SandboxRuntimeSyncFailed` 事件。默认情况下，API 服务器将事件保留一小时，因此完整的历史记录仅位于存储事件的日志记录后端中。仅当每个类都有配置时，控制器才会创建工作部署，并在类未解析时不断更新现有部署。 |
---
## 2. ActorTemplate：工作负载蓝图
`ActorTemplate` 定义特定类型代理的代码、环境和状态管理策略。默认情况下，它用于生成新演员可以开始的“黄金快照”。
### 规格 (`ActorTemplate`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `containers` | `[]Container` | **必需。** 工作负载定义 — 请参阅下面的[容器字段](#container-fields)。每个容器还可以声明一个可选的 `wakeupProbe` HTTP 探针 - 请参阅[容器唤醒探针](#container-wakeup-probe-wakeupprobe)。 |
| `workerSelector` | `*Selector` |选修的。通过匹配每个池的标签 (`matchLabels`)，此模板中的 `WorkerPool` 演员可以使用的门。如果未设置，则所有池都符合资格（以演员自己的 `worker_selector` 为准）。池设置沙箱类，因此这也是模板固定沙箱类的方式：如果您的集群具有多个沙箱类的池，并且工作负载需要特定类，请确保选择器仅指向该类的池。没有快照和选择器启动的 Actor 可以在任何类上运行，并从第一个检查点开始保留它。从黄金快照或 `sourceTag` 创建的 Actor 在该快照的类上运行。请参阅[沙盒类](sandbox-classes.md) 了解类之间的差异。模板选择的池也必须共享 CPU 架构；请参见[快照存储布局](#snapshot-storage-layout)下的`sandboxRuntime`。 |
| `snapshotConfig` | `SnapshotConfig` |选修的;省略的字段采用默认值。基本对象存储位置快照写入在（`storageLocation`；**预览**、`PerTemplateSnapshotLocation` 门）、每次挂起捕获的快照保真度 (`preferredFidelity`) 以及自动黄金快照创建 (`goldenSnapshotConfig.mode`) 下。请参见[快照存储布局](#snapshot-storage-layout)。 |
| `volumes` | `[]Volume` |选修的。容器可以挂载的卷，每个卷都是 `durableDir`、`image` 只读 OCI 映像卷（`image.reference`，由摘要固定）、`external` CSI 卷源（**预览**、`ExternalVolumes` 门；请参阅 [CSI 卷指南](../guides/csi-volumes.md)）或 `systemInfo` 卷（请参阅 [SystemInfo卷](#systeminfo-volumes))。声明的卷不需要由任何容器安装。 `durableDir` 被创建为 `0777`，因为 Kubernetes 创建了一个emptyDir，因此以任何用户身份运行的容器都可以写入它。快照使用它所具有的模式恢复它，因此容器自己的 chmod 在挂起和恢复中仍然存在。 |
| `resources` | `*ResourceRequirements` |必需的。通过 `limits` 声明每个 actor 的计算大小，必须同时设置 `cpuMillicores` 和 `memoryBytes` — 请参阅[沙箱调整大小](#sandbox-right-sizing-resources)。与模板的其余部分一样，是不可变的。 || `goldenEgressPolicy` | `EgressPolicyTemplate` | **预览**（`GoldenEgressPolicy` 门）。初始化期间黄金参与者的可选出口策略。需要至少一条规则，使用与 `EgressPolicy` 相同的规则默认值和验证。请参阅[黄金出口策略](#golden-egress-policy-goldenegresspolicy)。 |
沙盒运行时及其二进制文件（例如 gVisor `runsc` 二进制文件或 microVM 内核/固件/配置）通过其 `sandboxClasses` 及其解析的集群范围 [`SandboxConfig`](#3-sandboxconfig-the-sandbox-itself) 在 [`WorkerPool`](#1-workerpool-the-physical-capacity) 上配置，而不是在 `ActorTemplate` 上配置。 `ActorTemplate` 通过 `workerSelector` 选择其 `WorkerPool`（与演员的 `worker_selector` 相加）。当一个actor在worker上运行时，它运行的运行时会被标记到actor的分配和快照上（`sandboxRuntime`：沙箱类和运行时的兼容版本），因此后续恢复更喜欢运行时兼容的worker。
### 黄金出口策略 (`goldenEgressPolicy`)
> [!重要]
> `goldenEgressPolicy` 是**预览**功能。启用
> 服务器上的 `--preview=GoldenEgressPolicy`（或通过
> ate-setup 的 `preview` 设置），并使用 `kubectl ate --preview` 在客户端上选择加入
> 或 `Ate-Preview-Allowed: true` gRPC 元数据标头。请参阅[预览门](../dev/preview-gates.md)。
在 ActorTemplate 上设置 `goldenEgressPolicy` 以赋予其黄金演员网络
初始化期间访问。例如，这个模板字段
允许在默认端口 443 上使用 HTTPS 到 `api.example.com`：
```yaml
goldenEgressPolicy:
  rules:
    - https:
        hostnames: [api.example.com]
```

模板控制器创建悬浮的黄金演员，然后创建它的
在调用 `ResumeActor` 之前，`EgressPolicy` 到 `CreateActorEgressPolicy`。
该策略使用参与者的 atespace 和名称 `default`，并接收其自己的
UID、版本和时间戳。模板字段仅包含规则。
如果策略创建失败，控制器将重试而不恢复参与者。
重试时，现有策略必须与模板的规则匹配。不匹配停止
黄金初始化并在中记录 `GoldenEgressPolicyConflict` 错误
模板的状态。参与者和策略创建是单独的操作：调用者
必须将黄金启动留给控制器，因为直接 `ResumeActor` 调用
可以在其策略存在之前启动它。
从模板创建的其他参与者不会继承此策略，包括
演员们从黄金快照中恢复过来。使用配置他们的网络访问
`CreateActorEgressPolicy` 在恢复之前。
控制器在黄金时段尝试每次恢复之前都会检查策略
初始化；在参与者被调和之后，它不会持续地协调策略
运行。更新或删除该策略不会更改不可变模板。
省略 `goldenEgressPolicy` 不会产生黄金策略。设置后，它必须包含
至少一条规则。
当 `snapshotConfig.goldenSnapshotConfig.mode` 为
`GOLDEN_SNAPSHOT_MODE_DISABLED`。
关闭门可防止使用 `goldenEgressPolicy` 创建新模板。
现有模板保留其配置，包括当其黄金配置时
门关闭后创建。现有政策和资源清理
继续工作。
### 沙箱调整大小 (`resources`)
与 Pod 不同，Actor 的大小由其 **`limits`**（CPU 和内存）决定：大小是模板的一个属性，已烘焙到快照中，因此它存在于不可变的 `ActorTemplate` 上。两者都是必需的。声明的限制有两件事：
1. **调整沙箱大小。** 通过参与者 RPC（控制平面→atelet→ateworker）向沙箱提供限制：
 - **gVisor (`ateworker-gvisor`)：** 限制包含在容器 OCI 规范中。 `limits.cpuMillicores` 设置 cgroup v2 CPU 配额 (`cpu.max`) 和 Sentry 报告的 CPU 计数（`--cpu-num-from-quota`，至少 2；请参阅 [CPU 计数和限制](sandbox-classes.md#cpu-count-and-throttling)）。 `limits.memoryBytes` 限制沙箱的内存并限制其报告的虚拟总内存（因此 JVM/Go 不会从主机 RAM 过度分配）。当节点的内核启用了 cgroup 内存压力 (PSI) 时，超出其限制的 actor 会被终止并报告崩溃，而其工作线程上的其他 actor 会继续运行。 
- **microVM (`ateworker-microvm`)：** `limits.cpuMillicores` 设置 Cloud Hypervisor `BootVcpus` / `MaxVcpus`（四舍五入为整个 vCPU，最小值 1），并且主机将 VMM 和 `virtiofsd` 的上限与 cgroup v2 `cpu.max` 的限制相同。 `limits.memoryBytes` 设置了所有访客 RAM。 microVM 工作线程拒绝启动小于 128 MiB 的 actor。演员在客人之外的成本则来自工作人员的能力（请参阅[工作人员能力](#worker-capacity-spectemplateresources)）。当节点的内核启用了 cgroup 内存压力 (PSI) 时，其 VMM 和 virtiofsd 停留在其预订内容上的 Actor 会被杀死并报告崩溃，而其工作线程上的其他 Actor 会继续运行。
2. **门调度。** Actor 仅放置在剩余[容量](#worker-capacity-spectemplateresources) 为 `>=` 这些限制的工作人员上，加上该工作人员的运行时开销。
没有 `requests` 字段。要更改演员的限制，请使用 `UpdateActor` 将暂停的演员指向新模板。其下一次恢复将恢复其 `VOLUMES` 数据和冷启动。
容器环境变量仅支持文字 `value` 条目。值不会插值（`$(VAR)` 引用不会扩展），并且不支持 Kubernetes `envFrom`/`valueFrom` 源。
### 工作负载连接
高阶系统通过 **Substrate Router** 到达参与者
将 `ate-target-actor` 设置为 `<atespace>/<actor>`。该值选择 Actor；
`Host` 和 HTTP/2 `:authority` 仍然是应用程序元数据。正常的 HTTP 要求仍然适用：
客户端必须发送有效的 `Host` 或 `:authority`，通常自动派生
来自请求 URL，反向代理应在应用程序访问时保留它
取决于原来的权威。
构造 HTTP 请求的客户端应直接添加路由标头。
例如，curl 使用 `-H`，Go 使用 `request.Header.Set`，Python 客户端使用
他们请求 `headers` 映射。 WebSocket 客户端将相同的标头添加到
打开 HTTP 升级请求。 gRPC 客户端将其作为传出元数据发送
小写名称 `ate-target-actor`。
对于到非默认 Actor 端口的 HTTP `CONNECT` 隧道，请将路由
外部 `CONNECT` 请求上的标头并将目标端口保留在其内部
权威。使用旋度和路由器的预计体积
[常用设置](../../cmd/atenet/internal/router/README.md#common-setups)，使用
`--proxy-header` 而不是 `-H`：
```bash
curl --proxytunnel \
  --proxy https://atenet-router.ate-system.svc:8444 \
  --proxy-cacert /run/router-client/router-ca.pem \
  --proxy-cert /run/router-client/credential-bundle.pem \
  --proxy-key /run/router-client/credential-bundle.pem \
  --proxy-header "ate-target-actor: my-atespace/my-actor" \
  http://actor-upstream:9090/
```

从集群外部，`kubectl ate proxy actor` 打开此 mTLS `CONNECT`
自动隧道：
```bash
kubectl ate proxy actor my-actor 9090:9090 -a my-atespace
curl http://localhost:9090/
```

浏览器导航无法添加自定义请求标头或显示路由器的
客户证书。用于本地开发和演示（例如
[Jupyter 演示](../../demos/jupyter/README.md))，`kubectl ate proxy actor` 提供
通过 `atenet-router` 转发浏览器流量和 WebSocket 的本地端口。
在生产中，基于浏览器的客户端和其他固定客户端通过
用户控制的反向代理或策略执行点，用于进行身份验证
`atenet-router` 并从可信配置设置 `ate-target-actor` 或
经过身份验证的请求上下文而不是转发由
不受信任的呼叫者。
### 系统信息卷
要将身份信息（包括凭据）传递给正在运行的参与者，您可以使用 SystemInfo 卷。在`volumes`中定义它，并将其挂载到每个需要它的容器中。
可用信息来源：
#### actor元数据
actorMetadata 数据源将参与者的身份字段投影到文件中，每一项一个，类似于 [Kubernetes downAPI 卷](https://kubernetes.io/docs/concepts/storage/volumes/#downwardapi)。每个项目选择一个 `field` — `ACTOR_METADATA_FIELD_NAME`（在 atespace 中唯一）、`ACTOR_METADATA_FIELD_ATESPACE`（与名称一起，演员的完整身份）或 `ACTOR_METADATA_FIELD_UID`（服务器生成，区分同名的化身） — 以及写入值的 `path`，原始的，没有尾随换行符。 `path` 是从卷根开始的干净相对路径（没有前导 `/`、没有 `.` 或 `..` 段，最多 16 个段），并且不得重复投影到同一卷中的其他路径。
```yaml
volumes:
- name: system-info
  systemInfo:
    dataSources:
    - actorMetadata:
        items:
        - field: ACTOR_METADATA_FIELD_NAME
          path: actor-name
        - field: ACTOR_METADATA_FIELD_ATESPACE
          path: atespace
        - field: ACTOR_METADATA_FIELD_UID
          path: actor-uid
containers:
- name: main
  # ...
  volumeMounts:
  - name: system-info
    mountPath: /run/ate   # the actor reads e.g. /run/ate/actor-name
```

这些值以只读的每 actor 绑定挂载上的文件形式传递，而不是环境变量，因此它们在从共享快照恢复后携带正确的值 — 环境变量（或烘焙到映像中的文件）将被冻结在快照源 actor 的值上，因为它位于检查点进程内存中，因此对于从该快照恢复的每个 actor 来说都是相同的。元数据字段本身在参与者的生命周期内是固定的，因此工作负载可以缓存它们；未来轮换的数据源（身份令牌和证书）必须在使用时重新读取。
#### trustBundle
trustBundle 数据源将一个或多个命名信任包（最多 8 个）的信任锚的并集投影到单个 PEM 文件 - 受到 [Kubernetes clusterTrustBundle 投影卷源](https://kubernetes.io/docs/concepts/storage/projected-volumes/#clustertrustbundle) 的启发，但与源无关：名称选择的包底层知道如何获取，从哪里获取它是部署问题，而不是 API 的一部分。
支持的名称已列入白名单：
* `egress-mitm.ate.dev` — 出口网关中间人 CA 捆绑包。
* `system-roots.ate.dev` — 提供的一系列公共 CA 根证书
 由基材。 在官方 Substrate 镜像中，这是 Mozilla 根存储区
 在 Debian 上发布（通过 distroless-static 基础镜像使用）。
```yaml
volumes:
- name: trust
  systemInfo:
    dataSources:
    - trustBundle:
        names:
        - egress-mitm.ate.dev
        path: ca.pem
containers:
- name: main
  # ...
  volumeMounts:
  - name: trust
    mountPath: /run/substrate/certs   # the actor reads /run/substrate/certs/ca.pem
```

atelet resolves the bundle on the node when the actor starts, reading the backing object through a cluster-wide watch (the same informer that drives live refresh) and sanitizing it the way kubelet does for projections: only `CERTIFICATE` PEM blocks are kept, deduplicated across all the named bundles, with block headers stripped and the anchors deliberately shuffled, so consumers must not depend on their order. The actor itself never talks to any bundle backend. Starting the actor fails, with an error naming the bundle, if any name is not on the allowlist, the bundle's backend is unavailable in this deployment, or the resolved bundle is missing, empty, or contains no certificates.

Bundle contents are re-resolved on every Run/Restore and refreshed while the actor runs: when any backing bundle changes, atelet rewrites the projected file atomically at the same path. As with the Kubernetes clusterTrustBundle projection, the application must re-read the file to pick up a rotation; a runtime that loads trust anchors once at startup sees the change at its next start or resume. If a refresh fails because the backing object was deleted or is unusable, the file keeps its last good contents. Bundle publishers should rotate with overlap: add the new CA before minting leaves under it, and keep the old CA until its last leaf expires.

### 容器字段
`containers` 中的每个条目都描述了在参与者的沙箱中运行的一个进程。
| Field | Type | Description |
| :--- | :--- | :--- |
| `name` | `string` | **Required.** DNS-label-safe container name. |
| `image` | `string` | **Required.** Container image name; must include a digest (`name@sha256:...`). |
| `command` | `[]string` | Optional. Entrypoint array. If unset, the image's `ENTRYPOINT` is used. If set, it replaces **both** the image's `ENTRYPOINT` and `CMD`. |
| `args` | `[]string` | Optional. Arguments to the entrypoint. If unset, the image's `CMD` is used (unless `command` is set, which discards the image's `CMD`). If set, it replaces the image's `CMD`. |
| `env` | `[]EnvVar` | Optional. Literal `value` entries. |
| `wakeupProbe` | `WakeupProbe` | Optional. HTTP wakeup probe — see [Container Wakeup Probe](#container-wakeup-probe-wakeupprobe). |
| `volumeMounts` | `[]VolumeMount` | Optional. Mounts a `volumes` entry (e.g. `durableDir`) into this container. |
| `securityContext` | `SecurityContext` | Optional. Security settings for the container process — see [Container Capabilities](#container-capabilities-securitycontextcapabilities). |
| `resources` | `ResourceRequirements` | Optional. Compute limits for this container (`limits.cpuMillicores` and `limits.memoryBytes`), enforced inside the actor's sandbox. See [Per-container limits](#per-container-limits). |

`command` and `args` resolve against the container image's `ENTRYPOINT`/`CMD` the same way [Kubernetes Pod `command`/`args`](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/) resolve against `ENTRYPOINT`/`CMD`. If the resolved argv is empty — the image sets neither `ENTRYPOINT` nor `CMD`, and the container sets neither `command` nor `args` — `Run`/`Restore` fails.

The process runs as the image's `USER`, resolved as Docker does against the image's own `/etc/passwd` and `/etc/group`: a numeric `uid:gid` as is; a bare uid with its login group, or gid 0 when it has no entry; a name must have an entry or `Run`/`Restore` fails. Group memberships become supplementary groups. Ids are at most 2147483647. No `USER` means root. There is no `runAsUser` field.

该过程从图像的 `WORKDIR` 开始，或者当图像未设置任何值时从 `/` 开始。图像缺少的 `WORKDIR` 是在演员的可写层中创建的。没有 `workingDir` 字段。
### 容器功能 (`securityContext.capabilities`)
每个容器都使用一组默认的 Linux 功能运行 - `AUDIT_WRITE`、`KILL` 和 `NET_BIND_SERVICE`。 `securityContext.capabilities` 调整该集，将 `securityContext.capabilities` 镜像到 Kubernetes Pod 容器上。
以 root 身份运行的容器将其设置为其有效功能。镜像 `USER` 不是 root 的容器启动时没有有效的功能，就像在 Kubernetes 下一样，因为不支持环境功能。它的设置仅限制 setuid-root 程序可以获得的内容。
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `securityContext.capabilities.add` | `[]string` |选修的。在默认集之上授予的功能。仅接受下面列出的允许的功能。 |
| `securityContext.capabilities.drop` | `[]string` |选修的。从默认集中删除的功能。 `ALL`掉落整套。 |
- **Naming.** Capabilities are named **without** the `CAP_` prefix, as in Kubernetes — `NET_BIND_SERVICE`, not `CAP_NET_BIND_SERVICE`. The prefixed spelling is rejected at admission rather than silently granting nothing. Unknown names are rejected too, in `drop` as well as `add`, so a typo in `drop` can't leave the capability granted.
- **Order.** `drop` is applied first, then `add`. A capability named in both is therefore **granted**.
- **Exact sets.** Because `drop: ["ALL"]` clears the default set, combining it with `add` expresses an exact capability set rather than a relative one:

  
```yaml
  securityContext:
    capabilities:
      drop: ["ALL"]
      add: ["NET_BIND_SERVICE"]
  
```

- **允许的功能。** `add` 仅接受 `AUDIT_WRITE`、`CHOWN`、`DAC_OVERRIDE`、`FOWNER`、`FSETID`、`KILL`、`NET_BIND_SERVICE`、`SETFCAP`、`SETGID`、`SETPCAP`、`SETUID` 和 `SYS_CHROOT`。任何其他名称，包括 `ALL`、`DAC_READ_SEARCH`、`MKNOD`、`NET_RAW`、`SYS_ADMIN` 和 `SYS_PTRACE`，在入场时将被拒绝。这些功能作用于 microVM 来宾内核及其设备，而不仅仅是容器。 `drop` 接受任何功能名称。
- **不支持环境功能** ([gvisor#3166](https://github.com/google/gvisor/issues/3166))。
- **低端口。** 容器可以在两个运行时上绑定低于 1024 的端口，而无需 `NET_BIND_SERVICE`：gVisor 的网络堆栈没有特权端口限制，并且 microVM 来宾设置 `net.ipv4.ip_unprivileged_port_start=0` 来匹配。
- **`ping` 不带 `NET_RAW`。** 无法添加 `NET_RAW`。两个运行时都允许任何用户打开 ICMP 回显套接字，这正是 `ping` 所使用的：gVisor 的网络堆栈允许它们，并且 microVM 来宾设置 `net.ipv4.ping_group_range=0 2147483647` 来匹配。
- **Setuid 二进制文件有效。** 两个运行时都不会设置 `no_new_privileges`，就像具有 `allowPrivilegeEscalation: true` 的 Kubernetes 容器一样； gVisor 与 `--allow-suid` 一起运行。
- **其他用户拥有的图像文件。** 图像文件为所有者保留其图像的层记录，如在containerd下一样。作为其映像的 `USER` 运行的容器可以使用该映像为该用户提供的内容，例如在 `RUN chown -R app:app /app` 和 `USER app` 之后。以 root 身份运行的容器，由于其映像未设置 `USER` 或 `USER root`，因此默认情况下没有 `DAC_OVERRIDE`。在另一个用户拥有的文件或目录上，它仅获得授予其他用户的权限位。如果读取或写入此类文件，请添加 `DAC_OVERRIDE`。
The sandbox — gVisor or microVM — remains the isolation boundary; capabilities constrain the workload *inside* it.

### 每个容器的限制
容器可以限制其自己的 CPU 和内存，这样它就不会挨饿或杀死同一 actor 中的同级容器（在 `workerSelector` 面向 microVM 池的模板上）：
```yaml
containers:
  - name: trainer
    resources:
      limits: {memoryBytes: 1572864000} # 1500Mi
  - name: sidecar
    resources:
      limits: {memoryBytes: 268435456, cpuMillicores: 200} # 256Mi, 0.2 CPU
```

超过其内存限制的容器会自行被 OOM 杀死；演员的其他容器不受影响。低于 10 的 `cpuMillicores` 限制提高到 10，因为内核拒绝 1 毫秒以下的 CFS 配额。
目前，每个容器的限制仅限于 microVM。 gVisor 在沙箱级别应用 cgroup 限制：一个哨兵支持 actor 中的每个容器，因此会创建一个每个容器的 cgroup，然后保持为空 ([google/gvisor#190](https://github.com/google/gvisor/issues/190))。对于 gVisor Worker，每个容器的限制被接受但不强制执行；仅沙箱级别的大小适用。
这些限制细分了 [`resources`](#sandbox-right-sizing-resources) 已经调整大小的沙箱；声明没有的容器受整个来宾的限制，而不是受参与者总数的副本的限制。 microVM 来宾的内存为 `resources.limits.memoryBytes`，其 vCPU 数量为 `resources.limits.cpuMillicores`（四舍五入到整个核心）。高于任一上限的容器限制永远无法绑定，因此参与者无法以命名限制和上限的错误开始。
每个限制在应用时都会单独验证，但仅在 Actor 首次运行时才会根据实际来宾大小检查 Actor 容器的总和。 API 服务器接受不符合限制的模板，但在第一个参与者上失败。
### 容器唤醒探针 (`wakeupProbe`)
`containers` 中的每个条目都可以声明一个可选的 **HTTP 唤醒探测**，因此 `ResumeActor` 仅在工作负载实际提供流量时返回。与 Kubernetes `readinessProbe` 不同，Kubernetes `readinessProbe` 在 Pod 的生命周期内重新运行以控制其流量，这是每次唤醒时的一次性门控：`ResumeActor` 会阻塞，直到端点返回 200，并且当 Actor 保持 `RUNNING` 时，探测器不会再次运行。
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `wakeupProbe.httpGet.path` | `string` |选修的。 GET 的 URL 路径。默认为 `/`。必须以 `/` 开头，并且仅包含 RFC 3986 路径字符（无查询字符串 `?` 或片段 `#`）。 |
| `wakeupProbe.httpGet.port` | `int32` | **必需。** 要探测的容器上的 TCP 端口 (`1..65535`)。 |
| `wakeupProbe.timeoutSeconds` | `int32` |选修的。在唤醒失败之前保持轮询多长时间（`1..3600`）。默认为 `30`。 |
它的行为方式：
- **当它运行时。** 在每个实际唤醒演员的 `ResumeActor` 上。对已经是 `RUNNING` 的 actor 执行 `ResumeActor` 是无操作并且不会探测。
- **阻止直到就绪语义。** 仅当每个具有 `wakeupProbe` 的容器返回 HTTP 200 后，`ResumeActor` 才能成功返回。如果任何容器在 `timeoutSeconds`（默认情况下为 30 秒）内未执行此操作，则 `ResumeActor` 会失败并且参与者会移动到 `ACTOR_STATE_CRASHED`，就像唤醒时处理任何其他错误一样。崩溃的 Actor 无法直接恢复：`ResumeActor` 使用 `FAILED_PRECONDITION` 拒绝它。首先调用 `RevertActor`，这会将其返回到 `ACTOR_STATE_SUSPENDED` 及其最后一个快照，然后再次恢复。
- **积极的轮询。** 轮询循环针对单毫秒检测延迟进行了调整：一个保持活动的 HTTP 客户端，间隔为 1 毫秒，每个请求超时为 250 毫秒。当工作负载仍在启动时，内核 `RST` 在微秒内返回，因此循环几乎不会阻塞；一旦侦听器启动，下一次尝试就会在 veth 本地延迟下完成。
- **唤醒时的出口。** Actor 的出口在其容器启动之前处于活动状态，因此工作负载可以在响应探测之前下载准备就绪所需的内容（模型、Git 存储库）。从内存快照恢复的 microVM 已经超过了启动时间，并且在探测启动之前获得出口。一旦参与者是 `RUNNING`，它的 EgressPolicy 就会应用；入站流量仍在等待探测。可以从同一快照重试失败或在出口处于活动状态后被缩短的唤醒，因此可以多次发送唤醒时发出的出站请求。
- **黄金快照预热快捷方式。** 当模板中的 **每个** 容器声明 `wakeupProbe` 时，参与者模板控制器会在获取黄金快照之前跳过默认的约 20 秒“给工作负载时间来稳定”延迟 — `ResumeActor` 已经被阻塞，直到工作负载报告 200，因此已知工作负载已初始化。在任何容器上省略 `wakeupProbe` 的模板都会保留 20 秒的预热时间作为安全网。
- **快照/恢复交互。** TCP 侦听器是检查点 RAM 的一部分，因此在恢复时，`wakeupProbe` 通常在第一次尝试时返回 200，没有可观察到的延迟损失。
如果从容器中省略 `wakeupProbe`，则 `ResumeActor` 在沙箱启动该容器后立即返回，这可能是在工作负载侦听之前。
### 例子
A protojson-shaped `ateapi.ActorTemplate`, created through the ate API with
`kubectl ate create actor-template -f secret-agent.yaml` (the `ate-demo`
atespace must exist):

```yaml
metadata:
  atespace: ate-demo
  name: secret-agent
containers:
- name: agent
  image: gcr.io/my-project/my-agent@sha256:7f28ab0e...
  # Optional: gate ResumeActor on the agent's HTTP wakeup probe endpoint.
  # See "Container Wakeup Probe (wakeupProbe)" above.
  wakeupProbe:
    httpGet:
      path: /readyz
      port: 80
workerSelector:
  matchLabels:
    workload: secret-agent
# The actor's size, booked against worker capacity.
resources:
  limits:
    cpuMillicores: 1000
    memoryBytes: 1073741824 # 1Gi
```

### 快照存储布局
`snapshotConfig.storageLocation` 是一个**基本前缀**，而不是任何一个快照的地址。每个外部快照都只有一个所有者：拍摄它的参与者或复制它的标签。所有者是路径的一部分，因此对象的名称表明它属于谁：
```
<location>/atespaces/<atespace>/actors/<actor uid>/snapshots/<snapshot name>
<location>/atespaces/<atespace>/tags/<tag uid>
```

> [!重要]
> 快照存储在 ate-api-server 的集群范围 `--snapshot-location` 下。 `snapshotConfig.storageLocation` 是一个可选的预览字段：使用 `PerTemplateSnapshotLocation` 预览门 (`--preview=PerTemplateSnapshotLocation`)，设置它的模板将其快照存储在那里。上述 `<location>` 是两者中适用的一个。
>
> 只有选择预览功能（`kubectl ate --preview` 或 `Ate-Preview-Allowed: true` 标头）的客户端才可以设置 `storageLocation`，并且只能在启用门的情况下设置。否则，请求将失败并显示 `InvalidArgument`。在 API 强制执行此操作之前存储的模板会保留该字段，并且 ate-api-server 在门关闭时会忽略它。当模板将其留空并且 ate-api-server 没有 `--snapshot-location` 时，`CreateActorTemplate` 会失败并显示 `FailedPrecondition`。
>
> 更改标志或切换门会为其影响的每个模板移动 `<location>`。已拍摄的快照保留在原处，并且仍然可以从中恢复。 Actor 的下一次暂停会在新位置下写入，并从旧位置释放其上一个快照。在此之前，参与者无法更改其 `actor_template`（请参阅下面的 `UpdateActor`），删除它会在旧位置下收集其前缀。如果该发布失败，前一个快照的对象将保留在旧位置，并且稍后删除参与者不会收集它们。
The objects of a snapshot (its manifest, memory image, durable-data tar) are named below it. So with `--snapshot-location=gs://my-bucket/`, a snapshot of an actor in atespace `team-a` is stored at `gs://my-bucket/atespaces/team-a/actors/3f8b…/snapshots/f47ac10b-…`, and a golden snapshot under `gs://my-bucket/atespaces/team-a/tags/<tag uid>`.

演员在其一生中拍摄了一系列快照，因此它获得了其前缀
拥有，每个快照都位于其下方。一个标签恰好包含一个，所以标签的
前缀*是*其快照的。两个所有者都以他们的 UID 为关键，因此重新创建一个
同名的参与者或标签永远不会继承其前任的对象。一个标签
在保留快照后立即将其快照的 URI 记录在 `status.snapshot` 中，
在复制任何内容之前，因此创建失败的标签仍会命名任何内容
收集部分副本。
每个所有者的前缀都以 `<location>/atespaces/` 开头。因此，在通过 `--snapshot-location` 或模板的 `storageLocation` 设置位置的情况下，每个路径段只能包含 ASCII 字母、数字、`_` 和 `-`，并且在任何字母情况下都不能有 `atespaces`。桶不受限制。否则，诸如 `gs://my-bucket/atespaces/team-a/actors/<actor uid>` 之类的位置会将一个所有者的对象放在另一个所有者或 atespace 的前缀下，在其授予和清理中。
ate-api-server 拒绝以违反这些规则的 `--snapshot-location` 开始，`ate-setup deploy` 拒绝它，并且创建模板拒绝这样的 `storageLocation`。创建标签会检查标签存储的位置，如果破坏标签，则会失败并显示 `FAILED_PRECONDITION`。
所有者通过删除其前缀下的所有内容来收集，并且不能删除其他任何内容。这就是使借用的快照安全的原因：从标签创建的参与者指向 `tags/` 下的 URI，而它自己的前缀不覆盖该 URI。请参阅[快照生命周期](#snapshot-lifetime)。
`Actor` 在服务器管理的 `status.snapshots` 中报告其快照（并且
`status.lastAssignedGeneration`）和 `status.snapshot` 中的 `Tag`。每个条目都是
具有以下字段的 `Snapshot`：
- `uuid`：快照的服务器生成的名称。它命名节点本地
 检查点并形成对象存储中快照 URI 的最后一段
 （因此标签的快照由标签的 UID 命名）。
- `generation`：所有者的单调递增快照生成。
- `owner`：拥有快照的资源类型（`SNAPSHOT_OWNER_ACTOR` 或
 `SNAPSHOT_OWNER_TAG`）。
- `fidelity`：快照保存的状态层（`SNAPSHOT_FIDELITY_VOLUMES`，
 `SNAPSHOT_FIDELITY_ROOTFS` 或 `SNAPSHOT_FIDELITY_MEMORY`）。
- `actorTemplateUid`：用于捕获此快照的 `ActorTemplate` 的 UID。 
演员可以在 `SUSPENDED` 时更改模板。简历检查快照
 它恢复了。在替换模板下捕获的快照可恢复音量
 数据和靴子新鲜。
- `locality`：保存快照本地文件的节点。对于附件规则，
 请参阅 [API 架构](../../api/ateapi/v1/ateapi.proto) 中的 `ActorStatus.assigned_node`。
- `durableSnapshot`：对象存储中的副本，其URI为
 `object.snapshotUri` 和 `state`（复制时为 `PENDING`）
 写入和`COMPLETED`一旦可以恢复。同步挂起
 返回前上传副本 (`COMPLETED`)；异步挂起
 将副本记录为`PENDING`，atelet在后台上传。一个
 标签的快照总是有一个，并且标签只能在一次时为演员播种
 `COMPLETED`。
- `sandboxRuntime`：沙箱运行时和硬件兼容性属性
 来宾状态被捕获，从`status.workerAssignment.sandboxRuntime`复制
 当检查点被占领时。恢复记忆状态的简历
 (`SNAPSHOT_FIDELITY_MEMORY`) 首先安排到
 一个合格的工作人员，其快照的 `status.sandboxClasses` 条目
 `sandboxClass` 有一个 `defaultRuntime` 或 `restorableRuntimes` 条目，其
 `version` 与 `sandboxRuntime.version` 兼容（相同架构版本，并且每个
 属性记录在具有相同属性的工作器上存在的快照上
 值，`cpu_features` 除外，其快照上的十六进制位掩码必须是
 工人的按位子集；只有工人报告才有的属性
 忽略）。当没有兼容的工人时
 容量：
 - 持久快照 — 演员自己的快照、`sourceTag` 克隆版或
 新演员从模板的黄金快照开始 - 回退到任何符合条件的
 并将恢复降级为 `SNAPSHOT_FIDELITY_ROOTFS`，保留
 快照的 rootfs 和卷数据，同时在以下环境下全新启动来宾    `defaultRuntime` of that class on the new worker.
  - A local checkpoint first tries compatible workers on its attached node.
    If that fails, `ResumeActor` checks capacity without the node and runtime
    restrictions. When that capacity exists, it detaches the checkpoint and
    retries placement. Detach uploads it if needed, deletes the local files,
    and releases the binding. The retry prefers compatible workers before
    using the durable fallback above. A detach error leaves the actor attached,
    unless its node was deleted. See [`ResumeActor`](#resumeactor) for that
    case.

不带 `sandboxRuntime` 或带 `SNAPSHOT_FIDELITY_ROOTFS` 的快照或
 `SNAPSHOT_FIDELITY_VOLUMES` 不施加运行时版本放置约束。 
在 gVisor 上，此类恢复在工作线程的默认 `runsc` 下运行，这可能会
 不是编写其文件的版本（请参阅
 [版本偏差政策](version-skew-policy.md#sandboxconfig))。快照
 记录沙箱类总是在该类的工作人员上恢复。因为一个
 `ROOTFS` 恢复在模板的 rootfs 上层重用了容器的 rootfs 上层
 如图所示，`ActorTemplate` 选择的池必须共享 CPU 架构。
`ActorTemplate` 在中引用了 `ObjectRef` 的黄金标签
`status.goldenSnapshotStatus.goldenTag`。这些状态字段是服务器拥有的
并在输入时被忽略。仅根据上述方案解析 URI。
一个 `ActorTemplate` 属于一个 atespace，但一个 `storageLocation` 仍然保存许多 atespace 的快照：黄金演员和标签位于模板的 atespace 中，而 `PUBLISHED` 快照可以从其他 atespace 克隆。 `<atespace>` 级别的存在是为了可以为每个租户授予访问权限：对象存储策略只能以**对象名称前缀**为条件，并且无法读取快照清单中记录的身份。在 GCS 上绑定 per-atespace 授权看起来像：
```yaml
# Read-only on team-a's snapshots for this template, and nothing else.
- members: ["serviceAccount:node-runtime@my-project.iam.gserviceaccount.com"]
  role: roles/storage.objectViewer
  condition:
    title: team-a-snapshots
    expression: >
      resource.name.startsWith(
        "projects/_/buckets/my-bucket/objects/secret-agent/atespaces/team-a/")
```

一个值得规划的结果是：**从获取它的 atespace 中读取已发布的快照。** 通过 `PUBLISHED` 标签跨 atespace 克隆会读取源 atespace 的前缀，因此读者需要覆盖它的授权 — 目标 atespace 的授权是不够的。
---

## 3.SandboxConfig：沙箱本身
`SandboxConfig` 是一种**集群范围**资源，它将沙箱二进制文件（gVisor `runsc` 二进制文件或 microVM 内核/固件/配置）与 `ActorTemplate` 中的工作负载定义分离。 `WorkerPool` 的 `sandboxClasses` 条目解析其 `SandboxConfig`（通过显式 `configRef` 或通过类默认值），`atelet` 为每个工作 Pod 提供该配置的已启用版本，使用 `defaultVersion` 进行冷启动，并在 `restorableRuntimes` 中保留其他已启用版本，以便现有快照仍然可以在升级时恢复。
### 规格 (`SandboxConfigSpec`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `sandboxClass` | `string` |选修的。此配置适用于运行时系列：`gvisor`（默认）或 `microvm`。 `WorkerPool` 仅使用 `sandboxClass` 与其条目的 `name` 匹配的 `SandboxConfig`。 |
| `defaultVersion` | `string` | **必需。** `versions` 中演员启动时使用的条目名称。它必须命名不是 `Disabled` 的现有版本。 |
| `versions` | `[]SandboxVersionConfig` | **必填。** 1–16 个沙盒版本，`name` 独有。 |
`versions` (`SandboxVersionConfig`) 的每个条目：
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `name` | `string` | **必需。** 标识配置中的版本。 DNS 标签（小写字母数字和 `-`，最多 63 个字符）。 |
| `state` | `string` |选修的。 `Enabled`（默认）或 `Disabled`。 `defaultVersion` 命名的版本不能是 `Disabled`。 |
| `assets` | `map[arch]map[name]AssetFile` | atelet 获取内容寻址文件，按架构（`amd64`、`arm64`）和资产名称键入。 gVisor 需要 `gvisor` 资产（该版本的 `gvisor.tar.zstd`），atelet 自动提取该资产。 microVM 后端需要多个。每个 `AssetFile` 是一对 `{ url, sha256 }`； `url` 最多 2048 字节。 `ValidatingAdmissionPolicy` 在每个版本上强制执行每个类所需的资产。 atelet 不持有存储凭证：它通过节点的对象存储插件 (`AssetProvider`) 以及插件的凭证来获取每个 URL。哪种方案有效取决于插件；树内方案仅服务于其存储后端的方案，GCS 上的 `gs://` 和 S3 上的 `s3://`，如 `<bucket>/<object>`，并拒绝其他方案而不读取它们。然后，匿名读取插件无法提供的 `gs://` URL（它没有此类对象、拒绝 URL、未实现 `AssetProvider`、无法访问或因无法识别的错误而失败，例如 GCS 拒绝其公共存储桶的凭据），该 URL 为 `gs://gvisor` 等公共存储桶提供服务；插件的任何其他拒绝均为最终决定。仅当其内容与 `sha256` 匹配时，该插件才会返回一个对象，并拒绝快照位置（快照位置后跟 `/atespaces/`）下的任何 URL，因此资产不得存储在那里。在 GKE 上，substrate-gke 的 setup-gcp 让插件仅读取资产存储桶 `<BUCKET_NAME>-assets`，因此将资产保留在那里。 atelet 在使用资产之前再次验证 sha256。其日志和错误显示资产 URL 为 `scheme://host/path`。 |
集群范围的 gVisor `SandboxConfig`（`gvisor-default`，注释为类默认值）随平台一起安装，因此 gVisor `WorkerPool` 会自动使用它，无需任何额外的设置。
### 类默认值
注释为 `sandboxconfig.ate.dev/is-class-default: "true"` 的 `SandboxConfig` 是其 `sandboxClass` 的默认值。没有 `configRef` 的 `WorkerPool` 条目使用未删除的同类最新配置。在同一秒内创建的配置中，最先排序的名称获胜。一个类的多个配置可能带有该注释，因此可以通过创建它来推出新的默认配置，并且池可以移动到它而无需重新启动其工作线程。
虽然没有可用的默认值，但该类会报告 `Resolved=False`，原因是 `DefaultConfigNotFound`，如果删除唯一的默认值，则报告 `SandboxConfigDeleting`。已经使用配置的池会同时保留它，即使该配置被删除或丢失了注释。
### 删除保护
atecontroller 在 `WorkerPool` 使用 `SandboxConfig` 时防止 `SandboxConfig` 被删除。
- 当 `WorkerPool` 解析 `SandboxConfig` 时，atecontroller 将终结器 `sandboxconfig.ate.dev/workerpool-protection` 放在配置上，然后再将配置记录到池的 `status.sandboxClasses` 中。
- 切换到另一个配置的池首先将新配置记录在 `pendingConfigRef` 中，并将其当前配置保留在 `configRef` 中。然后，它从 API 服务器读取新配​​置，并仅在配置未被删除时才移动 `configRef`。否则它将保留其当前配置。
- 终结器一直保留到配置被删除为止。删除配置会将其标记为删除。一旦没有 `WorkerPool` 的 `status.sandboxClasses` 命名配置，atecontroller 就会删除终结器。它针对 API 服务器确认这一点，而不仅仅是针对其缓存。
- 池停止使用的配置在协调中消失。池仍然使用的配置将保持 `Terminating`，直到它们移动或被删除。没有池使用过的配置不带有终结器，并且会立即删除。
- 正在删除的配置不会占用新的池。 `configRef` 向其报告 `SandboxConfigDeleting`，并且它不再是类默认值。其上已有的池保留它并报告 `Resolved=False`。固定池会一直这样做，直到其 `configRef` 更改为止；未固定池会一直这样做，直到存在另一个默认值。因此，`Terminating` 配置只会失去用户。
- `WorkerPool` 不带终结器，无需等待即可删除。
删除操作无法撤消，并且正在删除的对象无法以相同名称重新创建。再次应用其清单只会更新终止对象。要从删除池仍使用的默认类中恢复：
1. 使用 `is-class-default` 注释以不同的名称创建替换。池自行移动到它，终结器被释放，旧的配置消失。
2. 旧配置消失后，下一次 `ate-setup` 升级会以其原始名称重新创建交付的配置。矿池又回到它，因为它是最新的默认值。
atecontroller 单独添加和释放终结器。当它关闭时，带有终结器的配置的 `kubectl delete sandboxconfig` 会挂起，直到 atecontroller 回来。当 `ate-setup` 删除控制平面时，它会从每个配置中删除终结器。
### Example

```yaml
apiVersion: ate.dev/v1
kind: SandboxConfig
metadata:
  name: gvisor-default
  annotations:
    sandboxconfig.ate.dev/is-class-default: "true"
spec:
  sandboxClass: gvisor
  defaultVersion: v7
  versions:
  - name: v6
    state: Enabled
    assets:
      amd64:
        gvisor:
          url: "gs://gvisor/releases/release/20261026.0/x86_64/gvisor.tar.zstd"
          sha256: "708afc62f2ee82d19930c703e85f9dab4f27a78c0aec40c0f55eb1040107f1a7"
      arm64:
        gvisor:
          url: "gs://gvisor/releases/release/20261026.0/aarch64/gvisor.tar.zstd"
          sha256: "6257e49955f13e6caceb2c4181c5dc5406c460e805940c944e67ad65553f5b02"
  - name: v7
    state: Enabled
    assets:
      amd64:
        gvisor:
          url: "gs://gvisor/releases/release/20261102.0/x86_64/gvisor.tar.zstd"
          sha256: "a1439ffbba7d212e0fde32ea79fa9bb51cbc4c5f6c16af1f047260290b861d42"
      arm64:
        gvisor:
          url: "gs://gvisor/releases/release/20261102.0/aarch64/gvisor.tar.zstd"
          sha256: "f702ae92ad7a0c4134be34ca23f52966dbb696db0c0f5b8ec439210ab2cd7c6a"
```

### MicroVM SandboxConfig
`microvm` `SandboxConfig` 提供 [Kata Containers](https://katacontainers.io/) + [Cloud Hypervisor](https://www.cloudhypervisor.org/) 工具链，而不是 `runsc`。每个版本的每个架构必须定义完整的资产集 - `cloud-hypervisor`、`virtiofsd`、`kata-kernel` 和 `kata-image` - `ValidatingAdmissionPolicy` 在应用时强制执行。 microVM 池的工作 Pod 需要 `/dev/kvm` 和支持嵌套虚拟化的节点。控制器会自动请求 pod 上的这些设备，而atelet 仅在它们存在的地方通告它们，因此放置遵循硬件而不是节点标签。保留具有 `ate.dev/sandboxClass=microvm` 污点的嵌套虚拟节点的集群仍然可以容忍：通告设备会将这些 pod 吸引到有能力的节点，但不会排斥它们。相同的约定适用于每个类：池的工作 Pod 可以容忍 `ate.dev/sandboxClass=<its class>:NoSchedule`，因此集群可以为每个具有该污点的沙箱类保留一个节点池，并且 atelet DaemonSet 可以容忍任何值的键。在 GKE 上，池还可以选择具有 `template.nodeSelector` (`cloud.google.com/compute-class: <class>`) 的 ComputeClass：GKE 会污染它为 `cloud.google.com/compute-class=<class>:NoSchedule` 类创建的节点，并将匹配的容错添加到工作单元 pod，并且atelet DaemonSet 也容错该密钥。
`go run ./cmd/ate-setup deploy ate-system`（和 `deploy sandboxconfig`）自动组装和暂存这些资产；请参阅 [`docs/dev/microvm-local.md`](../dev/microvm-local.md) 了解本地启动和工作计数器演示 (`demos/counter/counter-microvm.yaml.tmpl`)，该演示可跨工作单元挂起和恢复 RAM 计数器。
---

## 4. 操作流程
### 黄金快照
默认情况下启用黄金快照创建。要禁用它，请设置
`snapshotConfig.goldenSnapshotConfig.mode: GOLDEN_SNAPSHOT_MODE_DISABLED` 上
模板。省略配置或保留 `mode` 未指定默认为
`GOLDEN_SNAPSHOT_MODE_ENABLED`。禁用的模板不会创建
黄金演员或标签。在没有 `sourceTag` 冷启动的情况下创建的 Actor 仍然可以
使用自己的快照暂停和恢复。
`kubectl ate get actor-templates` 在 `GOLDEN TAG` 列中显示 `DISABLED`
对于这些模板。
When an `ActorTemplate` is created with golden snapshots enabled:
1. Substrate creates and resumes a temporary golden actor in the template's atespace, using the same atespace-scoped policies and storage grants as ordinary actors.
2. It waits for readiness plus a 20-second warmup, then suspends the actor at the template's `preferredFidelity`. The extra interval is zero when every container has a wakeup probe, since Resume already waits for readiness.
3. It creates a published tag named after the template UID, copying the snapshot into tag-owned storage in the same atespace. The golden actor uses that name too.
4. It deletes the golden actor and records the tag reference in the template status.

黄金演员遵循普通的生命周期和入口策略并出现在
演员名单。将这些资源留给控制器：修改或删除
他们可以中断 Golden 创建，并删除已发布的 Golden 标签
使模板的记录参考无效。 `DeleteActorTemplate` 收藏
它的黄金标签和任何未完成的黄金演员。
黄金捕获跟随 `preferredFidelity`。 MEMORY 保留进程和内存；
VOLUMES 将启动数据保留在已安装的卷中并在其上启动新进程
恢复。 ROOTFS 保留沙箱的根文件系统写入并启动新的
流程。
`CreateActor` 在提供时使用显式 `sourceTag`；否则，它会解析模板的黄金标签并在新参与者上记录该快照。如果黄金标签尚未准备好，即使标签在第一次恢复之前已准备好，参与者也会在没有快照和冷启动的情况下启动。默认情况下不填充调用者拥有的 `sourceTag` 字段。
### 恢复生命周期
CreateActor 在创建时修复了 Actor 的初始快照源。恢复名额
它适用于符合资格的工人。内存快照可恢复已保存的进程；体积和
ROOTFS 快照恢复其持久数据并启动新进程。演员
没有快照创建的从其模板的图像启动。
### 驱逐
工作 Pod 在托管正在运行的 Actor 时可能会消失：当其 `WorkerPool` 滚动到新的工作映像或 Pod 模板时（如在[升级](../guides/upgrade.md) 中）或缩小规模、其节点被耗尽或其 Spot VM 被回收时。
当 Pod 获取 `SIGTERM` 时，其工作线程停止接受 Actor 并将 `SIGTERM` 发送到其托管的每个 Actor 的每个容器的主进程。然后，每个演员都有 30 分钟的暂停时间（从 Pod 的 `SIGTERM` 开始计算）。 30 分钟是工作线程的关闭预算，固定在 ateworker 中，并保持短于 pod 的一小时终止宽限期，以便工作线程而不是 kubelet 杀死剩余的内容。暂停在该窗口中的 Actor 会保持其状态，并像任何暂停的 Actor 一样在另一个 Worker 上恢复。
Substrate 不会为您暂停演员。无论驱动演员的是什么，通常是其线束，都必须在 30 分钟结束之前用 `DURABILITY_MODE_SYNCHRONOUS` (`kubectl ate suspend actor --mode=sync`) 调用 `SuspendActor`。如果节点消失，异步挂起可能会丢失快照：
- 一旦快照位于节点上，它就会返回。
-atelet 安排在拍摄快照后大约 `--snapshot-upload-delay`（默认情况下 5 分钟）上传到对象存储。上传开始时间和完成时间均未承诺。
- 直到atelet分离actor，`--snapshot-detach-delay`（默认30分钟，与worker的30分钟无关），actor保持固定到节点并在那里恢复。
- 如果节点在上传完成之前消失，则快照也会随之消失。
只有参与者才能获得 `SIGTERM`，因此它必须将其传递，例如在线束轮询的端点上。
每个必须通过驱逐保持其状态的参与者都需要一个 `SIGTERM` 处理程序，该处理程序：
- **不退出。** 已退出的进程无法挂起。
- **在容器的主进程中运行。** Substrate 仅向主进程发出信号。
- **在 30 分钟内让该演员停职。**
30 分钟结束后，一名仍在奔跑的演员被杀。一旦 Pod 消失，Actor 就会移动到 `ACTOR_STATE_CRASHED`，并且自上次快照以来的所有内容都会丢失。 `RevertActor` (`kubectl ate revert`) 将崩溃的 actor 返回到 `ACTOR_STATE_SUSPENDED` 的最后一个外部快照。
节点可以缩短30分钟。 GKE 节点升级和集群自动缩放程序缩减会等待 pod 长达一个小时，因此它们会留下整整 30 分钟。回收的 GKE [Spot VM](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/spot-vms) 默认为 Pod 提供 15 秒的时间，最多 2 分钟，因此其中的 Actor 必须在这段时间内暂停，否则就会崩溃。
---
## 5. 最佳实践
* **启动逻辑：** 将昂贵的初始化（加载大型模型、建立基线连接）放置在应用程序的入口点中。当启用黄金快照时，可以在黄金快照中捕获此初始化。冷启动的 Actor 再次运行初始化。
* **放置：** `WorkerPool` 设置沙箱类 (`sandboxClasses[].name`)。使用模板的 `workerSelector` 来定位您的工作负载需要其类的池（请参阅[沙盒类](sandbox-classes.md)）。池选择仅与池标签匹配。池的命名空间和 RBAC 不限制哪些模板可以选择它。如果没有选择器，参与者可以在任何池上运行。
* **版本管理：** 更新代码时，创建一个新的`ActorTemplate`（例如`v2`）。 Substrate 将每个模板视为不可变的状态根。暂停的演员可以通过 `UpdateActor` (`kubectl ate update actor --template`) 重新指向新模板。
* **驱逐：** 为每个 Actor 提供一个不退出的 `SIGTERM` 处理程序，并在 30 分钟内暂停该 Actor。请参阅[驱逐](#eviction)。
---
## 6. 控制平面 gRPC API
Substrate 控制平面 (`ate-api-server`) 公开用于管理参与者和工作人员的 gRPC 接口。这是 `kubectl-ate` CLI 和更高级别框架使用的主要 API。
### 服务：`substrate.ateapi.v1.Control`
#### `CreateActor`
在系统中注册一个新的逻辑参与者。
* **请求：** `CreateActorRequest`
 * `actor`：`Actor` — 要创建的演员。它的`metadata`携带atespace和名称（名称必须是DNS-1123标签）； `actor_template` 参考（atespace + 名称）选择 `ActorTemplate`。 
* `actor.source_tag`：（可选）`Tag` 的 `ObjectRef` 作为演员的种子。该标签必须位于同一 `ActorTemplate` 下，不得标记为删除，并且必须位于演员自己的空间或 `PUBLISHED` 中。不会复制任何内容：新参与者的 `status.snapshots` 指向标签前缀下的标签快照，直到其自身第一次挂起。 
* `actor.worker_selector`：（可选）每个参与者的 `WorkerSelector` 在恢复时与模板的 `worker_selector` 合并（参与者密钥覆盖模板密钥）。
* **响应：** 初始化的 `Actor`。
#### `UpdateActor`
将现有参与者的可变字段替换为请求中的可变字段 (`kubectl ate update actor`)。
* **请求：** `UpdateActorRequest`
 * `actor`：`Actor` — 完全替代演员。 `metadata.atespace`和`metadata.name`标识资源； `metadata.uid` 和 `metadata.version` 是**必需的**先决条件。 `metadata` 和 `status` 属于服务器所有，其中包含的任何请求都将被忽略。 `source_tag` 是不可变的。 
* 仅当演员是 `SUSPENDED` 时，`actor_template` 可能会发生变化。新模板必须声明相同的卷和卷安装。一旦参与者拥有外部快照，新模板还必须将快照存储在同一位置：其 `snapshotConfig.storageLocation` 和 `PerTemplateSnapshotLocation` 预览门，否则为 ate-api-server 的 `--snapshot-location`（请参阅[快照存储布局](#snapshot-storage-layout)）。 
* `worker_selector` 可以在任何状态下更新或清除 (`nil`)，但在另一个操作正在更改参与者时则不能。更新后的选择器将在下一个 `ResumeActor` 上生效。 
* 具有本地快照的暂停 Actor 最初固定到其节点（请参阅 [快照存储布局](#snapshot-storage-layout) 中的 `locality`）。 `ResumeActor` 首先寻找与模板和参与者选择器匹配的工作人员。如果没有可用的，但工作线程满足剩余约束而没有节点或运行时限制，则恢复分离检查点并重试放置。如果没有符合条件的工人有空间，则返回 `RESOURCE_EXHAUSTED`。如果任何节点上至少有一个工作线程符合条件，并且参与者大于其中每个工作线程，则返回 `FAILED_PRECONDITION`。
* **回复：** 更新的 `Actor`。
* **错误：** `INVALID_ARGUMENT` 如果 `uid` 或 `version` 未设置，或者请求更改不可变字段（包括未设置一个字段）。 `FAILED_PRECONDITION` 如果演员被标记为删除或者对 `actor_template` 的更改违反了上述规则之一。如果任一防护不再与存储的资源匹配，或者另一个操作正在更改参与者（重试相同的请求），则 `ABORTED`。
因为需要防护并且只有读取才能提供防护，所以更新始终是读取-修改-写入。要更新 `Actor`，您必须首先 `GetActor`/`CreateActor`，而不是构建新的 — 请参阅 [API 样式指南第 7.2 节](../api-style-guide.md#72-using-version-and-uid-to-guard-writes) 了解为什么重建消息会默默地删除数据。
#### `ResumeActor`
通过将暂停的 Actor 恢复到物理工作人员上来激活它。
* **请求：** `ResumeActorRequest`
 * `actor`：恢复演员的`ObjectRef`。
* **响应：** `ResumeActorResponse` 包含更新的 `Actor` 对象（包括 `status.worker_assignment` 中的物理工作人员放置）。
* **错误：** `RESOURCE_EXHAUSTED` 如果没有符合条件的工人有空间。 `FAILED_PRECONDITION` 如果 actor 是 `ACTOR_STATE_CRASHED`，或者至少有一个工人符合条件并且 actor 比其中每个人都大，即使是空的。不可用的工人也算在内，因此短暂的中断会导致 `RESOURCE_EXHAUSTED`。新工人在首次注册后才算数。当删除暂停的 actor 的节点时，resume 会从快照的上传中恢复其在另一个节点上的本地快照，即使atelet 从未报告上传完成。一旦另一个节点有空间，恢复就会执行此操作。如果atelet发现没有上传，resume会将actor移动到`ACTOR_STATE_CRASHED`并返回`FAILED_PRECONDITION`。然后，`RevertActor` 将其返回到上次完成的外部快照。恢复会删除从未报告完成的上传，因此，如果恢复因其他原因失败，或者参与者在恢复之前恢复，快照就会丢失。
API 服务器为每个 Run 或 Restore 调用分配一个新的 UUID，并将其存储在
当 Actor 变为 RUNNING 时 `status.worker_assignment.actor_execution_uid`。
Workers 将该 UUID 绑定到他们启动的运行时。由较年长的人开始处决
API 服务器可以有一个空的 UID。崩溃报告接受执行 UID 字段
为了协议兼容性。崩溃处理使用 Actor 和 Worker 身份
并将在未来版本中检查 Actor 执行 UID。
#### `SuspendActor`
休眠正在运行的 Actor，将其当前的 RAM 和磁盘状态捕获到快照中。
* **请求：** `SuspendActorRequest`
 * `actor`：`ObjectRef` 的演员暂停。 
* `options.mode`：（可选）一旦对象存储中的快照为 `COMPLETED`，`DURABILITY_MODE_SYNCHRONOUS` 就会返回。一旦在工作节点上捕获快照，`DURABILITY_MODE_ASYNCHRONOUS`就会返回，并且atelet会在后台上传它。取消设置运行异步挂起。
* **响应：** `SuspendActorResponse` 包含 `ACTOR_STATE_SUSPENDED` 中的 `Actor` 对象，其快照位于 `status.snapshots` 中。
* 调用已经是 `ACTOR_STATE_SUSPENDED` 的 actor，它会在任一模式下按原样返回 actor。异步挂起后，atelet 在后台上传快照，因此 `status.snapshots` 可能仍会显示 `PENDING` `durableSnapshot`。
* 快照生成冲突会返回 `ABORTED`，而不会导致 actor 崩溃。参与者可以保留 `ACTOR_STATE_SUSPENDING`，并保留其工作分配和之前完成的快照以供恢复。重试之前读取演员的最新状态；重复过时的请求无法解决与 atelet 之间持续存在的分歧。
* 成功的挂起会释放参与者之前的外部快照：参与者会保留一个快照，并且只有标签比它的生命周期长。要使快照保持刚刚写入的暂停状态，请在 actor 仍处于暂停状态时使用 `CreateTag` 对其进行标记。异步挂起后，`CreateTag` 首先让atelet 上传快照（如果尚未上传），因此该调用可能需要与上传一样长的时间。如果上传失败，`CreateTag` 也会失败，演员将保持原样。
#### 快照生命周期
每个外部快照都有一个所有者，当该所有者放手时，控制平面会删除它：
|业主|发布时间 |
| :--- | :--- |
|拍摄它的演员（`status.snapshots`）|演员的下一次成功暂停会取代它，或者演员被删除。 |
|复制它的标签 (`status.snapshot`) |标签被删除。 |
从标签创建的 actor 会借用该标签的副本，而不是采用自己的副本。借用的 URI 位于标签的前缀下，而 actor 自己的前缀不覆盖该前缀，因此挂起或删除 actor 都无法到达它；它自己的第一个挂起会在参与者的前缀下写入一个快照，从那时起它就拥有它的快照。
删除总是在数据库引用被删除之前运行，并且失败会导致整个 RPC 失败。客户端应该重试：目的地是确定性的，每个阶段都可以容忍部分完成的前一个阶段，因此重试会恢复而不是重复工作。这种排序的代价是两者之间的崩溃可能会导致外部快照没有行名称；相反的顺序会丢失删除它所需的句柄。
> **当从标签创建的参与者存在时，不要删除标签。** 克隆借用标签的快照而不是复制它，并且仅在其自己的第一次挂起时停止借用（其 `status.snapshots` 条目仍然命名标签的前缀）。删除标签会使此类克隆无法恢复。今天这并没有被阻止。
#### `RevertActor`
丢弃参与者的实时或崩溃执行，并将其转换为最后完成的外部快照 (`status.snapshots`) 处的 `ACTOR_STATE_SUSPENDED`。
* **请求：** `RevertActorRequest`
 * `actor`：恢复演员的`ObjectRef`。从 `ACTOR_STATE_RUNNING` 和 `ACTOR_STATE_CRASHED`（加上用于幂等重试的 `ACTOR_STATE_REVERTING`）以及当参与者的最新快照是节点本地时从 `ACTOR_STATE_SUSPENDED` 接受。在没有节点本地快照的 `ACTOR_STATE_SUSPENDED` actor 上调用 `RevertActor` 将返回 `FAILED_PRECONDITION`。
* **响应：** `RevertActorResponse` 包含 `ACTOR_STATE_SUSPENDED` 中恢复的 `Actor`。
* 恢复会终止任何绑定的工作沙箱，清除节点本地检查点，并对中断挂起留下的任何部分外部快照进行垃圾收集，同时保留 `status.snapshots` 中最后提交的持久快照。
* 外部卷不会恢复。它们的内容永远不是快照的一部分，因此恢复的参与者会回滚其内存和根文件系统，但其卷与被丢弃的执行留下的完全相同。
#### `DeleteActor`
从注册表中删除任何状态的参与者并清理相关资源，终止活动工作负载，分离卷并释放工作分配。
* **请求：** `DeleteActorRequest`
 * `actor`：要删除的演员的`ObjectRef`。 
* `options`：（可选）`DeleteOptions`。 `uid` 和 `version` 是调用者上次读取时针对参与者进行检查的先决条件：不匹配返回 `ABORTED`，跳过省略的防护。它们会在工作流程开始之前进行检查，因此中途失败的受保护删除会使参与者 `ACTOR_STATE_DELETING` 处于更高版本。单独使用 `uid` 防护装置重试，或先重新读取。
* **回复：** 已删除的 `Actor`，与删除之前一样。
* 删除参与者也会删除其拥有的外部快照，以及留下的中断挂起。它仅从标签借用的快照将被保留，并且其标签不受影响 - 它们保留自己的副本。
#### `GetActor` / `ListActors`
查询逻辑参与者的状态。
* **GetActor：** 通过 ID 检索单个演员。
* **ListActors：** 列出数据库中当前跟踪的所有参与者。
#### `GetWorker` / `ListWorkers` / `ListWorkerActorAssignments`
查询物理资源池。
* **GetWorker / ListWorkers：** 检索一条或多条 `Worker` 记录，包括每个工人的 `status.state`、`status.capacity`、`status.allocated` 和 `status.sandbox_classes`。
* **ListWorkerActorAssignments：** 列出当前托管在工作线程上的 Actor 的 `ActorAssignment` 子资源。
---
## 7. 高级：参与者身份凭证
ate-api-server 生成凭证，用于识别 Substrate 外部服务的参与者。它们命名逻辑参与者，因此当参与者在工作人员之间移动时，它们保持不变。这与 [SystemInfo Volumes](#systeminfo-volumes) 中描述的 `actorMetadata` 数据源不同，后者仅告诉参与者其自己的身份字段（名称、atespace、uid）。
`MintActorJwt` 位于 `substrate.ateapi.v1.Control` 上。只有出口网关可以调用；请参阅[授权.md](../guides/authorization.md)。当出口策略将参与者 JWT 注入请求时，它会调用此 RPC。
### `MintActorJwt`
* **请求：** `actor`，演员的演员空间和姓名； `audiences`，代币的`aud`为1到16个值； `expiration_seconds`，生命周期，从 300 到 3600。 Actor 必须存在，但不需要运行。
* **响应：** `actor_jwt`（已签名的令牌）和 `expire_time`（等于其 `exp` 声明）。
令牌的标头携带 `typ: JWT`、池的活动签名密钥（ES256 或 RS256）的算法，以及该密钥的 ID 作为 `kid`。其主张是：
* `iss`：ate-api-server 的 `--actor-jwt-issuer`。 ate-setup 从 `actorJWT.issuer` 设置进行设置，默认为 `https://idp.<namespace>.svc`。
* `sub`：`actor/<atespace>/<name>`。
* `aud`：请求的受众，始终是 JSON 数组。
* `exp`、`nbf`、`iat`：Unix 秒。 `nbf` 比 `iat` 早五分钟，以允许时钟偏差。
* `jti`：随机令牌 ID。
* `actor.ate.dev`：带有演员 `atespace`、`actorName` 和 `actorUID` 的对象。
依赖方通过 `<iss>/.well-known/openid-configuration` 上的 OpenID Connect Discovery 找到签名密钥，ate-idp-server 在每次安装中都提供服务。
---
## 8. 框架和生态系统集成
Agent Substrate 被设计为任何代理框架的基础执行层。
### 代理开发套件 (ADK)
作为参与者运行的 ADK 代理可以让出口网关将参与者 JWT（[第 7 节](#7-advanced-actor-identity-credentials)）附加到其出站请求，因此它调用的工具和服务可以知道哪个参与者正在调用。
###浪链
Substrate 是有状态 LangChain 代理的理想运行时。通过将 LangChain 代理定义为 `ActorTemplate`，您可以在休眠期间保留代理的内部“思维过程”和对话历史记录，同时将其工具执行沙箱化以确保安全。
### 克劳德·代码和 CodeX
对于以开发人员为中心的代理，Substrate 可以实现编码环境的大规模复用。每个开发人员都可以拥有一个专用的持久终端会话（Actor）来保留文件系统增量，而集群仅为活动用户运行物理 Pod。