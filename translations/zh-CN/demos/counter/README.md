---
title: "Stateful Counter"
linkTitle: "Stateful Counter"
weight: 1
estimated_time: "5 mins"
card_icon: "fa-solid fa-stopwatch"
description: >
  Preserve in-memory, root filesystem, and durable volume state across actor suspend and resume cycles.
---
# 计数器演示
该演示在 Agent Substrate 上运行有状态 HTTP 服务器 (`counter.go`)，并展示参与者快照如何在挂起和恢复周期中保留状态。
对于每个 HTTP 请求，`counter.go` 都会递增三个计数器：
- 进程内存中的 `preserved memory count`
- `data` `durableDir` 卷上的 `/home/counter/a.txt` 中的 `preserved file counter`
- 容器根文件系统上的 `/rootfs-counter.txt` 中的 `preserved rootfs counter`
演示 `ActorTemplate` 将 `preferredFidelity` 设置为 `SNAPSHOT_FIDELITY_MEMORY`，这会在参与者挂起时捕获进程内存、根文件系统写入和持久卷。当演员恢复时，所有三个计数器都会从上次停止的地方继续。在 `SNAPSHOT_FIDELITY_ROOTFS` 下，持久卷和根文件系统计数器仍然存在，而内存计数器重置为 `1`。在 `SNAPSHOT_FIDELITY_VOLUMES` 下，只有耐用的音量计数器得以幸存。
该演示创建了两个资源：
- `WorkerPool` (`counter`)，`ate-demo-counter` 命名空间中的 Kubernetes 自定义资源。
- `ActorTemplate` (`counter`)，`ate-demo-counter` **atespace** 中的 Substrate API 资源，通过 `kubectl ate` 管理。
## 先决条件
- 安装了 Agent Substrate 的 Kubernetes 集群，如 [快速入门](../../docs/get-started/quickstart.md) 或 [Operator 安装指南](../../docs/guides/operator-install.md) 中所述。在 [kind](https://kind.sigs.k8s.io/) 上，将 `export ATE_INSTALL_KIND=true` 设置在 shell 中，以便 `ate-setup` 定位本地集群和注册表。
- `atenet-router` 配置了 `--ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client` (`ATE_INGRESS_ALLOWED_SPIFFE_IDS`)，以便 `kubectl ate proxy actor` 可以向路由器进行身份验证。
- 安装时设置的快照位置 (`SNAPSHOT_LOCATION`)。 `ATE_INSTALL_KIND=true` 自动将其设置为 `gs://ate-snapshots/`。
## 如何在 Agent Substrate 上运行
本演练部署默认的 `gvisor` 沙箱变体 (`gvisor-default`)。有关 `microvm` 变体，请参阅[在 microVM 上运行](#running-on-microvm)。
[快速入门](../../docs/get-started/quickstart.md) 已部署此演示，创建 `my-counter-1`，并在端口 `8000` 上启动其代理。如果您运行过它，请跳至[如何使用](#how-to-use)。
### 1. 构建和部署
> [!注意]
> 请勿手动编辑 `demos/counter/counter.yaml.tmpl` 或 `demos/counter/counter-template.yaml.tmpl`。 `ate-setup` 在部署期间填充其 `${...}` 占位符。
使用 `ate-setup` 构建映像并将演示部署到集群：
```bash
go run ./cmd/ate-setup deploy demo counter
```

这个命令：
- 使用 `ko` 构建计数器服务器映像。
- 应用 [`counter.yaml.tmpl`](counter.yaml.tmpl) 创建 `ate-demo-counter` 命名空间和 `counter` `WorkerPool`，然后等待工作线程推出。
- 创建 `ate-demo-counter` atespace。
- 通过 [`counter-template.yaml.tmpl`](counter-template.yaml.tmpl) 的 Substrate API 创建 `counter` actor 模板。清单使用消息的 protojson 形式，它与 `kubectl ate get actor-template counter -a ate-demo-counter -o yaml` 匹配。
- 等待模板的黄金快照准备就绪。
检查部署的模板：
```bash
kubectl ate get actor-templates -a ate-demo-counter
kubectl ate get actor-template counter -a ate-demo-counter -o yaml
```

### 2. 创建一个反演员
安装 `kubectl-ate` CLI 插件并从 `counter` 模板在 `ate-demo-counter` atespace 中创建一个名为 `my-counter-1` 的参与者：
```bash
go install ./cmd/kubectl-ate
kubectl ate create actor my-counter-1 -a ate-demo-counter --template counter
```

### 3. Actor 的代理
启动一个使用 `atenet-router` 进行身份验证的本地代理，并将本地端口 `8000` 转发到 actor 上的端口 `80`：
```bash
kubectl ate proxy actor my-counter-1 -a ate-demo-counter
```

## 如何使用
当您通过代理发送 HTTP 请求时，`atenet-router` 会将 Actor 恢复到可用的工作 Pod 上并路由流量。
1. 在单独的终端中，发送 HTTP POST 请求以递增计数器：
```bash
curl -X POST http://localhost:8000
```

预期输出：
```text
preserved memory count: 1 | preserved file counter: 1 | preserved rootfs counter: 1
```

2. 验证 actor 是否位于 `ACTOR_STATE_RUNNING` 中并分配给工作单元 pod：
```bash
kubectl ate get actor my-counter-1 -a ate-demo-counter
```

3.手动暂停actor：
```bash
kubectl ate suspend actor my-counter-1 -a ate-demo-counter
```

快照保留在工作节点上并在后台上传到快照存储。传入`--mode=sync`等待上传返回。
重复步骤 1 中的 `curl` 命令：
```bash
curl -X POST http://localhost:8000
```

预期输出：
```text
preserved memory count: 2 | preserved file counter: 2 | preserved rootfs counter: 2
```

Actor 从其快照中恢复，可能位于不同的工作 Pod 上，并且所有三个计数器从 `1` 继续到 `2`。再次运行 `kubectl ate get actor my-counter-1 -a ate-demo-counter` 并检查 `WORKER POD` 列以查看它在哪个工作 Pod 上恢复。
## 到达非默认端口
`counter.go` 还侦听第二个可配置端口（本演示模板中的 `--extra-port=9090`），以通过 `atenet-router` 执行任意端口入口。将 `[local-port:]remote-port` 参数传递给 `kubectl ate proxy actor` 以转发其他端口。首先停止端口 `8000` 上的任何早期代理：
```bash
kubectl ate proxy actor my-counter-1 8000:80 9090:9090 -a ate-demo-counter
```

向本地端口`9090`发送请求：
```bash
curl http://localhost:9090/
```

预期输出：
```text
hello from extra port 9090
```

This reaches the same actor's second listener and resumes the actor if it is suspended.

**当前限制**：仅支持隧道上的 HTTP(S) 流量。尚未通过 `atenet-router` 访问非默认端口上的原始 TCP 或其他非 HTTP 协议。
Delete the actor when finished:

```bash
kubectl ate delete actor my-counter-1 -a ate-demo-counter
```

## 在 microVM 上运行
您还可以在 `microvm` 沙箱类（`ateworker-microvm`，它在 Cloud Hypervisor 上运行 Kata 来宾，并需要在工作节点上使用 `/dev/kvm`）上运行计数器演示。该变体使用：
- [`demos/counter/counter-microvm.yaml.tmpl`](counter-microvm.yaml.tmpl)：`microvm` 沙箱类的 `WorkerPool`。
- [`demos/counter/counter-microvm-template.yaml.tmpl`](counter-microvm-template.yaml.tmpl)：`ate-demo-counter-microvm` 空间中的 `counter-microvm` `ActorTemplate`。
`deploy ate-system` 暂存 microVM 来宾资产并默认应用集群范围的 `microvm` `SandboxConfig` (`--sandbox-classes=gvisor,microvm`)，因此在按照 [快速入门](../../docs/get-started/quickstart.md) 中安装的集群上，使用以下命令部署演示：
```bash
go run ./cmd/ate-setup deploy demo counter-microvm
```

检查部署的模板：
```bash
kubectl ate get actor-templates -a ate-demo-counter-microvm
kubectl ate get actor-template counter-microvm -a ate-demo-counter-microvm -o yaml
```

在 `ate-demo-counter-microvm` atespace 中创建、代理、挂起和删除 microVM actor：
```bash
kubectl ate create actor my-counter-1 -a ate-demo-counter-microvm --template counter-microvm
kubectl ate proxy actor my-counter-1 -a ate-demo-counter-microvm
```

In a second terminal:

```bash
curl -X POST http://localhost:8000
kubectl ate get actor my-counter-1 -a ate-demo-counter-microvm
kubectl ate suspend actor my-counter-1 -a ate-demo-counter-microvm
curl -X POST http://localhost:8000
kubectl ate delete actor my-counter-1 -a ate-demo-counter-microvm
```

## Attaching an External Volume

传递 `--with-external-volume` 以附加安装在 `/external-data` 上的支持 CSI 的外部卷。该标志在 `counter.go` 上设置 `--validate-existing-file-path=/external-data/test.txt`，因此 `curl` 返回 `failed to read test file: open /external-data/test.txt: no such file or directory`，直到卷上存在 `/external-data/test.txt`。
> [!重要]
> 外部卷是 **预览** 功能，需要 `ExternalVolumes` 预览功能门以及带有 `CSIDriverConfig` 的改编 CSI 驱动程序（请参阅 [CSI 卷](../../docs/guides/csi-volumes.md) 和 [部署 CSI 驱动程序](../../docs/guides/csi-deployment.md)）：
```bash
# 1. Deploy ate-system with the ExternalVolumes preview gate enabled
go run ./cmd/ate-setup deploy ate-system \
  --preview=ExternalVolumes \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client

# 2. Install a bundled CSI driver and its CSIDriverConfig:
#    - NFS (creates StorageClass csi-nfs-sc, requires the nfsd kernel module on nodes):
go run ./cmd/ate-setup setup csi nfs
#    - Or hostpath on kind clusters (creates StorageClass csi-hostpath-sc):
# go run ./cmd/ate-setup setup csi hostpath

# 3. Delete any existing counter demo (templates are immutable), then deploy with the external volume
go run ./cmd/ate-setup delete demo counter
kubectl wait --for=delete namespace/ate-demo-counter --timeout=60s
go run ./cmd/ate-setup deploy demo counter \
  --with-external-volume \
  --storage-class=csi-nfs-sc \
  --preview=ExternalVolumes

# 4. Create the actor with --preview enabled on kubectl ate
kubectl ate --preview create actor my-counter-1 -a ate-demo-counter --template counter
```

## 设置
除了 [docs/guides/operator-install.md](../../docs/guides/operator-install.md#settings) 中的设置之外，安装程序还通过相同的标志、环境变量和配置文档通道读取这些设置。
|关键|环境变量|旗帜|默认 |适用于 |
|------------------------------------|-----------------------------------------------------|--------------------------------------|------------------------|------------------------|
| `demo.counter.storageClass` | `STORAGE_CLASS` | `--storage-class` | `standard` | `deploy demo counter` |
| `demo.counter.withExternalVolume` | `ATE_DEMO_COUNTER_WITH_EXTERNAL_VOLUME` | `--with-external-volume` | `false` | `deploy demo counter` |
## 如何卸载
从集群中删除计数器演示资源：
```bash
go run ./cmd/ate-setup delete demo counter

# Or for the microVM variant:
go run ./cmd/ate-setup delete demo counter-microvm
```

这将删除从演示模板创建的参与者、模板本身（及其黄金参与者和黄金快照）、演示空间和工作池。