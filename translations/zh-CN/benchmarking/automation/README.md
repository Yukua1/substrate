# 基板基准测试自动化
基底分支的预定、可重复的基准测试运行。上的 CronJob
**编排集群**驱动完整的构建/部署/运行/拆卸周期
针对单独的 **测试集群**，[tests.yaml](tests.yaml) 中的每个条目一次。
每次运行都会通过 `benchmarking/locust/runner.py` 将结果上传到 GCS
(`type: locust`)、`benchmarking/nighthawk-ingress/runner.py` (`type: nighthawk-ingress`、
路由器容量基准 — 请参阅
[基准测试/nighthawk-ingress/README.md](../nighthawk-ingress/README.md))，或
`benchmarking/nighthawk-egress/runner.py`（`type: nighthawk-egress`，出口
网关容量基准，参见
[基准测试/nighthawk-egress/README.md](../nighthawk-egress/README.md))。
要从工作站运行冷恢复测试，请参阅
[ateapi-cold-resume.md](ateapi-cold-resume.md)。
## 它是如何工作的
1. CronJob 在编排集群上触发； Pod 启动（协调器 +
 DIND 边车）。
2. Orchestrator等待DIND，复制相应的`ate-dev-env.sh`，运行
 `gcloud container clusters get-credentials` 用于测试集群。
3. 在 `--branch` 浅克隆 `--repo`，捕获提交哈希。
4. `docker build && docker push` 为每种测试类型构建跑步者图像
 使用中，标记有提交哈希：`${KO_DOCKER_REPO}/locust-test:<commit>`，
 `${KO_DOCKER_REPO}/nighthawk-ingress-test:<commit>` 和/或
 `${KO_DOCKER_REPO}/nighthawk-egress-test:<commit>`。
5. `go run ./cmd/ate-setup deploy ate-system`（与`ATE_CREDENTIAL_PROVIDER`
 在 `.ate-dev-env.sh` 或 `--credential-provider` 中的测试
 `ateArgs`；通过 `--sandbox-classes=<class>` 所以 `deploy ate-system`
 安装测试的类，并且对于 `microvm`，暂存 microVM guest 虚拟机
 资产到 `<BUCKET_NAME>-assets` 并应用集群范围的 `microvm`
 `SandboxConfig`) + `基准测试/工作负载/deploy.sh
 --deploy --sandbox-class <class>`（这些构建并推送底层/工作负载
 通过 `ko` 的图像作为部署步骤的一部分 - 没有单独的
 图像构建步骤）。安装将 `ATE_API_AUTHZ_BOOTSTRAP_OWNERS` 设置为
 `ate-client` 和 `benchmarking/benchmark-runner` ServiceAccounts，因此
 跑步者的调用通过[授权](../../docs/guides/authorization.md)，并设置
 `ATE_INGRESS_ALLOWED_SPIFFE_IDS` 至 `benchmarking/benchmark-runner`
 特使入口路由器。 
对于 `nighthawk-ingress` 测试，编排器还额外修补了
 `atenet-router` 在 `deploy_substrate` 之后部署：`envoyCpu`
 是基准的自变量和已发货的清单集
 没有cpu资源或者`--concurrency`，所以每次测试pin脚cpu
 requests=limits 并且 Envoy 的线程计数到它自己的 `envoyCpu`，然后
 在部署工作负载之前等待部署。之后的拆解
 每次测试都会重新部署基板，因此引脚永远不会超过其运行寿命。 
对于 `nighthawk-egress` 测试 `benchmarking/workloads/deploy.sh --deploy`
 不运行（`USES_SHARED_WORKLOADS = False`）。协调器引脚
 `deployment/atenet-egress` 到 1 个副本，CPU 请求=限制
 `envoy` 和 `ext-proc` 以及 `envoyCpu` 上的 Envoy 线程数运行
 `hack/setup-e2e-egress-tls-kind.sh`，并部署 `nighthawk-server` 和
 `nighthawk/tester` 演员。每次测试后的拆卸都会删除它们。
6. 对于 `tests.yaml` 中的每个测试，或仅对于 `--test-name` 命名的测试：
 - 使用刚刚构建的测试类型映像提交作业（`runner-job.yaml.tmpl` 为蝗虫，
 `nighthawk-ingress-runner-job.yaml.tmpl` 用于夜鹰入口，
 `nighthawk-egress-runner-job.yaml.tmpl` 用于夜鹰出口）。 
Locust Job 还会获取带有目标集群名称的 `--metadata`，
 位置和项目，与 `BENCHMARK_METADATA` 环境合并
 变量（JSON 对象）（如果设置）。测试中自己的一个`--metadata`
 `flags` 也被合并进来，它的按键在冲突中获胜。 
