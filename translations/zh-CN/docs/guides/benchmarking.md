---
title: "Benchmarking"
linkTitle: "Benchmarking"
weight: 15
docsite: false
description: >
  Measure Agent Substrate performance, actor density frontiers, and OpenTelemetry throughput at scale.
---
# 基材基准测试
这是用于大规模对 Substrate 性能进行基准测试的新兴套件。
该套件还可以测量遥测音量和 OTel 的容量
收集器：基质及其参与者发送了多少跟踪数据和度量数据，
以及收藏者能否接受。要进行测量，请阅读
[遥测/README.md](../../benchmarking/telemetry/README.md)。对于先决条件和
场景阶梯，阅读[observability.md](observability.md)。
## 部署基准测试
> [!重要]
> 获取环境配置文件（例如 `source .ate-dev-env.sh`）
> 首先设置 `PROJECT_ID` 等。
>
> 部署脚本还自行获取 `.ate-dev-env.sh`，这会覆盖
> shell 中设置的任何内容。当驱动除该文件之外的集群时
> 描述、设置 `NO_DEV_ENV=1` 并显式导出每个设置。
>
> **对于本地类型集群**：将 `KO_DOCKER_REPO` 设置为本地注册表，以便在没有远程云凭据的情况下提取图像：
> 
```bash
> 导出 KO_DOCKER_REPO="localhost:5001"
> 
```
> [!重要]
> ate-api-server 检查每个调用
> [授权](authorization.md)，Locust 将其称为
> `benchmarking/default` 服务帐户。 Envoy 入口路由器还需要
> 安装时客户端 SPIFFE ID 的白名单。安装基板
> 两种设置中的 `benchmarking/default` 以及默认的 `ate-client`
> 所有者：
> 
```bash
> ATE_API_AUTHZ_BOOTSTRAP_OWNERS=system:serviceaccount:ate-system:ate-client,spiffe://cluster.local/ns/benchmarking/sa/default \
> ATE_INGRESS_ALLOWED_SPIFFE_IDS=spiffe://cluster.local/ns/benchmarking/sa/default \
> 运行 ./cmd/ate-setup 部署 ate-system
> 
```
> 夜间自动设置；看到
> [自动化/README.md](../../benchmarking/automation/README.md)。
请注意，部署基准测试并不运行它们。你一定要去Locust's
用于开始测试的 Web UI。
单个包装器部署规模工作负载、构建和推送 Locust
图像，然后部署 Locust 工作人员：
```bash
./benchmarking/deploy_locust.sh --deploy
```

有用的标志：
* `--worker-count N` — `WorkerPool` 副本的数量（默认为 1）。
* `--worker-memory SIZE` — 每个 `WorkerPool` Pod 的内存请求和限制
 （默认未设置，pod 未调整大小）。将其设置为高于节点可分配空间的一半
 每个节点配备一个工作人员的内存。
* `--skip-build` — 重用现有的 `:latest` 蝗虫图像（跳过
 `docker build && docker push` 步骤）。
拆除所有内容（蝗虫然后工作负载，按相反顺序）：
```bash
./benchmarking/deploy_locust.sh --delete
```

顶级安装程序也可以进行相同的操作
便利性：
```bash
go run ./cmd/ate-setup deploy benchmarks
go run ./cmd/ate-setup delete benchmarks
```

