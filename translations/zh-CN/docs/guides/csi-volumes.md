---
title: "CSI Volumes"
linkTitle: "CSI Volumes"
weight: 5
status: preview
status_note: >
  External CSI volumes are disabled by default behind the `ExternalVolumes`
  preview gate, and APIs or behavior may change.
description: >
  Attach CSI volumes to actors.
---
# Agent Substrate 中 Actor 的 CSI 卷
Substrate 与 **容器存储接口 (CSI)** 集成，提供动态配置的、每个参与者的外部卷，这些卷可以在参与者在其生命周期中过渡时无缝连接和分离。
> [!重要]
> 外部卷是预览功能。 ate API 服务器只接受它们
> 当它与 `--preview=ExternalVolumes` 一起运行时（ate-setup 的 `preview` 设置）
> 并且客户选择预览功能：`kubectl ate --preview`，或
> `Ate-Preview-Allowed: true` gRPC 元数据标头。需要选择加入
> 创建具有外部卷的参与者模板，或者来自这样的参与者
> 模板。对该参与者的后续操作，例如恢复、暂停和删除，
> 不需要它。
---
## 1. Substrate 与标准 Kubernetes 中的 CSI
在 Kubernetes 中，卷通过标准 Kubernetes 对象（例如 `PersistentVolumeClaim`、`PersistentVolume`）异步协调。 Agent Substrate 采用针对 Actor 生命周期操作量身定制的不同方法：
* **无 PV 或 PVC 对象：** 外部卷通过 `external.template` 在 [`ActorTemplate`](../reference/api-guide.md#2-actortemplate-the-workload-blueprint) 中以声明方式定义，并为每个参与者实例动态配置。卷操作与参与者生命周期直接耦合。
* **基于直接网络的 CSI 控制器：** Substrate 控制平面 (`ateapi`) 通过网络直接与 CSI 控制器 gRPC 服务进行通信（通过 TCP 或 DNS 端点，可选择使用 TLS/mTLS 进行保护）。
---
## 2. 动态 CSI 驱动程序发现 (`CSIDriverConfig`)
为了发现 CSI 驱动程序并与之通信，Substrate 使用由集群范围的 **`CSIDriverConfig`** 自定义资源定义 (CRD) 驱动的动态发现。
### `CSIDriverConfig` 资源
`CSIDriverConfig` 定义特定 CSI 驱动程序的 gRPC 连接参数。它将 Kubernetes `StorageClass`（在 `ActorTemplate` 中引用）桥接到 CSI 控制器服务的网络端点和 CSI 节点插件的本地套接字路径。
```yaml
apiVersion: ate.dev/v1
kind: CSIDriverConfig
metadata:
  name: nfs.csi.k8s.io
spec:
  driverName: nfs.csi.k8s.io
  controllerEndpoint: tcp://csi-nfs-controller.kube-system.svc.cluster.local:50052
  nodeSocketOverride: unix:///var/lib/kubelet/plugins/csi-nfsplugin/csi.sock
  tls:
    enabled: true
    usePodIdentity: true
    serverName: csi-nfs-controller.kube-system.svc
```

### 规格 (`CSIDriverConfigSpec`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `driverName` | `string` | **必需。** 标准 CSI 驱动程序名称（例如 `nfs.csi.k8s.io`、`hostpath.csi.k8s.io`、`pd.csi.storage.gke.io`）。与引用的 Kubernetes `StorageClass` 上的 `provisioner` 字段匹配。 |
| `controllerEndpoint` | `string` | **必需。** CSI 控制器服务的 gRPC 端点。必须是以 `tcp://`、`dns:///` 或 `unix://` 开头的有效 URI（例如，`tcp://csi-controller.kube-system.svc:50051` 或 `dns:///csi-svc.default.svc:9000`）。 |
| `nodeSocketOverride` | `string` | **可选。** 覆盖工作节点上的 CSI 节点服务 Unix 域套接字。必须以 `unix://` 开头。如果省略，则 Substrate 默认为 `unix:///var/lib/kubelet/plugins/<driverName>/csi.sock`。 |
| `tls` | `*CSIDriverTLSConfig` | **可选。** 为与 `controllerEndpoint` 的 gRPC 连接配置 TLS 或 mTLS。 |
#### TLS / mTLS 配置 (`spec.tls`)
|领域|类型 |描述 |
| :--- | :--- | :--- |
| `enabled` | `bool` | **必需。** 为 gRPC 连接启用 TLS/mTLS。 |
| `usePodIdentity` | `bool` | **可选。** 当 `true` 时，重复使用 Substrate 的 SPIFFE Pod 身份证书进行双向 TLS (mTLS)，并进行动态 CA 信任捆绑验证和轮换。当 `enabled` 为 `true` 时，必须为 `true`。 |
| `serverName` | `string` | **必需。** 启用 TLS 时，用于 TLS 证书验证的预期服务器名称 (SAN)。 |
> [!注意]
> 有关通过网络公开 CSI 控制器端点以及使用所需的安装传播配置 CSI 节点 DaemonSet 的详细信息，请参阅 [CSI 驱动程序部署指南](csi-deployment.md)。
---
## 3. ActorTemplate：配置 CSI 卷
外部卷在 `ActorTemplate` 资源上声明。有关 Actor 模板的完整详细信息，请参阅 Substrate API 指南中的 [ActorTemplate：工作负载蓝图](../reference/api-guide.md#2-actortemplate-the-workload-blueprint) 部分。
### 卷配置字段
要将 CSI 卷附加到 actor：
1. 使用 `external.template` 定义 `volumes` 下的体积。
2. 将卷安装到 `containers[].volumeMounts` 下的一个或多个容器内。
#### `volumes[]`
```yaml
volumes:
- name: my-data-volume
  external:
    template:
      capacityBytes: 10737418240 # 10Gi
      storageClassName: standard-rwx
```

* `name`：唯一符合 DNS 标签的卷名称。
* `external.template.capacityBytes`：请求的卷大小（以字节为单位）（例如，`1073741824` 表示 1Gi）。
* `external.template.storageClassName`：集群中存在的 Kubernetes `StorageClass` 的名称，其 `provisioner` 与已注册的 `CSIDriverConfig` 匹配。
#### `containers[].volumeMounts[]`
```yaml
volumeMounts:
- name: my-data-volume
  mountPath: /var/data
```

* `name`：必须与声明的 `volumes[].name` 匹配。
* `mountPath`：将安装卷的容器沙箱内的 Unix 路径。
---
## 4. 端到端示例
以下示例演示了使用 Substrate 设置 NFS CSI 驱动程序并部署装载外部 NFS 卷的 `ActorTemplate`。
### 第 1 步：创建 StorageClass
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-nfs-sc
provisioner: nfs.csi.k8s.io
parameters:
  server: nfs-server.default.svc.cluster.local
  share: /
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
```

### 步骤 2：注册 CSIDriverConfig
```yaml
apiVersion: ate.dev/v1
kind: CSIDriverConfig
metadata:
  name: nfs.csi.k8s.io
spec:
  driverName: nfs.csi.k8s.io
  controllerEndpoint: tcp://csi-nfs-controller.kube-system.svc.cluster.local:50052
  nodeSocketOverride: unix:///var/lib/kubelet/plugins/csi-nfsplugin/csi.sock
  tls:
    enabled: true
    usePodIdentity: true
    serverName: csi-nfs-controller.kube-system.svc
```

### 步骤 3：定义 WorkerPool 和 ActorTemplate
请参阅 [ActorTemplate：工作负载蓝图](../reference/api-guide.md#2-actortemplate-the-workload-blueprint) 了解常规模板选项。
`WorkerPool` 是 Kubernetes 资源，与 `kubectl apply` 一起应用：
```yaml
apiVersion: ate.dev/v1
kind: WorkerPool
metadata:
  name: agent-pool
  namespace: ate-demo
  labels:
    workload: stateful-agent
spec:
  replicas: 5
  workerImage: ko://go.ate.dev/substrate/cmd/ateworker-gvisor
  sandboxClasses:
  - name: gvisor
```

`ActorTemplate` 是一个原型形状的 `ateapi.ActorTemplate`，创建
通过带有 `kubectl ate --preview create actor-template -f -` 的 ate API（
`ate-demo` atespace 必须存在）：
```yaml
metadata:
  atespace: ate-demo
  name: stateful-agent-template
workerSelector:
  matchLabels:
    workload: stateful-agent
containers:
- name: agent
  image: gcr.io/my-project/agent-app@sha256:7f28ab0...
  volumeMounts:
  - name: shared-storage
    mountPath: /mnt/shared
  wakeupProbe:
    httpGet:
      path: /readyz
      port: 8080
resources:
  limits:
    cpuMillicores: 1000
    memoryBytes: 1073741824 # 1Gi
volumes:
- name: shared-storage
  external:
    template:
      capacityBytes: 5368709120 # 5Gi
      storageClassName: csi-nfs-sc
```