- 轮询直到完成/失败/超时；尾部原木；删除作业。 
- 分解工作负载+底层。 
- 如果不是最后一次测试，则重新部署它们，以便下一次运行干净地开始。
## 选择沙箱类
`tests.yaml` 中的每个条目都可以设置 `sandboxClass: gvisor | microvm`（默认
`gvisor`）。这控制了基准 WorkerPool 上的 `spec.sandboxClasses[0].name`
及其 `workerImage`（`ateworker-gvisor` 与 `ateworker-microvm`）。 `nighthawk-egress`
部署自己的 gVisor 装备并仅接受 `gvisor`。
对于 `microvm` 测试，目标集群必须具有支持 KVM 的节点。的
Orchestrator 上传 microVM 资产，因此其 Workload Identity 主体
必须能够写入他们所在的存储桶。在 GKE 上是
`<BUCKET_NAME>-assets`，其中 `BUCKET_NAME` 来自 `.ate-dev-env.sh`。
## 设置
```bash
./benchmarking/automation/setup.sh
```

向导将存储库的 `.ate-dev-env.sh` 视为事实来源
目标集群的环境并将其快照到
`scratch/target-clusters/<name>.sh`。它仅提示目标集群
名称（`tests.yaml` 中的路由键）和 GCP 项目 ID
Orchestrator 映像注册表。然后它构建+推送 Orchestrator 镜像
至 `gcr.io/<ORCH_PROJECT_ID>/ate-images/substrate-benchmark-orchestrator:<short-commit>`
（如果 `benchmarking/automation/` 未提交，则带有 `-dirty` 后缀
更改）并渲染 `scratch/cronjob.yaml`、`scratch/test-list.yaml` 和
`scratch/target-clusters.yaml`。您可以根据您的需要编辑 `.ate-dev-env.sh`
工作负载集群直接在配置映射中。
然后编辑 `scratch/cronjob.yaml` 中的 `--repo / --branch / --dest` 参数并
适用：
```bash
kubectl --context=<orchestration-cluster> apply -f scratch/cronjob.yaml
```

立即触发而不是等待调度：
```bash
kubectl --context=<orchestration-cluster> -n substrate-benchmark \
  create job --from=cronjob/substrate-benchmark manual-$(date +%s)
```

要更改计划，请在 `scratch/cronjob.yaml` 中编辑 `spec.schedule`（
默认为 `0 3 * * *`，凌晨 3 点（UTC）。
## 从工作站运行
两个标志替换了 CronJob 的克隆和 ConfigMap：
- `--substrate-dir DIR` 按原样构建结帐，未提交的更改
 包含在内，而不是在 `--branch` 处克隆 `--repo`。通过 `--repo` 或
 `--branch` 与它是一个错误。一棵脏树标记其图像和结果
 `<commit>-dirty-<random>`。
- `--env-file FILE` 源文件为每个测试归档，无论是什么
 `targetCluster`，而不是 `--target-cluster-dir/<targetCluster>.sh`。 
用它传递 `--target-cluster-dir` 是一个错误。结帐自己的 `.ate-dev-env.sh` 就在原处采购并留下
 独自一人；对于每个测试，任何其他文件都会复制为 `.ate-dev-env.sh`，并且
 在它之后删除，并且如果这会覆盖则运行拒绝开始
 结帐自己的文件。
每个测试都运行 `ate-setup delete ate-system` 和
集群上的 `benchmarking/workloads/deploy.sh --delete` env 文件
运行之前和之后的名称。不要将其指向您的集群
分享。协调器运行 `gcloud container clusters get-credentials`
到临时目录下自己的 kubeconfig 中，这样你的 kubectl
上下文没有改变。本身源自 `.ate-dev-env.sh` 的脚本，
例如`benchmarking/workloads/deploy.sh`，仍然使用`KUBECONFIG`
文件导出，因此请将其保留在 env 文件之外。设置 docker auth 为
在运行 .env 文件的 `KO_DOCKER_REPO` 注册表之前。
您需要 Python 3.10 或更高版本、`docker`、`git`、Go、`gcloud` 以及
`gke-gcloud-auth-plugin` 组件，以及 `PATH` 上的 `kubectl`。科跑
从 `hack/tools/ko` 到 `go tool`。协调器轮询 `docker info`
首先，如果 Docker 在 2 分钟内没有运行，则失败。相对路径
在标志中解析您当前的目录。
```bash
python3 -m venv benchmarking/automation/venv
benchmarking/automation/venv/bin/pip install -r benchmarking/automation/requirements.txt
benchmarking/automation/venv/bin/python -u benchmarking/automation/orchestrator.py \
  --substrate-dir . --env-file .ate-dev-env.sh \
  --dest gs://<DEST_BUCKET>/<PREFIX> \
  --tests benchmarking/automation/tests.yaml --test-name <NAME>
```

