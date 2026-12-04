# ate-setup 命令
Every `ate-setup` command, and the common global flags.
`go run ./cmd/ate-setup --help` lists them all.

```
go run ./cmd/ate-setup [global flags] <command> [flags]
```

`ate-setup` 每次调用只运行一个命令。
## 全局标志
这些配置每个命令，并且可能出现在它之前或之后，除了
`--version`，不接受任何命令。
[`docs/guides/operator-install.md`](../../docs/guides/operator-install.md#settings) 列出
每个设置及其环境变量。
| Flag | Notes |
|---|---|
| `--kind` | Kind overlays, the local registry, and host-architecture image builds. `ATE_INSTALL_KIND=true` when the flag is absent |
| `--atenet-dataplane envoy\|agentgateway` | atenet ingress and egress dataplane (default `envoy`) |
| `--rollout-timeout DURATION` | Readiness timeout for workloads (default `60s`). It also governs the podcertificate-controller and CSI waits, which stay at their 120s default until it is passed |
| `--podcert-workers-per-signer N` | Concurrent workers per podcertificate-controller signer |
| `--cluster-size size0\|size10` | Footprint profile (default `size0`). `size10` assumes a dedicated PostgreSQL node: it resizes the bundled StatefulSet and its `postgresql.conf`, pins the apiserver's connection pool, and raises the podcertificate-controller's API rate limits. `ATE_INSTALL_CLUSTER_SIZE` when the flag is absent |
| `--ateapi-postgres-storage-class NAME` | StorageClass for the bundled PostgreSQL volume instead of the cluster default, such as `dynamic-rwo` on GKE so C4 and N4 nodes can attach it. An existing install must delete the postgres StatefulSet and its claim first. `ATE_API_POSTGRES_STORAGE_CLASS` when the flag is absent |
| `--cordon-system-infra-components` | Keep the system infra components, such as ate-api-server, atenet-router, atenet-egress and postgres, off the worker nodes. Assumes a small shared pool labeled and tainted `ate.dev/workloadType=ate-system-infra:NoSchedule`, across which each workload's replicas are spread, and a one-node pool labeled and tainted `ate.dev/workloadType=ate-postgres:NoSchedule` for postgres alone. `ATE_INSTALL_CORDON_SYSTEM_INFRA_COMPONENTS=true` when the flag is absent |
| `--fake-data-plane` |安装用于控制平面基准测试的假数据平面：fake-atelet 在其 DaemonSet 中占据了 atelet 的位置，采用其 objectstore-plugin 的存储设置，ate-controller 缩放至零，并且 fake-workersync 在 fake-atelet 节点上使用假 Worker 来尊重每个 WorkerPool。达到`deploy ate-system`、`deploy atelet`和`deploy ate-controller`；只有`deploy ate-system`在真假数据平面之间切换集群，另外两个拒绝安装的数据平面以外的数据平面。 `deploy ate-system --fake-data-plane` 拒绝其 WorkerPools 具有工作 Pod 的集群。 fake-atelet 以其默认值运行；基准测试通过可选的 `fake-atelet-tuning` ConfigMap 对其进行调整，其 `FAKE_ATELET_*` 变量设置其标志，并且没有安装创建或重置。演员并不存在；切勿在为真实参与者提供服务的集群上使用它。当标志不存在时 `ATE_INSTALL_FAKE_DATA_PLANE=true` |
| `--ingress-allowed-spiffe-ids IDS` |入口路由器允许到达参与者的客户端的逗号分隔 SPIFFE ID（完全匹配）；任何列出的客户都可以联系任何演员。未设置时，任何客户端都无法通过路由器到达参与者。两个数据平面都需要 HTTPS 和 TLS CONNECT 上的 Pod Identity CA 客户端证书。可以在 TLS 期间或之后检查 SPIFFE URI SAN 白名单，包括在 CONNECT 接受之后，但必须在执行者路由之前拒绝未列出的客户端。 podidentity 签名者发出 `spiffe://cluster.local/ns/<namespace>/sa/<service-account>`。 `ATE_INGRESS_ALLOWED_SPIFFE_IDS` 当标志不存在时 |
| `--egress-gateway-extra-spiffe-ids IDS` |以逗号分隔的 SPIFFE ID，将 ate-api-server 的 `egress_gateway` 角色保留在 atenet-egress 旁边，例如创建 actor JWT 的凭证提供程序。 ate-setup 传递atenet-egress 的ID，然后将每个列出的ID 作为重复的`--egress-gateway-spiffe-id` 标志； unset 不传递任何内容，保留 ate-api-server 的默认值。 `ATE_EGRESS_GATEWAY_EXTRA_SPIFFE_IDS` 当标志不存在时 |
| `--experimental-additional-egress-extproc-service NS/SVC:PORT` |外部处理器授权过滤器 || `--credential-provider JSON` | `deploy ate-system` 和 `deploy atenet` 需要。 JSON 对象：`{"name":"k8s.io"}` 部署并使用捆绑的 Kubernetes Secrets 提供程序，以及仅允许出口网关的 NetworkPolicy； `{"enabled":false}` 关闭出口凭证注入； `{"name":"<provider>","address":"<host>:<port>"}` 使用您自己部署的提供程序。提供者对象的 JSON 数组选择多个，每个提供者服务其名称为其主机的 `ate-secret://` URI。请参阅 [`docs/guides/egress-credential-injection.md`](../../docs/guides/egress-credential-injection.md)。当标志不存在时 `ATE_CREDENTIAL_PROVIDER` |
| `--ateapi-log-level LEVEL` | ate-api-server 日志级别：`debug`、`info`、`warn` 或 `error`。设置后，在每次部署时写入 `ate-api-config` ConfigMap；取消设置将保持已安装的级别（新安装时为 `info`）。更改级别会更新 env-hash 注释并滚动 `ate-api-server`。 `ATE_API_LOG_LEVEL` 当标志缺失时 |
| `--otlp-endpoint URL` |将控制平面遥测数据发送到 `URL`，而不是集群默认值（请参阅 [`benchmarking/telemetry/README.md`](../../benchmarking/telemetry/README.md)）。 `ATE_OTLP_ENDPOINT` 当标志缺失时 |
| `--preview GATES` |预览门作为 `--preview` 传递到每个基板组件：以逗号分隔的门名称，或全部为 `ALL`。当标志不存在时，`ATE_PREVIEW` 或 `config.preview`。即使设置了 `ATE_PREVIEW`，显式的 `--preview=''` 也会将它们全部关闭 |
| `--context NAME` | Kubeconfig 上下文。 `KUBECTL_CONTEXT` 当标志缺失时 |
| `--kubeconfig PATH` |显式 kubeconfig 路径。 `KUBECONFIG` 当标志不存在时 |
| `--no-dev-env` |跳过存储库根目录中的 `.ate-dev-env.sh`。 `NO_DEV_ENV=1` 当标志缺失时 |
| `--version` / `-v` |打印版本 |
| `--image-repo REPO` |从 `REPO` 安装预构建的映像，而不是使用 `ko` 构建它们 |
| `--image-tag TAG` |这些图像带有的标签。两者均需要对方 |
Both have an environment equivalent, read when the flag is absent:
`ATE_IMAGE_REPO` and `ATE_IMAGE_TAG`.

类型部署检查 Docker 是否可用以及已解析的 kubeconfig
在进行任何安装工作之前上下文就已存在。如果上下文缺失，则
错误解释了如何导出现有集群的 kubeconfig 或创建
集群和本地注册表与 `hack/create-kind-cluster.sh`。那个脚本
替换具有相同名称的现有集群。
在部署演示或基准测试之前部署控制平面。这些命令
之前检查配置的系统命名空间中是否有 `deployment/ate-controller`
创建工作负载资源。现有的 Deployment 通过了此检查；正常
推出等待仍会诊断无法准备就绪的工作负载。
## 安装预构建的镜像
Without `--image-repo`, `ate-setup` builds every image from the checkout with
`ko` and pushes it to `KO_DOCKER_REPO`. That is the developer install and is
unchanged.

```
ate-setup deploy ate-system \
  --storage-bucket-name=BUCKET \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=IDS \
  --image-repo REPO \
  --image-tag TAG
```

安装已发布到 `REPO` 的映像，并且从不调用 `ko`。
清单仍然来自结帐处，因此需要一个；它删除了什么
是对注册表的构建和写入访问。发布船号 `ate-setup`
二进制文件，因此从结帐运行它仍然需要 Go。在非 Kind 集群上，
默认的 `--sandbox-classes=gvisor,microvm` 还暂存 microVM guest 虚拟机
`<BUCKET>-assets` 桶中的资产；将 `--sandbox-classes=gvisor` 传递给
仅安装 gVisor。
`REPO` 必须保存安装部署的每个映像，全部位于 `TAG` 下，包括
`envoy-dataplane`，这是从源代码构建的 Dockerfile
`docker buildx`（因此构建需要 `docker` 以及 `ko`）。一个安装
需要一个图像 `REPO` 缺少命名它失败。
版本发布到 `ghcr.io/agent-substrate/substrate` 的图像，其中
`publish release-images`，忽略演示和基准测试假货；看到
[`docs/dev/releasing.md`](../../docs/dev/releasing.md#release-images)。当
`REPO` 中缺少未发布的图像版本，错误如此说明。
每个引用都固定到其标签名称的摘要，该摘要需要一个 HEAD
每个图像请求，因此安装程序需要对 `REPO` 的读取权限，而不仅仅是
集群确实如此。
That read is authenticated with the docker config file and the credential
helpers it names, plus gcloud's own credentials for GCR and Artifact Registry:
Application Default Credentials, falling back to the `gcloud` CLI. Installing
from GCR or Artifact Registry therefore needs no `~/.docker/config.json` entry. Amazon ECR
and Azure Container Registry need credential-helper modules this repository does
not depend on, so those registries need a `docker login` first.

`TAG` 本身可以携带摘要，如 `--image-tag v0.0.0@sha256:...` 中那样。一个标签
已经命名的清单将按书面形式使用，并且不会进行查找。
## 部署
- `deploy ate-system`
- `deploy ate-system --setup-csi=nfs`
- `deploy ate-system --sandbox-classes=gvisor`
- `deploy atelet`
- `deploy apiserver`
- `deploy ate-controller`
- `deploy atenet`
- `deploy podcertificate-controller`
- `deploy sandboxconfig [--sandbox-classes=...]`
- `deploy postgres`
`deploy ate-system` 是整个控制平面：CRD、RBAC、存储、
apiserver、控制器、atenet 和 atelet。默认情况下
（`--sandbox-classes=gvisor,microvm`，也被`deploy sandboxconfig`接受），
它安装集群范围的 `gvisor-default` 和 `microvm` `SandboxConfig`
资源，将 microVM 来宾资产暂存在资产桶中（`rustfs`
善良，GKE 上的 `<BUCKET_NAME>-assets`）。它创建下面的每个 `create` 资源
在途中，因此这些子命令只需要在运行时重做一个
集群。
## Publish

- `publish worker-images`
- `publish release-images`
- `publish release-binaries`
`publish worker-images` 构建并推送工作映像
检出构建并打印它们的参考；一个WorkerPool积分`spec.workerImage`
到使用 ateworker 的构建。
`publish release-images` 构建并推送版本发布的每个图像，
全部标记有构建版本；请参阅[安装预建
图片](#installing-pre-built-images)。
`publish release-binaries` builds `kubectl-ate` for linux and darwin on amd64
and arm64 into `--out` (default `bin/release`), stamped with the build version, commit,
and commit time, each with a `.sha256` file that `shasum -a 256 -c` checks. The
version has to be a release tag. It uploads nothing; the release workflow
attaches the files to the draft release.

## 删除
- `delete ate-system`
- `delete atenet`
- `delete all`
`delete all` 删除所有已注册的演示，然后删除控制平面。
## 创造
`deploy ate-system` 自动创建的个人机密和配置。
- `create jwt-authority-pool`
- `create actor-id-ca-pool`
- `create actor-id-ca-certs`
- `create egress-mitm-ca-pool`
- `create podcertificate-controller-cas`
- `create api-server-env-vars`
- `create api-authentication-config`
- `create api-config`
`create api-server-env-vars`、`create api-authentication-config` 和 `create api-config` 还更新 `Deployment/ate-api-server` 的 env-hash 注释，并将任何正在运行的 Pod 滚动到新配置上。
## 设置
- `setup csi [driver]`
`driver` 是 `nfs`、`hostpath`、`both` 或 `none` 之一，默认为 `nfs`。主机路径仅适用于 KIND 集群。 NFS没有这样的
限制，但它确实需要在节点上加载 `nfsd` 内核模块。

## 基准测试
- `deploy benchmarks`
- `delete benchmarks`
- `--worker-count N`（默认`1`）
- `--sandbox-class gvisor|microvm`（默认`gvisor`）
- `--benchmark-actor-memory SIZE`（默认`256Mi`）
`--benchmark-actor-memory` is a global flag (`BENCHMARK_ACTOR_MEMORY` when it
is absent); the other two are flags of the benchmark commands. See
[`benchmarking/README.md`](../../benchmarking/README.md).

## 演示
- `deploy demo NAME`
- `delete demo NAME`
`NAME` 是以下之一：
|命令 |描述 |
|---|---|
| `deploy demo counter` |一个反演员执行快照、简历和atenet入口|
| `deploy demo counter --with-external-volume [--storage-class NAME]` |相同，加上一个外部卷和一个要验证的预种子文件（需要 `--preview=ExternalVolumes`）。首先运行 `setup csi` 并为其创建的类命名，例如`csi-nfs-sc`；默认为 `standard` |
| `deploy demo counter-microvm` | microVM 工作线程的反演示 |
| `deploy demo egress` |通过atenet执行出口策略；参与者信任出口网关的 CA |
| `deploy demo egress-microvm` | microVM 工作线程也是如此 |
| `deploy demo jupyter` |每个参与者一个 Jupyter 笔记本服务器，通过 atenet 入口访问 |
| `deploy demo sandbox` |由沙箱客户端驱动的按需沙箱参与者 |
| `deploy demo multi-template` |两个 ActorTemplate 共享一个 WorkerPool |
| `deploy demo parking` |演员在小型 WorkerPool 上停车和停车 |
| `deploy demo claude-code-multiplex` |多个 Claude Code 代理复用到一个 WorkerPool 上（需要 `ANTHROPIC_API_KEY`、`KO_DOCKER_REPO`）|
每个都有一个匹配的 `delete demo NAME`。演示标志绑定
仅部署方；拆解从不读取它们。
此处的演示列表不是硬编码的 - 它是从注册表构建的
[`internal/demos`](internal/demos)，每个演示一个包，所以
`go run ./cmd/ate-setup deploy demo --help`对于这两个列表都是权威的
和每个演示标志。新的演示是一个新的包，添加到
[`internal/demos/all`](internal/demos/all)。