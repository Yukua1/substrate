# Nighthawk 入口容量基准
## 客观的
测量底层网络的规模和性能
基础设施。该基准测试涵盖入口路由路径
(`atenet-router --mode=ingress`);出口将是一个单独的基准。
具体测量，每个 Envoy CPU 配置：
> **入口路径维持的最大请求率是多少
> 尾部延迟保持在 SLO 之下？\***
基准测试会自动使用以下方法找到该数字
[Nighthawk](https://github.com/envoyproxy/nighthawk)（Envoy 的基准测试
客户）在
[自适应模式](https://github.com/envoyproxy/nighthawk/blob/main/docs/root/adaptive_load_controller.md)：
它会增加开环负载直到阈值突破，对
边界，并用更长的运行来确认。运行
它跨 `envoyCpu` 配置以获得每核容量曲线，或者
持续在 CI 中捕获路由路径性能回归。
\* *SLO 限制延迟 **平均值+2σ**，不是真正的百分位数：Nighthawk 的
自适应搜索只能对其进行门控
[内置指标](https://github.com/envoyproxy/nighthawk/blob/main/docs/root/adaptive_load_controller.md#available-metric-plugins)
（成功率、发送率、RPS、延迟平均值/标准差）。平均值+2σ ≈ p95–p97 对于
钟形潜伏期；每个阶段仍会报告真正的 p50/p95/p99，它们
只是不要引导搜索。*
## 它测量什么
每个请求都会执行**完整的生产路由路径** - 创建和
温暖的沙盒参与者、参与者引用标头路由、ext_proc 路由
决策，以及 mTLS 跳转到工作线程：
```mermaid
flowchart LR
    subgraph job["nighthawk runner Job"]
        alc["nighthawk_adaptive_load_client<br/>exponential ramp + binary search"]
        svc["nighthawk_service<br/>16 event loops, actor headers<br/>rotated across all actors"]
        alc -->|gRPC| svc
    end

    subgraph pod["atenet-router pod — pinned to envoyCpu CPUs"]
        envoy["envoy :8443<br/>--concurrency envoyCpu"]
        extproc["atenet-router sidecar<br/>ext_proc routing decision"]
        envoy -->|request headers| extproc
        extproc -->|x-ate-original-dst| envoy
    end

    ateapi["ateapi<br/>worker assignment"]

    subgraph worker["worker pod — xN (workerCount), one running actor each"]
        atunnel["atunnel :443"] --> glutton["glutton actor<br/>POST /ping :80"]
    end

    svc -->|"mTLS :443<br/>ate-target-actor"| envoy
    extproc -->|ResumeActor| ateapi
    envoy -->|"mTLS :443"| atunnel
```

因此，客户端测量的延迟涵盖：网络到 Envoy、Envoy
处理，ext_proc sidecar 中的路由决策（包括其
ateapi 查找）、mTLS 跃点和参与者的处理程序。
**“容量”是指同时保持以下所有三个** - 每个阈值
捕获其他人看不到的故障模式：
|阈值（tests.yaml 旋钮）|防范|极限典型症状|
|---|---|---|
| `tailLatencySloMs` — 延迟平均值+2σ ≤ X ms（~p95 代理，请参阅[目标](#objective)）|路由器变得*慢* |队列在 Envoy/路由器内部构建，尾部延迟爬升超过 SLO |
| `successRateThreshold` (0.999) |路由器变得*快但错误* |停车溢出 503 秒、504 路线超时 |
| `sendRateThreshold` (0.9) | *客户端*无法交付负载 |一旦延迟 × RPS 超过连接池，就会跳过定速请求 |
## 它是如何工作的
每个 `type: nighthawk-ingress`tests.yaml 条目一个 Kubernetes 作业，由
[`../automation/orchestrator.py`](../automation/orchestrator.py):
1. **固定路由器。** Orchestrator 修补 `atenet-router`
 部署：两个容器都获得cpu `requests=limits=envoyCpu`
 （保证 QoS），Envoy 获得 `--concurrency envoyCpu`，并且调试
 日志标志被丢弃。等待推出；每次测试都会撕裂基材
 之后就下来了，所以没有泄漏。
2. **创建+温暖演员。** 跑步者每人创建一名贪吃演员
 WorkerPool 工作线程（条目的 `workerCount`）通过 ateapi 和 POST
 `/ping` 通过路由器与每个参与者的路由头，直到它
 答案 200。
3. **自适应搜索。** 参与者路由标头旋转的开环流量
 所有演员； `clientConcurrency` 事件循环（默认 16，
 与 `envoyCpu` 解耦）和大型每环池，因此线束
 永远不会成为瓶颈。指数斜坡 → 二分查找 → 60s
 **测试阶段**以收敛速率进行。
4. **上传结果**（见下文）。仅当会话结束时，作业才退出 0
 聚合并上传所有工件。
## 如何运行
### 在 CI 中
将 `type: nighthawk-ingress` 条目添加到协调器的测试文件中
运行 (`--tests`)，例如：
```yaml
- name: ingress_routercap_envoy_2cpu
  type: nighthawk-ingress
  targetCluster: dev
  duration: 30m          # job-wait budget only
  workerCount: 50        # also the actor fleet size: one warm actor per worker
  nighthawk-ingress:
    envoyCpu: 2
    tailLatencySloMs: 25
```

### 在开发集群上
一次性先决条件：存储库中 GKE 快速入门中的集群
自述文件，节点足够大，可以容纳两个大 Pod（路由器 Pod
请求 2×`envoyCpu` CPU；跑步者请求 `clientConcurrency`+1)。
```bash
# .ate-dev-env.sh at the repo root, then:
go run ./cmd/ate-setup deploy ate-system \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/benchmarking/sa/benchmark-runner
benchmarking/workloads/deploy.sh --deploy --worker-count 50 --sandbox-class gvisor
```

然后，每次基准测试运行都是一个命令，大约 8-10 分钟：
```bash
./benchmarking/nighthawk-ingress/run-dev.sh --envoy-cpu 2
```

[`run-dev.sh`](run-dev.sh) 仅运行基准层。一次调用：
1. 验证上述先决条件，打印缺少的任何内容的修复。
2. 如果当前 cpu 与 `--envoy-cpu` 不同，则固定路由器，因此 CPU
 扫描无需重新部署。
3. 从您的工作树**构建运行程序镜像 - 未提交的更改
 包括在内，并且此类运行被标记为 `-dirty`。
4. 提交作业、流式传输其日志并打印结果
 `capacity.json`。
标志：`--envoy-cpu`、`--actors`、`--tail-latency-slo-ms`、`--atespace`、
`--dest`（参见
`--help`）。它需要一个正在运行的 Docker 守护进程和 gcloud/kubectl 凭据。
笔记：
- 该脚本不会重新部署底层 - 如果底层代码发生更改，
 首先重新运行 `go run ./cmd/ate-setup deploy ate-system`。
- `--atespace` 在共享 a 的实验之间隔离参与者*舰队*
 集群；容量自己跑还是需要专门的路由器
 （CPU 引脚是全局的，运行使其饱和）。
- 完整克隆+每次测试部署/拆卸周期是编排器的
 作业并在 CI 中运行 — 请参阅上面的“在 CI 中”。
### 读取结果
文物落在
`<dest>/runs/<name>/run_date=.../run_ts=.../run_tag=<commit>/`。
从 `capacity.json` 开始，深入到 `stats.jsonl`：
|文件|内容 |
|---|---|
| `capacity.json` | **结论**：`slo_max_rps` — 通过每个阈值（要跟踪的数字）的最高速率，`binding_threshold` — 定义它的限制，加上测试阶段的指标和 p50/p95/p99 |
| `stats.jsonl` |每个阶段一条记录：Nighthawk 在 `metric_nighthawk.builtin_*` 键下的内置指标（注意：`achieved_rps` 对*发送*的请求进行计数，包括错误）、状态计数、延迟百分位数以及该阶段的 `failed_thresholds` |
| `results.json` |完整会话，与 Nighthawk 的输出 1:1 |
| `spec.textproto`、`output.textproto` |精确的 Nighthawk 输入/输出，确保再现性 |
| `status.json`、`logs.txt` |运行元数据+进程日志|
## 调整
### 配置旋钮（`nighthawk-ingress:` 块）
舰队规模为入门顶级`workerCount`（必填）：
benchmark 每个工人温暖一个演员，所以也是贪吃者的数量
接收旋转的参与者参考标头流量的参与者。其他一切都生活在
`nighthawk-ingress:`块：
|旋钮|默认|意义|
|---|---|---|
| `envoyCpu` |必填|两个路由器容器上的 cpu `requests=limits` 以及 Envoy 的 `--concurrency`。基准的自变量。 |
| `atespace` | `ingress-benchmark` |演员命名空间；根据*实验*命名它，而不是每次运行（atespaces永远不会自动删除）。 |
| `tailLatencySloMs` | 0（禁用）| SLO：延迟平均值+2σ 的上限（~p95 代理），以毫秒为单位。 |
| `successRateThreshold` | 0.999 | 0.999已发送请求的至少 2xx 部分。 |
| `sendRateThreshold` | 0.9 | 0.9定速计划的最小发送部分（开环逆止器）。 |
| `clientConcurrency` | 16 | 16夜鹰事件循环；运行程序作业请求 `clientConcurrency+1` CPU。特意与`envoyCpu`脱钩。 |
| `connections` | 1000 | 1000每个事件循环的客户端连接。 |
| `maxPendingRequests` | 10000 |每个事件循环的客户端队列。 |
| `initialRps` | 500 | 500指数斜坡的总起始 RPS。 |
| `exponentialFactor` | 2.0 |每步斜坡乘数；更小=膝盖周围的支架更紧，步数更多。 |
| `measuringPeriod` | 10 秒 |每个调整步骤的长度。 |
| `convergenceDeadline` | 600年代|如果此时搜索尚未收敛，则会话会出错。 |
| `testingStageDuration` | 60 年代 |最终确认以收敛速率运行。 |
### 调整装备尺寸：触及路由器的天花板，而不是线束的天花板
三个组件串联；报告的容量以
首先饱和。尺寸旋钮的存在是为了使路由器：
```mermaid
flowchart LR
    client["nighthawk client"] --> router["atenet-router<br/>(under test)"] --> fleet["actor fleet"]
```

**一条规则：** 客户和车队必须各自处理大约 2 倍的容量
期望测量 - 斜坡在收敛之前超调，并且钻机
必须能够度过超调阶段，而不仅仅是收敛速率。失败了
`stats.jsonl` 中的阶段行告诉您谁饱和了：
- `send_rate` 低于阈值 — 客户端；加注 `clientConcurrency`。
- 502s——演员舰队；提高 `workerCount`。
- 延迟平稳攀升至 SLO（路由器本身）；那就是
 测量。