[ateapi-cold-resume.md](ateapi-cold-resume.md) 完成一次完整的运行
冷恢复测试就是这样。为了更快的循环，只重建
针对已有基板的集群的跑步者，请参阅
[基准测试/nighthawk-ingress/run-dev.sh](../nighthawk-ingress/run-dev.sh)。
## 测试集群先决条件
使用底层所需的 beta API、工作负载创建测试集群
启用身份和托管 OpenTelemetry。控制平面必须打开
库伯内特斯 1.36+。 Substrate 发现 PodCertificateRequest 并
ClusterTrustBundle 独立，每个都优先选择 `certificates.k8s.io/v1`
并在没有提供稳定资源时使用 `v1beta1`。在 GKE 1.36 上，
在创建集群时启用两个 beta API：
```bash
gcloud container clusters create <CLUSTER_NAME> \
  --location=<CLUSTER_LOCATION> \
  --num-nodes=5 \
  --workload-pool=<PROJECT_ID>.svc.id.goog \
  --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS \
  --enable-kubernetes-unstable-apis=certificates.k8s.io/v1beta1/podcertificaterequests,certificates.k8s.io/v1beta1/clustertrustbundles
```

在 GKE 1.37 或更高版本上，省略 `--enable-kubernetes-unstable-apis`；的
默认情况下提供所需的 API。有关详细信息，请参阅基质-gke 中的[集群设置指南](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/README.md#2-create-cluster)。
编排集群需要 Workload Identity，但不需要特殊的 API。它仅
曾经运行一个 pod（协调器 + DIND sidecar），因此单个区域节点
将成本降至最低：
```bash
gcloud container clusters create <ORCH_CLUSTER_NAME> \
  --location=<ORCH_ZONE> \
  --workload-pool=<ORCH_PROJECT_ID>.svc.id.goog \
  --num-nodes=1
```

## IAM 先决条件
此设置假设集群和目标 GCS 存储桶均已存在。
需要两个工作负载身份绑定。
两个 ServiceAccount 均由清单创建（`cronjob.yaml` 表示
Orchestrator KSA，运行器 KSA 的 `runner-job.yaml.tmpl` — 应用者
`orchestrator.py` 在运行时），因此没有 `kubectl create serviceaccount` 步骤
需要。将 IAM 角色直接授予每个 KSA 的 Workload Identity 主体
（无需 GSA/注释）。主要格式为：
```
principal://iam.googleapis.com/projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/<PROJECT_ID>.svc.id.goog/subject/ns/<NAMESPACE>/sa/<KSA>
```

**Orchestrator Pod**（命名空间中的 KSA `substrate-benchmark-orchestrator`
编排集群项目上的`substrate-benchmark`）需要：
- 测试集群项目上的 `roles/container.admin` — 需要管理
 集群范围的资源（CRD、ClusterRoles、ClusterRoleBindings、
 `ate-setup deploy ate-system` 创建的命名空间）。 
`container.developer` 还不够——它故意省略了
 `container.clusterRoles.*` 和 `container.customResourceDefinitions.*`
 权限。
- `KO_DOCKER_REPO` 上的 `roles/artifactregistry.writer` — 适用于 `ko`（基板
 图像）和 `docker push`（蝗虫图像）。
```bash
ORCH_PRINCIPAL="principal://iam.googleapis.com/projects/<ORCH_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<ORCH_PROJECT_ID>.svc.id.goog/subject/ns/substrate-benchmark/sa/substrate-benchmark-orchestrator"
gcloud projects add-iam-policy-binding <TEST_PROJECT_ID> \
  --role=roles/container.admin --member="${ORCH_PRINCIPAL}"
gcloud projects add-iam-policy-binding <TEST_PROJECT_ID> \
  --role=roles/artifactregistry.writer --member="${ORCH_PRINCIPAL}"
```

**Runner Job pod** (KSA `benchmark-runner` in namespace `benchmarking` on the
test cluster's project) needs `roles/storage.objectUser` on the destination
bucket so `runner.py` can upload results:

```bash
RUNNER_PRINCIPAL="principal://iam.googleapis.com/projects/<TEST_PROJECT_NUMBER>/locations/global/workloadIdentityPools/<TEST_PROJECT_ID>.svc.id.goog/subject/ns/benchmarking/sa/benchmark-runner"
gcloud storage buckets add-iam-policy-binding gs://<DEST_BUCKET> \
  --role=roles/storage.objectCreator --member="${RUNNER_PRINCIPAL}"
```

## 更新测试
`tests.yaml` 通过安装在以下位置的 ConfigMap 传递给编排器：
`/etc/orchestrator/tests.yaml`，所以镜像不需要重建
测试列表发生变化。只需重新应用配置映射即可。