`--skip-build` 和 `--worker-memory` 仅在调用时可用
直接`benchmarking/deploy_locust.sh`。
### 设置
`ate-setup` 除了读取这些设置之外，还读取这些设置
[docs/guides/operator-install.md](operator-install.md#settings)，通过相同的
标志、环境变量和配置文档通道。
|关键|环境变量|旗帜|默认|适用于 |
|--------------------------|--------------------------------------------------------|----------------------------------------|----------|--------------------------------------------------------|
| `benchmark.actorMemory` | `BENCHMARK_ACTOR_MEMORY` | `--benchmark-actor-memory` | — | （全球）|
| `benchmark.sandboxClass` | `ATE_BENCHMARK_SANDBOX_CLASS` | `--sandbox-class` | `gvisor` | `deploy benchmarks`、`delete benchmarks` |
| `benchmark.workerCount` | `ATE_BENCHMARK_WORKER_COUNT` | `--worker-count` | `1` | `deploy benchmarks`、`delete benchmarks` |
## 运行测试
### Locust Web UI
* 运行`kubectl port-forward svc/locust -n benchmarking 8089:8089`
* 在浏览器中访问`http://localhost:8089`进行配置并开始负载测试。
您可以选择的不同用户类别是不同类型的负载行为
你可以扔给系统。请注意，“CounterUser”加载类型需要
安装计数器演示。
您还可以配置诸如用户数量、这些用户的速度等内容
产生、发出请求的频率以及是否进行跟踪
已启用。
在部署时选择用 boomer 而不是 Python 实现的用户类
time — 堆栈在每次部署时运行一个：
```bash
./benchmarking/locust/deploy.sh --deploy --user-class durdir
```

### 无头（仅限自动化）
`runner.py` 在没有 Web UI 的情况下运行测试，将 CSV、日志和跟踪写入
`--dest`。每晚自动化将其作为测试集群上的作业提交；是的
不是本地入口点。请参阅[自动化/README.md](../../benchmarking/automation/README.md)。
```bash
python3 runner.py -f tests/<user-class>.py -t 1m -u 1 --name <run-name> --dest /tmp/bench
```

四个标志控制可选的运行后测量，如
[基准输出文件](#benchmark-output-files)：
* `--cluster-facts` / `--no-cluster-facts`：读取节点容量和worker pod
 运行结束后从 Kubernetes API 进行计数，以得出密度边界，
 对于 `oom_events`，worker pod 会在运行期间重新启动并驱逐。 
默认开启。传递 `--no-cluster-facts` 以跳过 Kubernetes API 发现。
* `--prometheus-url`：从中获取服务器端遥测数据的 Prometheus。 
默认为安装的集群内服务
 [可选：Prometheus + Grafana](#optional-prometheus--grafana)。
* `--atelet-lag-s`：运行后等待多长时间才读取
 atelet 的指标。默认为 70。
* `--phase-breakdown` / `--no-phase-breakdown`：读取atelet和worker pod
 运行结束后记录并将暂停/恢复阶段百分位数添加到
 `stats.jsonl`。默认开启；需要 `ate-system` 中的 `pods/log` 访问权限并且
 `benchmark-workloads`（在 `automation/manifests/runner-job.yaml.tmpl` 中授予）。 
请参阅[分析/README.md](../../benchmarking/analysis/README.md#automated-runs)。
测试特定的标志附加到同一命令；请参阅以下部分。
### DurDir 基准测试
DurDir 基准测试评估参与者挂起/恢复性能、磁盘持久性开销、
当持久目录附加到参与者时，状态恢复延迟。
#### DurDir 配置旋钮
* `--durdir-file-size-bytes`：数据文件的大小（以字节为单位）（默认 `8388608` = 8 MiB）。
* `--resume-mode`：恢复触发模式：
 * `explicit`（默认）：客户端在发送流量之前调用 `ResumeActor` RPC。 
* `implicit`：客户端在没有显式唤醒 RPC 的情况下通过路由器发送流量，测试流量触发的恢复。
* `--durdir-read-mode`：验证读取模式：
 * `data`（默认）：服务器返回完整的有效负载字节以进行客户端 SHA-256 验证。 
* `digest`：服务器对文件进行哈希处理并返回大小和摘要，从而减少网络传输。
* `--durdir-template`：Actor模板名称：
 * `glutton-durdir-data`（默认）：附加持久数据目录，无需内存快照恢复。 
* `glutton-durdir-full`：附加持久数据目录并执行全内存快照恢复。 
* `glutton-storage`：连接外部 CSI 卷而不是耐用的
 目录。 `deploy_locust.sh`和`workloads/deploy.sh`仅配备
 当 `--storage-class-name` 命名现有 StorageClass 时。运行它
 NFS，用`go run ./cmd/ate-setup setup csi nfs`安装并通过
 `--storage-class-name csi-nfs-sc`，e2e 测试也使用该类。
#### DurDir 报告的指标
* `DurDirWrite`：创建数据文件的初始截断写入。
* `DurDirServeInitial`：文件创建后立即首先读取。
* `SuspendActor`：Actor 挂起延迟（快照创建+持久上传）。
* `ResumeActor`：Actor 恢复延迟。
* `DurDirServeAfterResume`：恢复后首次读取（测量恢复卷上的页面错误/延迟加载开销）。
* `DurDirServeWarm`：同一活动周期内的后续读取（缓存状态基线）。
* `DurDirOverwrite`：使用校验和验证就地文件覆盖。
### Sweperf 基准测试
sweperf 基准重播参与者内部记录的 SWE-Perf 任务，暂停并执行
在周期之间恢复以衡量现实情况下参与者状态转换的成本
代理工作量。一项任务默认为四个周期。每个任务都在一个新的 actor 上运行：一次
最后一个周期结束，演员被删除，用户为下一个周期创建一个新演员
任务。
#### Sweperf 任务
每个任务都是一个条目（名称、摘要固定图像、步数）
`workloads/manifests/sweperf/sweperf-images.json`。它的ActorTemplate，`sweperf-<name>`，
生成到`workloads/manifests/sweperf/generated/`并签入。添加或更改
任务，编辑目录并重新生成：
```bash
SWEPERF=benchmarking/workloads/manifests/sweperf
python3 -m venv "${SWEPERF}/venv" && "${SWEPERF}/venv/bin/pip" install -r "${SWEPERF}/requirements.txt"
"${SWEPERF}/venv/bin/python" "${SWEPERF}/generate_sweperf_templates.py" '*'
"${SWEPERF}/venv/bin/python" "${SWEPERF}/generate_sweperf_templates.py" --check   # fail if generated/ is missing or stale
hack/verify/benchmarking-python.sh   # unit tests, as CI runs them
```

部署任务和 sweperf 用户类：
```bash
WORKLOAD_TEMPLATES=sweperf-django-11099 ./benchmarking/workloads/deploy.sh --deploy
./benchmarking/locust/deploy.sh --deploy --user-class sweperf
```

然后用 `--sweperf-template sweperf-django-11099` 开始运行并
`--sweperf-total-steps 15`，在 Locust Web UI 中或通过 `LOCUST_SWEPERF_TEMPLATE` 设置
和`LOCUST_SWEPERF_TOTAL_STEPS`。客户端从该选项中获取步数，而不是
来自模板，因此它必须与目录匹配。
#### Sweperf 报告的指标
所有行均以毫秒为单位。 CEL（命令执行延迟）是跟踪命令的时间
据 `replay.py` 报道，它在沙箱内运行。
* `ResumeToFirstExec`：恢复RPC启动，直到沙箱接受周期的`/execute`。
* `CycleCEL`：CEL 一个周期。
* `TaskCEL`：CEL 对一项任务进行总结。
* `TaskWallClock`：一项任务的客户端挂钟，不包括周期间思考时间和参与者
 启动。
* `CreateAtespace`、`CreateActor`、`ResumeActor`、`SuspendActor`、`DeleteActor`：服务器端
 从响应预告片开始每个控制平面 RPC 的运行时间，或者没有响应预告片的客户端时间。
* `<rpc>_rtt`：同名RPC的客户端往返，仅在trailer启动时记录
 存在，因此网络和队列开销保持单独可见。
* `Workload_Cycle_<n>`：周期 `n` 的客户端时间：`POST /execute` 加上 `/status` 轮询直到
 工作完成。轮询每个 `--sweperf-poll-interval-ms`（默认 100），因此这一行位于
 最多比作业实际结束时间高出一个时间间隔。
对新参与者的活跃度检查已经运行，因此每个任务的第一个周期
在一个刚开始工作的演员上运行，其简历是空操作。其成功的`ResumeActor`，
不记录`ResumeActor_rtt`和`ResumeToFirstExec`样本；失败仍然存在。
任务的最后一个周期不会暂停：参与者会直接从运行中删除。一个
`n` 周期的任务因此记录 `n - 1` `SuspendActor` 样本，以及 `TaskWallClock`
不包括最终暂停。 `DeleteActor` 因此多次删除正在运行的演员，
包括其沙箱拆解，因此它与暂停的旧运行无法比较
删除之前的演员。
`locust_users` 计算的是现场演员而不是虚拟用户：当用户启动
actor 会在该 actor 被删除时掉落，因此当用户等待时，它会在任务之间切换
开始它的下一个演员。
`CreateAtespace` 每个工作线程发送一次，而不是每个任务发送一次，并且仅当 `CreateActor` 时才再次发送
报告atespace丢失。
当运行结束时，关闭会取消仍在运行的循环。通话以这种方式缩短记录
什么都没有，并且被中断的任务没有记录 `TaskCEL` 或 `TaskWallClock` 行，因此结束
一次运行不会表现为一系列失败。
#### Sweperf 日志行
婴儿潮一代日志还包含用于后处理的每个任务事实，该事实运行
评估可以使用 `cel` 源的 `json_lines` 阅读器读取
(`benchmarking/evaluate/README.md`)，其中测试条目的配置决定
任务是否好。该基准不评判任何东西。持续时间为
毫秒。
* `Completed sweperf cycle`: `actor`, `cycle`, `cel_ms` (执行失败时为0),
 `wall_ms`（恢复开始到循环结束）、`ok`（执行成功，挂起也成功）
 如果有的话），`resume_ms`（如 `ResumeActor` 行；对于无操作恢复省略）
 和 `ttfe_ms`（恢复异步确认的启动；省略，无操作，并且用于无操作
 即使它的执行得到一个也可以恢复）。
* `ResumeActor failed in step`：还带有 `wall_ms`。该循环将在下一个重试
 迭代，失败尝试的时间计入任务的 `wall_ms`。
* `sweperf task record`，每个完成的任务一个：`v` (1)，`user`（boomer goroutine ID，唯一
 每个 boomer 进程）、`actor`、`template`、`cycles` 和 `steps`（循环和跟踪步骤
 计算运行的任务，在开始时解决，因此运行中更改为
 `--sweperf-num-cycles`或`--sweperf-total-steps`从下一个任务开始适用； `cycles`是
 上限为 `steps`)、`task_start`（会话开始时）和 `end`、`startup_ms`
 （`CreateActor` 直到沙箱回答 `/status`）、`cel_ms` 和 `wall_ms`（如 `TaskCEL`
 和 `TaskWallClock`）、`think_ms`（任务周期之间的思考时间）、`resume_max_ms`
 （最慢的非无操作恢复），`ttfe_max_ms`（最慢的 `ttfe_ms`；之后无循环时省略
 无操作恢复获得异步确认，因此始终适用于单周期任务），`retries`
 （恢复失败）、`failed` 和第一次失败的 `fail_step`（`resume`、`execute` 或
 `suspend`) 和 `fail_cycle`。
* `SuspendActorAsync failed`（同步生命周期模式下的 `SuspendActor failed`）：`actor` 和
 `err`。与其他故障线一样，它将从未记录记录的任务与其参与者联系起来。
* `sweperf on_start failed`：还带有 `user`，将失败的启动与其用户联系起来。
* `sweperf shutdown started`：工人开始拆除。初创公司和飞行周期
 被取消：中断的任务不记录任何任务记录，并在其后记录启动失败
 属于拆解，不属于运行。
### ate-env 基准测试
`ate-env` 基准测试 (`--user-class ate_env`) 执行
[`ate-env-guest`](https://github.com/agent-substrate/env/tree/1c08a7a578afd896373511a83beb242aec1425c0/cmd/ate-env-guest)
来自 `agent-substrate/env` 的沙盒图像。它遵循`glutton`的
唤醒/保持/休眠生命周期，但将合成 HTTP `/ping` 调用替换为
来宾内部真实的 `"hello world"` 进程执行（`StartProcess(["echo",
"hello world"])` + `StreamProcessOutput(follow: true)`) 直接通过 gRPC
通过 `atenet-router`（每个 VU 的 `1 dns:///` gRPC 通道）。
在提交 `1c08a7a` 时从 `agent-substrate/env` 构建来宾映像（请参阅
[`workloads/manifests/ate-env-template.yaml.tmpl`](../../benchmarking/workloads/manifests/ate-env-template.yaml.tmpl)),
然后部署`ate-env`模板和用户类：
```bash
ATE_ENV_IMAGE=<image> WORKLOAD_TEMPLATES=ate-env ./benchmarking/workloads/deploy.sh --deploy
./benchmarking/locust/deploy.sh --deploy --user-class ate_env
```

#### ate-env 配置旋钮
重用 `glutton` 的运行时和启动旋钮：
`--min-wait-time`、`--max-wait-time`、`--min-live-time`、`--max-live-time`、
`--max-pings-per-wake`、`--lifecycle-mode`（`sync` | `async` | `none`）、
`--trace-probability` 和 `--actors-per-user`。
#### ate-env 报告的指标
* `CreateAtespace`、`CreateActor`、`ResumeActorFirstResume`、`ResumeActor`、
 `SuspendActor`、`SuspendActorAsync`、`DeleteActor`：控制平面生命周期
 RPC 延迟。
* `AteEnvExec`：`"hello world"` 的综合端到端延迟（`StartProcess` +
 `StreamProcessOutput` 以 `exit_code == 0` 退出并且
 `stdout == "hello world\n"`）。
* `CrashCount`：恢复期间进入`ACTOR_STATE_CRASHED`的演员。
### 代理会话基准
代理会话基准 (`--user-class agentsession`) 模拟一组
基材上的编码剂。每个 Locust 用户都是一个会话：一个 Actor 驱动
通过脚本化的 20 步编码任务（“克隆存储库、构建它、修复测试、
重构，打包”），其中每一步都会花费沙箱的 CPU、内存、
磁盘和网络是真正的编码代理的操作。步骤之间的代理
正在“等待法学硕士思考”：司机**暂停演员**
步骤的思考时间，下一步的第一个请求**通过
Atnet 路由器**（请求停车）。大部分空闲会话加上快速唤醒是
这正是衡量的超额认购故事。
整个工作负载是一个 YAML 脚本。默认情况下，
[`internal/benchmarking/boomer/agentsession/scripts/coding-session.yaml`](../../internal/benchmarking/boomer/agentsession/scripts/coding-session.yaml),
每一步有一个条目，命名代理正在执行的操作和资源操作
表演出来。要更改工作负载，请编辑它或添加同级文件并
使用 `--agentsession-script` 选择它（请参阅[编写
脚本](#writing-an-agent-session-script))。每个会话都是来自的演员
库存`glutton`模板；步骤是 glutton RPC 的序列：
|步骤|代理人是…… |沙盒效果|
|---|---|---|
| 01_读取任务 |阅读任务提示|填充 32Mi RAM（代理上下文）|
| 02_clone_repo | 02_clone_repo | `git clone` | 16Mi通过网络到达→磁盘； 0.5秒CPU |
| 03_探索树 |列出/grep 树 |磁盘读取（摘要）； 0.2秒CPU |
| 04_读取密钥文件 |在上下文中打开文件 |磁盘读取运回； 8Mi RAM 流失 |
| 05_安装_deps | `pip install` / `go mod download` | 32Mi通过网络→磁盘； 1.5s CPU ×2 |
| 06_first_build | 06_first_build |第一个完整版本 |填充64Mi RAM； 3sCPU×2； 24Mi盘写入|
| 07_运行单元测试 |运行测试套件（其中一个失败）|磁盘读取； 2.5s CPU ×2 |
| 08_关于失败的原因 |追踪 bug（LLM 时间长，8 秒思考）|唤醒后的完整 RAM 页面遍历
| 09_编辑_来源 |应用修复|通过网络进行64Ki补丁； 4Mi盘写入|
| 10_增量构建 |重建更改的包| 1.2sCPU×2； 8Mi盘写入|
| 11_重新运行_失败_测试 |重新运行失败的测试| 0.8s CPU |
| 12_write_new_tests | 12_write_new_tests |编写回归测试（6s 思考）|网络上128Ki； 2Mi盘写入|
| 13_运行新测试运行新测试|磁盘读取； 1s CPU |
| 14_full_test_suite | 14_full_test_suite |全套回归运行 | 4sCPU×2；磁盘读取； 8Mi RAM 流失 |
| 15_lint_格式 | lint + 格式传递 |磁盘读取； 0.9秒CPU |
| 16_重构 |多文件重构（8s 思考）| 512Ki 通过网络； 6Mi盘写入； 0.6秒CPU |
| 17_重建 |全面重建 | 32Mi RAM 搅动； 2sCPU×2； 16Mi盘写入|
| 18_final_test_suite | 18_final_test_suite |最终全套运行| 3.5s CPU ×2 |
| 19_package_artifact | 19_package_artifact |构建发布包|磁盘读取； 1sCPU； 24Mi盘写入|
| 20_提交和总结 |提交+总结| 256Ki磁盘写入； 24Mi运回；内存步行|
该脚本需要比默认 256Mi 更大的演员：它可以容纳约 96Mi
RAM 阵列 + rootfs 上约 110Mi 的文件，以及观察到的来宾峰值
分配器瞬变约为 320Mi (512Mi OOM)。部署工作负载
`--actor-memory 1Gi`。每个脚本都将该楼层声明为
`min_actor_memory`； Worker 读取 `glutton` 模板的内存限制
一开始并拒绝针对较小的演员运行剧本，因此规模太小
部署会严重失败，而不是显示为 OOM 不稳定的步骤。
```sh
./benchmarking/deploy_locust.sh --deploy --sandbox-class gvisor --actor-memory 1Gi
./benchmarking/locust/deploy.sh --deploy --user-class agentsession
```

#### 代理会话配置旋钮
* `--agentsession-script` — 要运行的内置脚本变体，按文件名
 在 `internal/benchmarking/boomer/agentsession/scripts/` 下（默认
 `coding-session`）。会话开始时已解决，因此需要进行更改
 对下一个群体之后开始的会话的影响；会议已经
 运行完成他们开始的脚本。
* `--agentsession-script-file` — 婴儿潮一代工人的脚本路径
 YAML 来运行而不是内置变体；战胜
 `--agentsession-script`。通常为您设置
 `locust/deploy.sh --agentsession-script FILE`（下）。
* `--agentsession-think-scale` — 每个思维差距的乘数； 0.5 使得
 舰队是健谈的两倍，4.0 模型推理速度慢（默认 1.0）。每个
 间隙会产生 ±20% 的抖动，因此会话不会同步移动。
* `--resume-mode implicit|explicit` — 隐式（默认）让停放
 第一个请求唤醒演员；在流量之前显式发出 ResumeActor。
* `--lifecycle-mode sync|async|none` — 同步挂起（`sync`，
 返回前上传快照），异步挂起（`async`，
 默认，在后台上传快照），或 `none` 以保留演员
 在步骤之间驻留在内存中而不休眠。常驻会议
 一旦它的 actor 发球，就在步骤 1 的思考间隙之前运行步骤 1。
* `--agentsession-snapshot-steps` — 之后以逗号分隔的基于 1 的步骤编号
 Actor 处于休眠状态（例如，`3,10,20,30,40,50,61`）；之间
 演员保持驻留的所有其他步骤。
* `--agentsession-phase-in` — 会话开始的秒数分布：
 每个用户在创建其参与者之前都会等待一个统一的随机份额
 （默认 0，每个会话立即启动）。蝗虫的坡道分散了舰队
 几秒钟内，每个会话都从步骤 1 开始，因此如果没有它
 会议一起完成后面的每个步骤；停留时间长于的步骤
 然后，坡道会立即向每个工人请求比其现有的更多的槽位。套装
 它对一些人来说是密度运行的差距。
* `--agentsession-resume-retry-budget` — 秒一步不断重试
 唤醒舰队没有空间（ResumeActor `ResourceExhausted` 或
 `Unavailable`，路由器 503/504/429) 在给予之前有 50ms 至 1s 的退避
 直到下一个思考间隙为止的步骤（默认 60；`0` 给出唤醒
 尝试）。每一次尝试都是它自己的
 `ResumeActor`或`WakeFirstTouch`样品；整个等待落在
 `TimeToWake`。
* `--agentsession-awake` — 大于 0 时的翻转模式（默认 0，关闭）。每个
 会话通过创建其参与者、运行步骤 1 并停放它来注册。注册空闲 1 分钟后，worker 唤醒这么多会话
 然后在 `--target-rps` 交换处将空闲的唤醒会话与暂停的会话进行交换
 每秒，均匀间隔（每个工人；跟踪
 `agentsession_turnover_sessions`）。每一次醒来
 会话立即运行下一步（忽略脚本的思考时间）。 
需要固定的用户数量，并且主站的停止会结束营业额
 该工作进程直到重新启动。参见
 [分析营业额运行](#analyzing-a-turnover-run) 查看其结果。
#### 分析营业额运行
周转运行会在交换之前注册其整个机队，因此 `stats.csv` 和
`stats.jsonl` 的整个运行行会将配准混合到
营业额。三件事使它们与众不同：
* 每个会话在注册时进行的公园记录为
 `SuspendActor_Register`（异步模式下为`SuspendActorAsync_Register`），所以
 `SuspendActor` 和 `SuspendActorAsync` 行仅保存营业额
 公园。
* 跑步者在婴儿潮一代的日志行中找到填充的末尾
 `agentsession: turnover fill done` 并添加 `turnover_<name>` 行
 每个请求 `stats.jsonl` ([`locust/turnover_window.py`](../../benchmarking/locust/turnover_window.py))。 
每个都保存请求的 `request_count`、`failure_count`、`requests_per_s`
 和 `failures_per_s` 从那里到运行结束（`window_start`，
 `window_end`)，从 `stats_history.csv` 读取。这些是
 整个运行的行。从 `requests_per_s` 读取掉期利率
 `turnover_TimeToWake` 对阵 `--target-rps`。
* 服务器遥测的稳态窗口在同一点开始，因此
 内存、PSI 和快照数据仅涵盖营业额。
填充的尾迹停留在 `TimeToWake` 和 `WakeFirstTouch` 行（并且
`ResumeActor` 处于显式恢复模式）：有 `--agentsession-awake`
他们，一次最多 8 个。
#### 编写代理会话脚本
脚本是带有内存层的命名步骤列表：
```yaml
name: coding-session
min_actor_memory: 1Gi
steps:
  - name: 01_read_task
    agent: Boots, reads the task prompt, loads its context window
    think: 2s
    ops:
      - fill_ram: {key: agent_context, size: 32Mi}
      - ping: {}
  - name: 02_clone_repo
    agent: git clone of the target repository
    think: 3s
    ops:
      - ingest: {key: repo_tarball, size: 16Mi}
      - burn_cpu: {millis: 500, parallel: 1}
```

`think` 是步骤之前的暂停间隙（Go 持续时间，按比例缩放
`--agentsession-think-scale`); `name` 键控 `Step_<name>` 统计数据行。
大小是 Kubernetes 数量。每个操作都是一个 gluton RPC：
|欧普|论点|沙盒效果|
|---|---|---|
| `ingest` | `key`、`size` |字节从驱动程序穿过网络并进入文件：下载|
| `burn_cpu` | `millis`、`parallel`（默认 1）|为挂钟的 `millis` 旋转 `parallel` goroutine |
| `write_disk` | `key`、`size` |将本地生成的字节写入文件 |
| `read_disk_digest` | `key` |读取并散列文件；没有任何东西返回|
| `read_disk_data` | `key` |读取文件并返回其字节：磁盘读取加上出口|
| `fill_ram` | `key`、`size` |分配常驻 RAM 数组 |
| `churn_ram` | `key`、`size` |重新随机化数组的一部分，弄脏页面 |
| `walk_ram` | `key` |每页触及一个字节：恢复后的请求分页成本 |
| `ping` |无 |通过路由器的最小往返行程|
| `dwell` | `millis` |无请求：参与者保持驻留和空闲状态，就像网关在模型往返或打字间隙期间所做的那样 |
加载是严格的：未知的操作类型或字段，参数类型不
采取，读取一个没有写入的文件，遍历一个没有填充的数组，一个
重复的步骤名称，或声明的 RAM 下方的 `min_actor_memory` 加
在创建任何参与者之前，磁盘全部失败。内置变体由以下方式检查
`TestEmbeddedScriptsAreValid`，因此损坏的文件无法合并。
#### 内置脚本变体
`coding-session`（默认）是执行一项任务的编码代理：20 个步骤
构建、测试和编辑工作，每个工作之前都有几秒钟的 LLM 思考
暂停使用；每圈沙箱工作大约 40 CPU 秒。
`personal-assistant` is an always-on assistant of the OpenClaw or Hermes
Agent kind: one lap is one day in real time, with about 30 user messages
in 7 clusters, a heartbeat turn every 30 minutes while the user is awake,
hourly system-event crons, a morning briefing, model-catalog refreshes,
one context compaction and a nightly memory sweep (61 wakes, about 65
CPU-seconds and 150 MiB written per lap, a 640Mi resident heap that grows
至约 960Mi）。 Each turn reads its session store, ships a 50 to 110 KiB
context out through the router, dwells for the model round trip, and
附加到其存储中，其大小根据 OpenClaw 的 strace 配置文件确定；的
脚本的标题注释列出了数字。它认为差距才是真正的
空闲间隙，因此使用分数思考尺度来运行它：
`--agentsession-script personal-assistant --agentsession-think-scale 0.02`
一天玩30分钟左右。因为每一次心跳和 cron 都是一个
唤醒后，该脚本还显示了永远在线的代理对系统的成本
suspends it between events: an internal timer cannot fire in a suspended
sandbox, so each of those turns needs an external wake.
`personal-assistant-light` 是 RAM 阵列缩放的同一天
降至 28Mi，其他一切不变（文件、读取、CPU、驻留和
61 次唤醒），适用于需要始终开启的唤醒模式且具有较小的唤醒模式的运行
内存映像：在 gVisor 和 microVM 下每次暂停大约 40 到 95 MB
在脚本写入任何内容之前大约 100 MB 的来宾，受
演员的记忆极限。它适合 256Mi 的演员。用同样的方法运行它
分数思考量表。
要运行您自己的脚本而不重建任何内容，请将其交给
蝗虫部署：
```sh
./benchmarking/locust/deploy.sh --deploy --user-class agentsession --agentsession-script ./my-session.yaml
```

该脚本首先在本地验证文件（同样检查worker
通过 `boomer-worker --check-agentsession-script` 运行），将其上传为
`agentsession-script` ConfigMap，将其安装到婴儿潮一代工人中
`/etc/agentsession/script.yaml`，又分了大师的
`--agentsession-script-file` 默认位于该路径。工人记录装载情况
脚本的名称、步骤计数以及第一次迭代时声明的预算。
要返回到内置变体，请在不带该标志的情况下重新部署。
#### 代理会话报告指标
* `WakeFirstTouch`：在每个步骤的操作之前发送的专用 ping 的延迟 —
 在隐式模式下，ping 是触发停放唤醒的原因，因此这一行
 **是**用户可见的唤醒延迟，不受步骤自身工作的影响。
* `TimeToWake`：一个停放的演员的整个苏醒，从第一个开始
 `ResumeActor` 尝试（在隐式模式下，第一次唤醒 ping）到 ping
 发现演员正在服务，包括每次重试，而舰队没有
 房间。在隐式模式下，第一次尝试唤醒是 `WakeFirstTouch` 样本；
 在显式模式下，它是 `WakeFirstTouch` 加 `ResumeActor`。失败的行是
 失败的唤醒：之后放弃的一步
 `--agentsession-resume-retry-budget`，或者立即失败的一个
 非容量错误的错误，例如 Actor 或路由器崩溃
 404 或 500。
* `Step_<name>`（例如 `Step_06_first_build`）：该步骤操作的挂起时间，
 认为差距已排除。
* `SuspendActor` / `ResumeActor` / `CreateActor` / `DeleteActor`：控制平面
 生命周期延迟。
### 生成基准
Spawn 基准创建一批 Actor 一次并测量每个 Actor 的时长
actor从创建到第一次回复ping需要多长时间，整个过程需要多长时间
批次需要。 `tests.yaml` 将其作为 `spawn_smoke_10_actors` 运行
`shapes/spawn_shape.py`，持有一个用户并结束运行一次
记录 `TimeToAllReady`。
每个婴儿潮进程都会创建一批；同一进程中的额外用户会执行以下操作
什么也没有。 Actor 被命名为 `spawn-<run-id>-<n>`，并在婴儿潮一代退出时被删除。
#### 生成配置旋钮
* `--total-actors`：批次中的Actor（默认`100`）。
* `--spawn-concurrency`：同时创建的 Actor（默认 `1`）。
* `--actor-deadline`：每个参与者的超时（以秒为单位），涵盖创建、恢复和
 首先 ping（默认 `120`）。
Web UI 显示相同的字段； `0` 保持婴儿潮一代工人的价值。
#### 生成报告指标
* `CreateActor`、`ResumeActor`、`GluttonPing`：每次调用的延迟。
* `ActorTimeToReady`：每个演员，从第一次尝试 `CreateActor` 到其
 首次 ping 成功。
* `TimeToReady_<k>pct` (`k` = 10, 20, … 100)：从批量开始直到 `k`%
 这批货已经准备好了。
* `TimeToAllReady`：从批次开始到最后一个准备好的演员应答。 
失败的 Actor 会显示为 `ActorTimeToReady` 失败。
* `CrashCount`：恢复期间崩溃的 Actor。
`trial_summary` 中的 `actors_per_*` 比率对于此测试来说是错误的：它们
计算用户 × `--actors-per-user`，而不是 `--total-actors`。
### 恢复暂停基准
ResumePaused 基准测试驱动 ate-api-server 的冷恢复路径
率。这里的冷简历是暂停演员的 ResumeActor：ateapi 取
actor 租赁，绑定一个worker，并从它的快照中恢复actor。一个
正在运行的 Actor 的 ResumeActor 不会执行这些操作。每个用户拥有一名演员
来自 `glutton` 模板。在第一次迭代中，用户创建演员
并通过简历和暂停让一切变得冷淡；以后的每次迭代都会恢复
演员又暂停了，所以每份测算的简历都是冷的。
预热在添加用户的步骤中运行，无节奏，并进行记录
以自己的名义。
它不会向参与者本身发送请求，因此它在虚假数据上运行
plane，它测量冷简历的成本 ate-api-server 和 Postgres
无需路由器或恢复方式。恢复时暂停运行
率，因此它找到的容量是恢复和挂起周期之一，而不是恢复周期
独自一人。
Actor 被命名为 `rp-<uuid>`，并在婴儿潮一代退出时被删除。如果空间
无法确保，婴儿潮一代在启动时退出。一个无法温暖的演员是
已删除，并且其用户在下一次迭代中创建另一个。当台阶降低时
用户数量，被停止用户的参与者保持暂停状态，未使用，直到
婴儿潮一代退出。
要从工作站在 `automation/tests.yaml` 中运行冷恢复测试，
请参阅 [automation/ateapi-cold-resume.md](../../benchmarking/automation/ateapi-cold-resume.md)。
#### 恢复暂停配置旋钮
* `--target-rps`：每秒寒冷恢复，整个婴儿潮一代进程的速度为
 （默认 `0`，无节奏）。以 `@target_rps` 结尾的 `--ladder` 步骤，如
 `200:3m@1000`，在步骤开始时更改它。使用户保持在或高于
 速率乘以一份恢复的 p99 加一份暂停（以秒为单位），否则步骤会下降
 达不到它的速度。
* `--burst-size`：一次释放多达这么多用户的冷简历
 `burst_size / target_rps` 秒的间隔，而不是间隔一秒
 一个（默认`0`，节奏平稳）。正值需要 `--target-rps > 0`
 在命令行和每个 `--ladder` 步骤中。以`p99`为一份简历
 加上一秒暂停，使用户保持在 `burst_size` 次或以上
 `floor(p99 / interval) + 1` 或 `resume_rps` 低于 `target_rps`。 
当用户等于 `burst_size` 时，这使 `interval` 保持高于 `p99`。
Web UI 显示相同的字段。
修剪每个梯级的起点。利率变化将影响到婴儿潮一代
在 10 秒内轮询主服务器，并且添加用户的步骤携带他们的
热身，直到它们都以产卵速度加入。
#### 恢复暂停的报告指标
* `ResumeActorCold`：每个测量的简历的延迟。一份找到自己的简历
 已经运行的演员失败了，因为没有发生冷恢复。
* `SuspendActorAsync`：制作 actor 的异步 SuspendActor 的延迟
 又冷了。
* `SuspendActorAsyncRecovery`：循环失败后，异步 SuspendActor
 让演员对下一部感到冷淡。它是在服务器上加载的，所以它是
 已录制，但 `SuspendActorAsync` 除外。恢复暂停发现
 已经被停职的演员算作成功。
* `CreateActor`、`ResumeActorWarmup`、`SuspendActorAsyncWarmup`：用户的
 在添加用户的步骤中对其 Actor 进行预热。
#### 分析恢复暂停的阶梯运行
`stats.csv` 和 `stats.jsonl` 的其他行覆盖了整个运行，因此它们
融合梯子的每一步。跑完一段梯子后，跑步者添加了一个
每步 `stats.jsonl` 行，带有 `metric` `ladder_step_001`，
`ladder_step_002` 等 ([`locust/ladder_steps.py`](../../benchmarking/locust/ladder_steps.py))。
它从运行日志中读取每个步骤的开始和结束并查询
在步骤的稳定窗口上对 Prometheus 进行基准测试，从 30 秒后开始
步骤开始到结束前 5 秒（`window_start` 和 `window_end`）。一行
保存冷恢复和暂停率、操作失败率
(`failures_<name>`)、客户端和服务器延迟、CPU 和内存
ate-api-server，Postgres 和 fake-atelet，以及 Postgres 的连接，
提交并等待。
跑步者记录并跳过日志中没有结束的步骤以及太短的步骤
修剪后留下一个窗口。失败的查询根本不添加任何步骤行
而不是有间隙的梯子，并保留运行的其他结果
是。对照其 `target_rps` 读取步骤的数字：其下方有 `resume_rps`
表示该步长未达到其速率。
要从运行结果中提取步骤行：
```bash
RUN=<dest>/runs/<test>/run_date=<YYYY-MM-DD>/run_ts=<ts>/run_tag=<commit>
gcloud storage cat "$RUN/stats.jsonl" | grep '"metric": "ladder_step_'
```

`<dest>` 是 Orchestrator 的 `--dest`，其日志具有完整的 `RUN` 路径
在每条 `Uploaded ... -> gs://...` 线上。
### 隔离模式
真正的冷恢复受到节点恢复能力的限制，这隐藏了
ate-api-server 和 Postgres 的限制。隔离模式通过以下方式取出节点
安装带有假数据平面的基板：
```bash
go run ./cmd/ate-setup deploy ate-system --fake-data-plane
./benchmarking/workloads/deploy.sh --deploy --worker-count 200 \
  --fake-atelet-env FAKE_ATELET_DELAY=500ms
```

`deploy.sh` 部署了通常的 WorkerPool，但安装时使用了两个
来自 `cmd/benchmarking/isolate/` 的假货而不是工作 Pod：
* `fake-workersync` 代表 ate-controller 的 WorkerPool 控制器
 工人同步器。它用假工人来尊重每个池的 `spec.replicas`，没有
 由 pod 支持，在运行 fake-atelet 的节点上循环，并扩展它们
 与池一起上下移动，在删除 Worker 之前将其耗尽。每个工人
 报告真正的工作人员会做什么：池中的 cpu 和内存
 `template.resources.limits`，或者节点的可分配没有 1，以及 1000
 actor，ateworker 的默认值，除非池的 `ate.dev/fake-max-actors`
 注释另有说明。它写入池的状态，所以
 `kubectl get workerpool` 和 `kubectl scale workerpool` 工作。一个节点保留
 `--node-grace` 的 Workers，默认情况下为五分钟，之后
 fake-atelet pod 会消失，因此 DaemonSet 部署不会移动它们；过去那
 他们移动到仍然运行 fake-atelet 的节点。
* `fake-atelet` 在每个节点atelet 上的DaemonSet 中占据atelet 的位置
 会继续运行，并回答每个
 在 `--delay` 之后成功调用生命周期，无需运行或
 节省任何工作量。它为每个快照写入一个占位符对象，因为
 ate-api-server 拒绝标记空的。就像ateworker一样，它铸造了演员的
 每次运行和恢复时都会从 ate-api-server 获取证书
 出口网关，默认安装；薄荷是 ate-api-server 的
 时间，因此它增加了 `--delay`（数据平面的呼叫份额）。 
它还转发 fake-workersync 的容量报告，就像 atelet 转发 ateworker 的一样：
 ate-api-server 仅接受来自 Worker 节点上的 atelet 的报告。 
中继仅承认 fake-workersync 的 pod 身份。假小团体记得
 每个 Worker 在每次运行中注册并报告的纪元
 恢复，就像工作进程一样； ate-api-server 提交一个已恢复的 Actor
 仅在其 Worker 当前纪元下。它只将时代保留在记忆中，
 fake-workersync 会注册一个 Worker 一次，因此会重新启动一个 fake-atelet
 例如，在 DaemonSet 部署中，其 Workers 注册后失败
 那些无法工作的工人的每一份简历，直到他们被替换为止，
 例如通过重新部署基准。
该安装还将 ate-controller 扩展到零，其工作同步器将
删除假工人。它的其他控制器随之停止：没有 NetworkPolicy
是为 WorkerPool 制作的，并且出口 MITM 信任捆绑不是派生的。
假演员两者都不需要。 fake-atelet 采用atelet的存储设置
objectstore-plugin sidecar，它的写入会被接管，所以它的快照
占位符转到安装点所在的存储。安装
拒绝其 WorkerPools 仍有工作 Pod 的集群，这将
比 ate-controller 更长寿。正常的`ate-setup deploy ate-system`
将真实的数据平面放回原处，`delete ate-system` 删除假数据平面
不管怎样。切勿在
为真实参与者提供服务的集群：放置在假 Workers 上的参与者不存在。
安装者只选择假数据平面；基准测试对其进行调整。
fake-atelet 从 `FAKE_ATELET_<FLAG>` 变量中读取每个调整标志
可选的 `fake-atelet-tuning` ConfigMap，无需安装即可创建或重置：
`FAKE_ATELET_DELAY` 设置 `--delay`，`FAKE_ATELET_DELAY_RESTORE` 覆盖它
仅用于恢复，并且 `FAKE_ATELET_MINT_ACTOR_CERTIFICATE=false` 跳过
证书铸币厂。 `deploy.sh --fake-atelet-env NAME=VALUE`，可重复，写入
该 ConfigMap 精确到给定的条目，并在出现时重新启动 fake-atelet
在应用 WorkerPool 之前进行更改。
路由器后面没有任何响应，因此该模式仅适合以下用户类别：
不向参与者发送请求，例如 `ate_api.py`，它创建、获取、
恢复和暂停演员。每个婴儿潮一代用户类别都通过 ping 其参与者
路由器。在 `tests.yaml` 中，`isolate` 块选择模式，其
键变为 `deploy.sh --fake-atelet-env` 条目：`delay` 集
`FAKE_ATELET_DELAY`等。
### 查看痕迹
您必须为集群启用 otel 跟踪才能查看跟踪。
您可以通过查看 Locust UI 中的 `logs` 选项卡来查找跟踪 ID
## 大规模运行
密集运行会满足演示路径永远无法达到的限制。迄今为止见过的人，以及
运行前要设置什么：
* **从集群外部访问 API 和路由器。** Locust
 本文档中的婴儿潮一代工人在集群中运行并到达
 直接服务。外部的负载生成器不得通过
 `kubectl port-forward`：正向在负载下复位并采取每个
 飞行中继续并暂停。暴露 `svc/api` 和
 `svc/atenet-router` 通过 NodePort 或 LoadBalancer 服务代替。 
本文档中的端口转发仅适用于 UI。
* **PostgreSQL 连接槽位。** 每个ateapi 副本开放至
 其读/写池中的 `pool_max_conns` 连接数加上其所有者的 5 个连接数
 和观看池。未设置时，pgx 根据节点的 CPU 计数（在
 至少4），不是容器的限制，所以在一个大节点上一个副本可以
 取 PostgreSQL 默认 `max_connections` 100 的大部分。将其设置为
 `--ateapi-postgres-pool-max-conns` 的 ate-setup 和 keep
 `replicas x (pool max + 5)` 位于 `max_connections` 之下，`psql` 有松弛
 和迁移（参见
 [连接尺寸](../dev/cloud-sql-scaling-guide.md#connection-sizing-for-a-target-throughput))。 
要引发 `max_connections`，请将 `-c` 参数添加到 StatefulSet
 `manifests/ate-install/postgres/postgres.yaml`，或安装
 `--cluster-size size10`，设置 300 并将池固定在 64 但大小
 PostgreSQL 用于专用节点。当插槽用完时，请求失败并显示
 `INTERNAL` 和 `remaining connection slots are reserved`。
* **PostgreSQL 探针。** 在负载下，探针会错过默认的 1 秒
 超时。活性探针 (`pg_isready`) 重启三次失败
 Postgres 中运行；就绪探针 (`nc`) 失败三次导致吊舱掉落
 从服务中，ateapi 会在不重新启动的情况下失去连接。给予
 `timeoutSeconds: 5` 和 `failureThreshold: 6`，并给出 postgres
 容器 CPU 和内存请求大小适合运行：在饱和节点上
 请求是它的CPU份额，而饥饿的postgres就是错过的
 探针。
* **停车预算。** `--parked-request-budget`（默认 `5s`）必须覆盖
 负载下的暂停和恢复周期，数十秒，乘以
 超额认购（每个工作槽位的现场演员）； 2x 就是几分钟。手表
 `atenet.router.parking.wait.duration{outcome="budget_exhausted"}`。参见
 [文档/概念/request-parking.md](../concepts/request-parking.md)。
* **同步突发。** 步调一致的客户端每次发送一个请求
 演员在同一时刻。上面 ext_proc 断路器 Envoy 的回答
 `503 ... reset reason: overflow` 和路由器永远看不到它。抖动客户，或尺寸 `--extproc-max-requests`。
* **内核邻居表。** 每个沙箱都有一个链接本地地址，并且
 `net.ipv4.neigh.default.gc_thresh3` 跨网络命名空间是全局的。 
每个主机有大约一千个沙箱以上，提高阈值
 （`gc_thresh1/2/3` = 4096/16384/32768）。症状是主机闲置
 `connection timed out` 到其沙箱和 `arp_cache：邻居表
 溢出！` in `dmesg`。
* **在满负载下恢复。** 节点的恢复吞吐量随着其
 沙箱会烧毁 CPU，而饱和节点上的恢复波会使
 唤醒探测超时：actor 崩溃。基板不转向
 从繁忙的节点恢复，因此保留 CPU 空间：更少的驻留节点
 每个节点的沙箱数，以及按恢复速度调整的准入（每秒创建数）
 率。
* **kubelet。** 每个节点数百个沙箱耗尽了它的心跳；之后
 300 秒的容忍度，污点管理器驱逐节点上的每个 Pod。 
在继续之前为其预留 CPU（`systemReserved`、`kubeReserved`）
 每个节点有数百个沙箱，观察节点 `Ready`。
除了 Locust 统计数据外，请观看 `ate.actor.crashes`（崩溃是一个发现，
不是噪音），`atenet.router.parking.*`，atelet 恢复和检查点 p99，
`pg_stat_activity` 与 `max_connections`、节点条件和 `dmesg`
OOM 和邻居表行。 ateapi 在 INFO 及其容器中记录每个 RPC
日志以 10 MiB 旋转，因此从收集器读取生命周期事件而不是
来自`kubectl logs`。
## 基准输出文件
运行会将以下内容写入 `--dest`。每次运行都会产生新鲜的；没有一个
它们被签入存储库。
* `status.json`: `locust_exit_code` and `stats_generated`. Deliberately just
  those two keys, because it is what CI orchestration reads to decide whether a
  trial ran at all.
* `stats.csv`, `stats_history.csv`, `failures.csv`, `exceptions.csv`: Locust's
  own CSV output. `stats_history.csv` has a row per operation every second as
  well as the `Aggregated` row, so each operation's latency can be charted
  over the run; filter to `Aggregated` for run-wide numbers.
* `logs.txt`, `traces.txt`: the runner log, and the trace IDs seen during the run.
* `stats.jsonl`: one JSON object per line, one per metric. Every row carries
  the same five keys: `timestamp`, `tag`, `test_name`, `metric`, and a flat
  `measurements` map holding that metric's numbers. The `phase_*` rows and
  the `phase_breakdown_summary` row are the suspend/resume phase percentiles
  read from the node logs (see
  [analysis/README.md](../../benchmarking/analysis/README.md#automated-runs)).
* `server_summary.json`: server-side telemetry harvested from Prometheus,
  including the per-sample bin-packing timeseries.

### 密度边界
启用集群发现后，`stats.jsonl` 获得 `trial_summary` 行
描述参与者在硬件上的封装程度。它的`measurements`
地图并排保存原始事实和派生数字。
* `machine_type`、`node_count`、`allocatable_cores`、`allocatable_ram_gb`
 (GiB)，`worker_pod_count`：在任何算术之前测量的事实。 
容量涵盖了工作单元运行的节点，而不是
 整个集群，因此不计算单独的基础设施池。他们是
 记录下来，以便以后可以重新导出以下比率，或重新计算
 不同的分母。
* `kubernetes_version`：工作节点的 Kubernetes 版本（kubelet 版本）。
* `worker_actor_capacity`、`worker_memory_limit_gb` (GiB)：各自的容量
 工作 Pod 声明其 ateworker `--max-actors`（未设置时为 1000）及其
 容器内存限制（未设置时为 null，因为节点会限制它）。 
`sandbox_class`：`gvisor` 或 `microvm`，来自工作人员映像。混合池
 给出每个的排序逗号连接列表。跳过不可读的值
 不影响其他人，并且登录一次。
* `multi_actor_worker`：当 `actors_per_pod_p50` 大于 1 时，`true`。
* `run_start`、`run_end`：Unix 秒将运行括起来，用于查找其
 删除集群后的服务器端指标。
* `metadata_<key>`：自由格式 `--metadata '<json>'` 对象的每个键一个，
 对于只有调用者才知道的事实。非字符串值存储为 JSON，并且
 跳过空值。编排器通过`cluster_name`，
 来自目标集群的 `cluster_location` 和 `project_id`，以及
 `BENCHMARK_METADATA` 环境变量（JSON 对象）和
 测试自己的 `--metadata` 标志，其键在冲突时获胜。
* `actors_per_node`、`actors_per_vcpu`、`actors_per_gb_ram`：演员最多
 Locust 报告正在运行，超出了匹配容量。仅 `-u` 标志
 当没有读取任何样本时，就介入。
* `actors_per_pod_p50`、`actors_per_pod_p90`、`actors_per_pod_p99`：每个演员
 运行中的工人吊舱。报告为分布而不是一个
 平均值，并且它也跨越斜坡上升，因为自定义负载形状没有
 单用户呼叫稳定。
* `aggregate_failure_ratio`：运行请求失败。
* `<operation>_failure_ratio`：每次操作Locust时的比例相同
 报告，因此每个测试都有自己的名称。操作名称是
 小写并带有下划线，因此 `DurDirWrite` 变为
 `dur_dir_write_failure_ratio`。当测试没有密钥时，密钥不存在
 row，当该行没有运行请求时为 null。
六个 `actors_per_*` 比率基于三个假设。之前读过它们
比较运行中的数字：
* **Actor 是派生的，不是计数的。** Locust 只看到虚拟用户，所以
 分子是峰值用户数乘以`--actors-per-user`。无服务器端
 仪表计数常驻演员：`ate.actor.stats.sampled_actors` 丢弃任何
 Actor 没有实时资源测量，因此暂停的演员会掉下来。它
 在`server_summary.json`中被记录为`active_actors`，一个正在运行的演员
 计数而不是常驻计数。
* **运行后读取一次分母。** 自动缩放的集群
 中期运行是根据其最终尺寸进行测量的，因此该比率将来自一个的峰值配对
 具有来自另一个人的能力的时刻。这同样适用于每个工人和
 上述节点事实，包括 `kubernetes_version` 和工作人员容量，以及
 对于 `multi_actor_worker` 也是如此，它是从 `actors_per_pod` 派生出来的。
* **峰值假设每个参与者同时都处于活动状态。** 创建的工作负载
 并删除演员，因为它永远不会同时保留所有演员，所以它
 实际密度低于报道的密度。
### 服务器地面实况
通过可访问的 Prometheus，`server_summary.json` 记录服务器的内容
实际上是这样做的，与负载生成器报告的内容无关。
* `cluster_packing`：持有至少一名演员的工人（`partial` 或
 `at_capacity`）超过每个样本的池大小（所有样本的总和）
 `ate_workerpool_workers` 状态），作为百分位数 `summary` 加上
 每个样本 `timeseries` 是根据它计算出来的。
* `node_psi.cpu_stall_pct`、`mem_stall_pct`、`io_stall_pct`：内核压力
 托管工作 Pod 的节点上的停顿百分比，每个节点的
 汇集样本。 `node_psi.nodes` 是看到的节点数量。
* `pod_psi.cpu_stall_pct`、`mem_stall_pct`、`io_stall_pct`：各相同
 Worker pod 的 cgroup 切片，还包含其 gVisor 沙箱，每个
 汇集了 pod 的样本。 `pod_psi.pods` 是看到的 Pod 数量。
* `snapshots.size_p50_mb` 到 `size_p99_mb`：演员内存图像大小。
* `snapshots.size_avg_mb`：平均内存图像大小。
* `snapshots.restore_p50_s` 至 `restore_p99_s`、`restore_mean_s` 以及
 `checkpoint_*` 相同：atelet 需要多长时间才能恢复或暂停
 演员（`ate_actor_{restore,checkpoint}_duration`、`total`相）。每个
 快照类型很重要，如大小：演员自己的快照和
 模板的第一次从它的黄金快照开始。桶达到 60 年代，所以
 较慢的操作读取为 60 秒。
* `snapshots.checkpoints_in_window`、`checkpoints_cumulative`：检查点
 稳态窗口上的音量以及自 atelet 开始以来的音量。
* `snapshots.checkpoint_mb_s`：检查点每秒写入的字节数，
 不是挂钟的每秒。
* `active_actors`：运行演员（`ate_actor_stats_sampled_actors`），作为
 集群范围内计数的百分位 `summary`、看到的 `atelets` 以及
 `timeseries` 在整个运行过程中每 10 秒一次（包括加速）。每个点都有
 集群范围内的计数和托管参与者的 `active_atelets`。作为
 上述假设，该仪表在没有实时测量的情况下丢弃了演员，
 因此，当演员被暂停时，被暂停的人会掉下来，计数也会下降。 
当节点没有正在运行的 Actor 时，atelet 会停止导出，因此一步步
 如果至少报告了 1 个 atelet，则缺少一个算作 0。 
没有报告被跳过，而不是 0，因为失败的抓取看起来是一样的；这个
 大多数情况下都是 1 用户运行。如果该指标在运行期间从未出现，则每个
 字段为 `null`。 `atelets` 计算运行中看到的 atelet 进程，而不是
 节点：收集器将退出的atelet的最后一个值保留大约5
 分钟，因此重新启动可以短暂计数两次，而 atelet 则将两者都刮掉了
 直接计数和通过收集器计数两次。
* `working_set.node`、`worker`、`atelet`：内存工作集（以 GiB 为单位）  cAdvisor on the nodes hosting a worker pod, per worker pod (every actor on it
  included), and per atelet on those nodes. Each has a percentile `summary`
  (plus `max`) over the steady-state window, `count` of series seen in it, and
  a `timeseries` every 10s over the whole run with the sum (`total_gb`) and
  largest (`max_gb`). A spike shorter than 10s can be missed.
* `working_set.actor`, `per_actor`: the same shape for the actors' own working
  set as the atelet reports it (`ate_actor_stats_memory_working_set_bytes`),
  per atelet with every template summed, and the average per measured actor
  (`ate_actor_stats_sampled_actors`) on each atelet; `count` is atelet
  processes, keyed like `active_actors`. As `per_actor` is an average per
  atelet, its `max` is the highest atelet average, not the largest actor, and
  its `total_gb` has no meaning. A gVisor actor is read from its sandbox cgroup
  on the host, a microVM actor from inside the guest. As with `active_actors`,
  suspended actors fall out, but through the telemetry-meter a series that
  stops being exported keeps its last value for up to 5m. Missing samples are
  skipped, not counted as 0. The atelet samples every
  `--actor-stats-poll-interval` (default 1m), so these move in steps of a
  minute or more. `actor` matches one worker pod's actors only when the node
  runs one worker pod.
* `oom_events.node`, `pod`: OOM kills over the run, from cAdvisor's
  `container_oom_events_total`. `node` counts only global OOMs. `pod` counts
  kills inside a worker pod (actor sandboxes and the worker container) and is
  best effort: a non-zero value is real, but a kill whose cgroup is gone before
  the scrape is missed. A node-allocatable OOM (`oom_memcg=/kubepods.slice`)
  isn't global, so it isn't in `node`, and `pod` usually misses it; the kubelet
  evictions that often come with it show in `evicted`. OOMs inside a microVM
  guest are invisible and show up as task failures. Memory PSI (`node_psi` /
  `pod_psi`) is the early warning.
* `oom_events.worker_restarts`, `worker_oomkilled_pods`, `evicted`,
  `worker_pods_lost`: from the Kubernetes API, read before and after the run.
  Restarts on a pod deleted during the run are lost. `worker_oomkilled_pods`
  counts pods whose last restart was `OOMKilled`, not kills; a group kill of
  the whole worker (`memory.oom.group=1`) shows here. `evicted` is kubelet
  eviction under node pressure (usually memory), not a kernel OOM kill. It also
  counts replacement pods the kubelet refused to start while the node was under
压力，因为他们得到了同样的`Evicted`理由。来自`Evicted`
 事件持续约 1 小时，因此运行时间超过该时间可能会被低估。 
`worker_pods_lost` 是由于任何原因（驱逐、
 缩小规模、回收），而不是 OOM 计数；在其中创建和删除的 Pod
 跑步不计算在内。节点 OOM 也可以显示为工作线程 `OOMKilled`
 重新启动，因此永远不要添加字段。当 Kubernetes 读取某个字段时，其值为 `null`
 失败了，全部用`--no-cluster-facts`。
每个分布都会在稳态窗口上报告 p50、p90、p95 和 p99。
稳态窗口从第一个 Locust 样本运行到最后一个 Locust 样本，比例为 90% 或
更多的运行峰值用户数，因此忽略了启动和拆卸。下
阶梯负载形状，它仅覆盖顶部台阶。在营业额中运行它
相反，当填充结束时开始（参见
[分析营业额运行](#analyzing-a-turnover-run))。
计数、均值和 `checkpoint_mb_s` 来自直方图总和的增长
并计算整个窗口的大小、恢复和检查点百分位数
被插入到它的存储桶内。 PSI 是一分钟滚动平均读数
每 10 秒一次。
The atelet exports before Prometheus scrapes it, so the harvest waits
`--atelet-lag-s` seconds (default 70, enough for the OTel SDK's 60s default
export and a 10s scrape) and reads the snapshot, `active_actors` and actor
working set windows half that late, stamping `active_actors` and actor
working set points back by the same amount. The window ends at the last
full-load sample, so teardown suspends are left out.

`metadata.start_ts` and `end_ts` bound the whole run, which the packing,
`active_actors` and `working_set` timeseries cover. `steady_start_ts` and
`steady_end_ts` bound the steady-state window. A flat subset of the numbers
also goes into a `server_summary` row in `stats.jsonl`.

Neither the Kubernetes API nor Prometheus is required. If either is unreachable,
or discovery was skipped, the affected fields are written as `null` and the run
still succeeds. A `null` means the value was not measured. It never means zero.

## Suspend/resume phase breakdown

`SuspendActor` 和 `ResumeActor` 延迟可归因于阶段
它们内部（对象存储传输、虚拟机管理程序快照/恢复、rootfs
程序集，...）来自结构化日志记录atelet和ateworker-microvm
发射。 `analysis/collect_logs.sh` 转储运行的节点日志并
`analysis/phase_report.py` 将它们聚合为每相百分位数并
最慢操作的瀑布。参见
[分析/README.md](../../benchmarking/analysis/README.md)。
## 可选：Prometheus + Grafana
Locust 通过 UI 提供图表、统计数据等。然而，你
如果您想要更丰富的细节，可以安装 Prometheus/Grafana 或
进行更深入分析的能力。如果出现以下情况，请跳过本节
您仅使用 Locust Web UI。
```bash
kubectl apply -f benchmarking/monitoring.yaml
```

安装后：
* 运行`kubectl port-forward svc/grafana -n benchmarking 3000:3000`
* 在浏览器中访问`http://localhost:3000`。
## 发展
### Generating gRPC Python clients

The clients are not checked in. The locust and nighthawk-ingress images
generate them at build time, and `hack/verify/python-protos.sh` compiles them
on every PR, so a proto change needs no extra step. For local use, such as
editor completion, run `benchmarking/locust/codegen/generate.sh`. It manages
its own virtual environment under `locust/codegen/venv`.

### 单元测试
`locust/unit_tests` 覆盖跑步者的助手，不需要集群。从
存储库根：
```bash
python3 -m unittest discover -s benchmarking/locust/unit_tests
```

`analysis/test_phase_report.py` 涵盖阶段日志报告的解析器和
聚合：
```bash
python3 -m unittest discover -s benchmarking/analysis
```
