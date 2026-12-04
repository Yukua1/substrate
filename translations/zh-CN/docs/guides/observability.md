---
title: "Observability"
linkTitle: "Observability"
weight: 12
description: >
  Logs, metrics, and traces for actors and the Agent Substrate components.
---
# Actor Observability in Agent Substrate

Agent Substrate 将参与者作为实际上长期存在的实体进行管理，可以在空闲时暂停，并随着时间的推移在不同的 Kubernetes 工作单元上恢复。
本指南解释了 Agent Substrate 如何在这些挂起/恢复周期中实现可观察性，使您能够监视日志、指标和跟踪，就像参与者在单个专用计算机上持续运行一样。
## 可观察性模型
To make underlying infrastructure transitions transparent, Agent Substrate establishes a standardized metadata model to identify actors across worker pods. These are the same `ate.*` keys the spans and metrics below use, defined once in [`internal/ateattr`](../../internal/ateattr):
* `ate.actor.name`: The name of the actor (e.g., `my-counter-1` or `test`).
* `ate.atespace`: The atespace the actor lives in (e.g., `ate-demo-counter`).
* `ate.actor.uid`: Server-assigned UID of the actor, unique to the lifetime of an actor.
* `ate.template.name`: The name of the actor's ActorTemplate (e.g., `counter`).
* `ate.template.atespace`: The atespace of the actor's ActorTemplate (e.g., `ate-demo-counter`).
* `ate.actor.container.name`: The name of the container within the actor that produced the log line (e.g., `counter`), so a multi-container actor's logs can be demultiplexed by container. Absent on the synthetic lifecycle records (`Actor starting`, `Actor restored`, …): those are about the actor, so no container produced them. The `runsc create`, `start`, and `restore` CLI output for the sandbox is wrapped under `_sandbox`. This does not capture sentry or gofer output, which runsc directs to `/dev/null` when debug logging is disabled.

目前，Agent Substrate 自动包装容器输出并将这些元数据标签注入**容器日志**。对于指标和分布式跟踪，Agent Substrate 提供基础系统遥测和头部采样请求跟踪（默认情况下 10%，路由器处 1%），并提供完全集成参与者级关联的路线图计划。
`ate.*` 保留给 Substrate。参与者自己的日志行除了该命名空间中的键之外不会受到任何影响，这些键在写入记录之前会被删除，因此工作负载发出的任何内容都不能被读取为平台发布的归因。
---
## 1. 日志记录
Agent Substrate 捕获容器标准输出/错误，将它们包装到结构化 JSON 日志条目中，并注入 `ate.*` 元数据标签。
### 通过 CLI 进行主动参与者检查
要快速、按需调试活动参与者，请使用 Agent Substrate CLI：
```bash
kubectl ate logs actor <actor-name> --atespace <atespace> [--follow / -f]
```

`--atespace`（简写形式 `-a`）为必填项：演员姓名仅在以下范围内唯一
一个atespace，所以演员总是用`(atespace, name)`来称呼。
> **注意：** 默认情况下，`kubectl ate logs` 查询 Actor *当前*运行的工作 Pod 的 Kubernetes API。它专为立即检查活跃参与者而设计。要查看过去的工作单元和暂停周期的历史日志，请使用集中式日志记录后端。
#### 示例 1：Actor 当前未运行
如果 Actor 被挂起或未分配给工作 Pod，CLI 会立即通知您：
```bash
$ kubectl ate logs actor test -a demo
Error: actor demo/test is not currently running on any worker pod
```

#### 示例 2：默认的干净 JSON 行输出
当一个活跃的 Actor 被分配到一个工作 Pod 时，CLI 会输出干净、统一的 JSON 行，去掉 Substrate 元数据，完美匹配标准 `kubectl logs` 行为：
```bash
$ kubectl ate logs actor test -a demo
{"time":"2026-05-22T21:49:15.23700774Z","message":"Actor started"}
{"time":"2026-05-22T21:49:15.23700774Z","level":"INFO","msg":"Starting counter server on port 80"}
{"time":"2026-05-22T21:49:15.255765354Z","count":0,"fshash":"mCY7G4S318ztOUojPTF2NA/W+ZSmWyr+T5K3udFuP50","level":"INFO","msg":"Count"}
{"time":"2026-05-22T21:49:25.263744806Z","count":1,"fshash":"mCY7G4S318ztOUojPTF2NA/W+ZSmWyr+T5K3udFuP50","level":"INFO","msg":"Count"}
```

#### 示例 3：流式传输/实时日志（`--follow` 或 `-f`）
要实时流式传输参与者日志，请附加 `--follow`（或 `-f`）标志。 CLI 完全支持 actor 感知，如果 actor 被挂起或迁移到不同的工作单元，则会自动恢复流：
```bash
$ kubectl ate logs actor test -a demo -f
Actor is currently running on pod ate-demo-counter/counter-d8f99-m7d96
{"time":"2026-05-22T21:49:15.255765354Z","count":0,"fshash":"mCY7...","level":"INFO","msg":"Count"}
{"time":"2026-05-22T21:49:25.263744806Z","count":1,"fshash":"mCY7...","level":"INFO","msg":"Count"}
Actor is currently running on pod ate-demo-counter/counter-ab123-x4y5z
{"time":"2026-05-22T21:50:02.123456789Z","count":2,"fshash":"mCY7...","level":"INFO","msg":"Count"}
```

#### 示例 4：按容器或源过滤
一个参与者可以运行多个容器。默认情况下，显示应用程序容器日志和综合生命周期事件（`Actor starting`、`Actor started`、`Actor checkpointing`、`Actor checkpointed`、`Actor restoring`、`Actor restored`、`Actor terminated`）。 `_sandbox` 日志被排除，因此 runsc 启动诊断不会与应用程序输出混合。 `--container`（简称 `-c`）将输出限制为指定容器的日志：
```bash
kubectl ate logs actor <actor-name> -a <atespace> -c <container-name>
```

要显式查看沙箱的 runsc 诊断：
```bash
kubectl ate logs actor <actor-name> -a <atespace> -c _sandbox
```

`--source` 选择一类线而不是一个容器。 `containers` 显示已删除生命周期事件的应用程序容器输出；除非与 `-c _sandbox` 一起选择，否则 `_sandbox` 仍被排除。 `lifecycle` 仅显示生命周期事件，这是查看 Actor 在当前工作线程上挂起和恢复频率的最快方法（迁移将 Actor 移动到另一个 pod，其日志不保存任何早期工作线程的事件）：
```bash
$ kubectl ate logs actor test -a demo --source=lifecycle
{"time":"2026-10-07T21:31:48.648599369Z","message":"Actor checkpointing","span_id":"c475...","trace_flags":"01","trace_id":"e617..."}
{"time":"2026-10-07T21:31:48.791435032Z","message":"Actor checkpointed","span_id":"c475...","trace_flags":"01","trace_id":"e617..."}
{"time":"2026-10-07T21:31:59.772566601Z","message":"Actor restoring","span_id":"a68c...","trace_flags":"01","trace_id":"b387..."}
{"time":"2026-10-07T21:31:59.96129419Z","message":"Actor restored","span_id":"a68c...","trace_flags":"01","trace_id":"b387..."}
```

`--container` 已经暗示容器输出，因此它可以与 `--source=containers` 组合，但不能与 `--source=lifecycle` 组合：容器不会发出生命周期事件，并且 CLI 拒绝该组合。
---
### 集中式日志记录后端（多维聚合）
要查看过去和现在工作 Pod 中参与者的连续日志历史记录，您可以将 Agent Substrate 与任何支持结构化 JSON 索引的集中式日志记录后端（例如 Grafana Loki 或 Elasticsearch）集成。
由于日志记录管道对核心元数据标签进行索引，因此您可以使用日志记录平台的查询语言跨多个维度查询日志：
#### 1. Actor-Centric View
To track the unified, continuous lifecycle of a single actor regardless of how many times it migrated across worker pods or was suspended/resumed:

```text
labels."ate.actor.name"="test"
```

#### 2. 以 Atespace 为中心的视图
监视或调试特定空间中的所有参与者实例（例如，分析属于一个租户的所有参与者的集体行为或错误率）：
```text
labels."ate.atespace"="ate-demo-counter"
```

#### 3. 以模板为中心的视图
监视或调试从特定 ActorTemplate 创建的所有 Actor 实例（例如，分析所有计数器 Actor 的集体行为或错误率）。一个 atespace 可以运行来自多个模板的 actor，因此这是与上面的 atespace 视图不同的维度：
```text
labels."ate.template.name"="counter"
```

#### 4. 以 Pod 为中心的视图
要检查物理工作 Pod 的聚合流并查看多路复用在一起的所有同位参与者（对于调查 Pod 级资源耗尽或嘈杂的邻居问题很有用）：
```text
resource.labels.pod_name="counter-c995fdf4c-m7d96"
```

---
### 将日志连接到跟踪
Substrate 发出的记录携带小写十六进制形式的顶级 `trace_id`、`span_id` 和 `trace_flags`，这些名称是 [OpenTelemetry 规范](https://opentelemetry.io/docs/specs/otel/compatibility/logging_trace_context/) 针对非 OTLP 日志格式的修复。这涵盖了组件日志（每个 `slog.*Context` 调用，通过 [`internal/contextlogging`](../../internal/contextlogging)）和合成参与者生命周期记录，因此挂起或恢复日志行会加入驱动它的 RPC。
仅当参与者本身发出这些字段时，参与者的**自己的**行才会携带跟踪上下文，在这种情况下，它们会保持不变。 Substrate 无法提供它们：一个转发器 goroutine 覆盖了容器的整个输出流，并且无法判断哪个请求生成了给定的行。 Actor 日志的每行关联通过 Actor 遥测中继 ([#853](https://github.com/agent-substrate/substrate/issues/853)) 到达，其中 Actor 自己的 SDK 携带上下文。
---
### Actor 属性组件日志
组件自己的 `slog` 输出也可以与特定参与者相关。这些记录也从 [`internal/ateattr`](../../internal/ateattr) 获取身份密钥，位于顶层而不是标签组内：组件不写入信封，因此收集器将密钥直接提升到日志记录的属性上。因此，`ateattr.ActorLogAttrs` 和 `ateattr.ActorLogLabels` 返回相同的五个键，并且测试将它们结合在一起。因此，对 `ate.actor.uid` 进行过滤会发现组件记录和参与者自己的输出类似。
atelet 的 `Restore timing breakdown` 和 `Checkpoint timing breakdown` 是 Substrate 生成的未采样的每个参与者的延迟记录。每个操作都会发出一次，无论成功还是失败；失败的还携带 `error.type`（gRPC 代码、`DeadlineExceeded` 和 `Canceled` 表示上下文错误），因此读者可以将其排除在延迟分布之外：
```json
{"time":"…","level":"INFO","msg":"Restore timing breakdown",
 "ate.atespace":"ate-demo-counter","ate.actor.name":"counter-1","ate.actor.uid":"8f2a…",
 "ate.template.atespace":"ate-demo-counter","ate.template.name":"counter",
 "ate.snapshot.fidelity":"memory","ate.snapshot.kind":"latest","ate.sandbox.class":"gvisor",
 "ate.actor.restore.duration.download":0.310,
 "ate.actor.restore.duration.oci_unpack":0.050,
 "ate.actor.restore.duration.worker_restore":0.060,
 "ate.actor.restore.duration.total":0.420,
 "trace_id":"4bf92f…","span_id":"00f067…","trace_flags":"01"}
```

持续时间键是 [`ate.actor.restore.duration`](#the-metric-registry) 仪器的名称，附加了 `ate.snapshot.phase` 值，并且它们保存**秒**，与该仪器声明的单位相匹配。与直方图相同的规则适用：从未运行的阶段不存在而不是零，并且阶段重叠并且不累加到总数。记录上没有 `ate.snapshot.phase` 密钥 - 在数据点上它命名了一个计时步骤，并且该记录包含所有这些。
这是用于每个参与者唤醒分布的记录。直方图根本无法回答这个问题，因为参与者身份被禁止使用度量标签；迹线可以，但数据平面以 1% 进行头部采样。
两个工作人员都在 `worker_restore` 和 `worker_checkpoint` 阶段内（在 `ateworker.actor.restore.duration.<phase>` 和 `ateworker.actor.checkpoint.duration.<phase>` 下）写入具有相同两条消息的记录。这些阶段是每个运行时自己的，并在 `cmd/ateworker-gvisor/phaselog.go` 和 `cmd/ateworker-microvm/phaselog.go` 中列出； `internal/ateworker/phaselog` 呈现记录。它们不是乐器。相同的身份密钥使得每个参与者可以连接两层的记录，并且失败的操作的记录携带 `error.type`。
ateapi 的 `Actor state changed` 在每次提交的 Actor 状态转换时写入一次。 ateapi 拥有状态机，因此这就是 actor 的状态及其到达时间的来源：
```json
{"time":"…","level":"INFO","msg":"Actor state changed",
 "ate.atespace":"ate-demo-counter","ate.actor.name":"counter-1","ate.actor.uid":"8f2a…",
 "ate.template.atespace":"ate-demo-counter","ate.template.name":"counter",
 "ate.actor.operation.name":"suspend","ate.actor.state":"suspended",
 "trace_id":"4bf92f…","span_id":"00f067…","trace_flags":"01"}
```

`ate.actor.state` 将 `ateapi.ActorState` 值小写，因此日志词汇表和状态机无法分叉。 Actor 的 uid 的最后一条记录是它现在所处的状态，它的时间戳是该状态开始的时间。按参与者查询，而不是聚合查询：两个键都不是指标标签，因为两者都只出现在参与者身份旁边，[基数规则](#the-metric-registry) 完全阻止指标。
`ate.actor.operation.name` says which operation drove the transition, which the state alone does not: an actor reaches `suspended` both when it is created and when it is suspended. SuspendActor in either durability mode is one operation, labeled `suspend`.

记录在存储提交之后就会消失，之前不会，并且状态是直接从提交的记录中读取的，而不是由调用者命名。每个状态提交也会进行版本检查，因此如果两个写入器竞争，失败的写入器不会写入任何内容。你永远不会在这里看到商店实际上没有拥有的状态。
创造一个演员算作一个改变。一名新演员出生时被暂停，因此它得到了这样的记录，`ate.actor.operation.name` 设置为 `create`。否则，无论您保留日志多长时间，创建且从未恢复的参与者都将根本没有记录。
`deleted` 是唯一一个后面没有 `ateapi.ActorState` 的状态。一旦演员行消失，它就会被写入，因此没有什么可以读回的。这也是演员获得的最后一张唱片。如果没有它，《`deleting`》将是故事的结局，完成的删除看起来就像被卡住了一样。
**此流不会告诉您什么。**它仅在发生更改时才写入。因此，在日志翻转之前就一直处于同一状态的演员没有记录，也没有状态。询问控制平面当前处于什么状态。使用此流来查看它是如何以及何时到达那里的。记录也可能会丢失，就像任何其他日志一样，并且间隙看起来就像只是坐着不动的演员一样。如果您想计算激活次数，请使用路由器的访问日志。
`Actor crashed` 是例外，它带有与 `ate.actor.state="crashed"` 相同的两个密钥。每次提交到 `ACTOR_STATE_CRASHED` 的转换都会在 [`ate.actor.crashes`](#the-metric-registry) 增量旁边并在相同的已崩溃防护下写入一次，因此两者永远不会对发生的崩溃次数产生分歧。因此，消费者派生状态选择 ateapi 资源 (`service.name=ateapi`) 下的 `ate.actor.state`，而不是消息。资源使记录具有权威性。 [ateworker 中继](#the-ateworker-otlp-relay) 仅承认 ateworker 资源，因此一旦工作 pod 没有到收集器的直接路径，在任何其他资源下携带这些密钥的记录就不能来自工作 pod。在此之前，这是消费者适用的规则，而不是运输部门强制执行的规则。
```json
{"time":"…","level":"ERROR","msg":"Actor crashed",
 "ate.atespace":"ate-demo-counter","ate.actor.name":"counter-1","ate.actor.uid":"8f2a…",
 "ate.template.atespace":"ate-demo-counter","ate.template.name":"counter",
 "ate.actor.operation.name":"resume","ate.actor.state":"crashed",
 "trace_id":"4bf92f…","span_id":"00f067…","trace_flags":"01"}
```

该计数器不携带参与者身份，因此该记录是将崩溃归因于一个代理的唯一方法。它前面的决策点行 (`Setting Actor to crashed due to Atelet error`) 仅包含 `ate.atespace` 和 `ate.actor.name`：它是在 Actor 加载之前写入的，因此尚不存在 uid。
ateworker-gvisor 的 `Sandbox has no processes left while the actor is hosted` 是当正在运行的 Actor 的 gVisor 沙箱死亡时写入的 WARN：哨兵崩溃、被杀死或 OOM 杀死。 ateworker 的使用情况扫描会找到它，因此它会在一次扫描（`--usage-sample-interval`，默认情况下为一分钟）内显示，每次激活一次。 `ate.sandbox.oom_kills` 是 cgroup 的 `oom_kill` 计数，因此非零值指向内核 OOM 杀手：
```json
{"time":"…","level":"WARN","msg":"Sandbox has no processes left while the actor is hosted",
 "ate.atespace":"ate-demo-counter","ate.actor.name":"counter-1","ate.actor.uid":"8f2a…",
 "ate.template.atespace":"ate-demo-counter","ate.template.name":"counter",
 "ate.sandbox.oom_kills":3}
```

该演员在这张唱片之后仍然报告`RUNNING`；尚未将其移动到 `CRASHED` ([#2211](https://github.com/agent-substrate/substrate/issues/2211))。当应用程序容器在哨兵仍处于运行状态时退出时，或者在检查点或终止期间，它不会触发。计数涵盖了 cgroup 叶子的生命周期，因此同一 actor 的早期激活留下的叶子会将其计数向前推进。
#### OTLP 上的相同记录
使用 `OTEL_LOGS_EXPORTER=otlp`，这些记录作为 OTLP 日志事件而不是标准输出输出，因此收集器在不知道基质的标准输出信封的情况下读取它们。 Unset 或 `none`（除了种类之外的每个环境现在都使用）将它们保留在标准输出上。 `otlp,console` 两者都写，就像调试时的 kind 一样。这里的 `console` 是组件自己的 JSON 日志行，而不是 OTel SDK 的控制台导出器格式。该值是一个以逗号分隔的列表：名称被修剪、小写并计数一次，未知或空项目会记录警告并在其余项目适用时被跳过。具有导出器的 `none` 或未命名已知导出器的值会记录警告并保留默认值 `none`。 ateapi 发出生命周期事件，并向 ateworkers 发出使用样本，每个事件都在自己的交换机上； ateworkers 通过 [ateworker 中继](#the-ateworker-otlp-relay) 导出，该中继携带日志、跟踪和指标。 atecontroller 从 `ATE_WORKER_OTEL_LOGS_EXPORTER`（或其 `--otel-logs-exporter` 标志）设置每个工作单元 pod 的 `OTEL_LOGS_EXPORTER`，而不是从它自己的值，因此 ConfigMap 的类型将两者都设置为 `otlp,console`。
Three `event.name` values, which is the OTLP LogRecord's own field rather than an attribute:

| `event.name` |身体|严重性 |属性|
|---|---|---|---|
| `ate.actor.state_changed` | `Actor state changed` | 9 |五个身份密钥，`ate.actor.operation.name`，`ate.actor.state` |
| `ate.actor.crashed` | `Actor crashed` | 17 | 17相同的按键|
| `ate.actor.usage_sampled` | `Actor usage sampled` | 9 |五个身份密钥，`ate.workerpool.*`、`ate.sandbox.class`、`ate.stats.*`、`ate.actor.epoch` |
`ate.actor.usage_sampled` 是工作人员的记录：每个采样间隔每个演员一个，加上每次激活的 `initial` 记录，以及工作人员将其撕毁时的 `final` 记录，由 `ate.stats.kind` 分开。它的时间戳是读取测量值的时间。其测量以 `ate.actor.stats.*` 仪器命名并共享其单位，因此 `ate.stats.cpu.time` 是秒。它们不存在，而不是零，而演员是不可测量的，记录中用 `ate.stats.source` 未指定。 `ate.stats.cpu.time` 与每个 `ate.actor.epoch` 一起从零重新启动，即激活开始的 unix-nano 时间，因此生命周期数字是每个历元最高值的历元总和； `ate.stats.memory.usage` 和 `ate.stats.memory.working_set` 是绝对的，而 `ate.stats.memory.peak` 正如消息来源所报道的那样。在统计 RPC 上使用 `WorkloadStatsSample` 进行相同的测量，旁边带有纪元。
崩溃有其自己的名称，因为事件名称承诺一组属性，并且崩溃具有不同的严重性和形状。每个状态没有名称：`ate.actor.state` 已经说明发生了哪个转换，因此消费者仍然选择该属性，并且不需要从名称到状态的映射。所有三个名称均位于 `hack/verify-all.sh` 检查的 [`docs/metrics/registry/events.yaml`](../metrics/registry/events.yaml) 中。
这些属性与标准输出记录具有相同的平面 `ate.*` 键，因此它们作为真实的日志属性到达，前面没有转换。跟踪上下文不在其中：它位于记录自己的 `TraceId` 和 `SpanId` 字段上，stdout 记录的顶级 `trace_id`/`span_id` 无论如何都会映射到其中。每个参与者事件的检测范围是 `go.ate.dev/substrate/internal/actorevent`。通过 `event.name` 选择或删除流：永远不能对生命周期事件进行采样，但可以对使用样本进行采样。
**切勿对生命周期流进行采样或过滤。** 消费者获取参与者 uid 的最后一个事件，因此删除的记录报告陈旧状态，没有迹象表明任何内容丢失。这是采样策略是正确性错误而不是成本交易的一个流。
**除非另有要求，否则每条记录都会到达一个位置。** 对于 `otlp`，它会转到 OTLP，否则会转到 stdout，因此像 GKE 的日志记录代理那样收集 pod stdout 的后端不会将其存储两次。对于 `otlp`，记录不在 `kubectl logs` 中。 `otlp,console` 是故意写的；在还收集 pod stdout 的集群上，每个记录存储两次，收集器应按 `event.name` 删除一个副本。
**单独使用 `otlp` 时，生命周期记录可能会丢失。** OTLP 处理器会进行批处理，并且当队列已满、收集器在重试后仍无法访问或进程不正常退出时，它会在没有信号的情况下丢弃记录。组件的记录器提供程序关闭后写入的记录将转到标准输出。该关闭最后运行，在服务器耗尽之后，因此在耗尽期间写入的记录仍在排队，并且如果最终导出失败，这些记录就会丢失。如果无法接受丢失的生命周期记录，请设置 `otlp,console` 以同时保留标准输出记录。
### 每个演员的使用​​事件
每个 ateworker 在自己的计时器上对其 actor 进行采样，并按以下顺序为每个 actor 写入 [`ate.actor.usage_sampled`](#the-same-records-over-otlp)：激活可测量时的 `initial` 记录、每个时间间隔的 `periodic` 记录以及 ateworker 拆除激活时的 `final` 记录：检查点、终止、正常关闭或 microVM 上的重新托管。采样器仅在初始读取之后读取演员，直到其最终记录为止；在此之前，发现读取将其报告为待处理。第一次读取失败不会写入任何 `initial` 记录，并且定期记录无论如何都会启动，因此仍然会报告无法访问的来宾。这些记录和 [`ate.actor.stats.*` 指标](#the-metric-registry) 是一次分割的两半：指标聚合到 TSDB 可以保存的有界模板和池标签集，并且携带参与者身份的所有内容都在日志流上传输，其中基数是自由的。
标准输出记录带有与 OTLP 事件相同的平面 `ate.*` 密钥，日期为读取测量值时的日期：
```json
{"time":"…","level":"INFO","msg":"Actor usage sampled",
 "ate.atespace":"ate-demo-counter","ate.actor.name":"counter-1","ate.actor.uid":"8f2a…",
 "ate.template.atespace":"ate-demo-counter","ate.template.name":"counter",
 "ate.workerpool.namespace":"ate-demo-counter","ate.workerpool.name":"counter-pool",
 "ate.sandbox.class":"gvisor","ate.stats.source":"cgroup","ate.stats.kind":"periodic",
 "ate.actor.epoch":1788903185000000000,
 "ate.stats.memory.usage":39845888,"ate.stats.memory.working_set":31457280,
 "ate.stats.cpu.time":0.196776,"ate.stats.memory.peak":52428800}
```

* **消费者过滤**消息和键，它们位于顶层而不是标签组中：
```text
jsonPayload.msg="Actor usage sampled" AND jsonPayload."ate.actor.uid"="8f2a…"
```

* **测量**遵循[上述规则](#the-same-records-over-otlp)：参与者待处理时缺席、自激活开始后以秒为单位的 CPU、内存使用情况和工作集绝对值。沙盒自行死亡的激活在 ateworker 拆除时仍然会获得 `final` 记录：在 gVisor 上，死亡后会读取其 CPU 和内存峰值，并且不存在其内存使用情况和工作集，因为内存随进程一起消失，而在 microVM 上，最新样本会出现。以任何其他方式结束的激活（如丢失的工作人员）不会有 `final` 记录，因此在每个 epoch 中获取最高的 CPU，而不是等待一个。 `final` 读数是在拆卸之前获取的，在 microVM 上限制为 10 毫秒。当失败或超时时，`final` 记录会重复最新测量的样本，并在读取该样本时注明日期，或者在未测量样本时处于待处理状态。
* **节奏**：工作人员上的 `--usage-sample-interval` 设置计时器（默认 `1m`，至少 `50s`）。每次扫描都会为每个 actor 写入一个周期记录，`GetActiveWorkloadStats` 会提供最新的样本，而不是再次读取。
* **跟踪上下文**：`initial` 记录来自 Run 或 Restore 调用（在 microVM 上，从 goroutine 开始调用，因此记录可以在调用返回之前或之后落地），`final` 记录来自拆除激活的调用、检查点、终止，或者在 microVM 上，重新托管它的 Run 或 Restore；两者都携带该调用的跨度，就像[将日志连接到跟踪](#joining-logs-to-traces) 中的任何记录一样。 `periodic` 记录来自采样器，关闭的 `final` 记录来自排水管，它们不提供任何请求，因此它们不携带任何请求。
* **交付是尽力而为**：标准输出记录忽略 `--log-level` 并位于有界队列后面，因此停滞的日志使用者会花费记录，并发出警告，而不是采样器。
**不要将参与者身份放在基于日志的指标上。** 在日志存储中聚合这些事件是它们的用途，但在它们之上构建的基于日志的指标必须仅由有界集（模板、沙箱类、源、池）进行标记 - 将 `ate.actor.uid` 或 `ate.actor.name` 提升到指标标签中会准确地重新引入此拆分保留在 TSDB 之外的每个参与者基数。
### 组件日志中的秘密
控制平面和节点组件日志掩码标记为 `debug_redact` 的原始字段，例如 actor JWT 和环境变量值：日志行中的请求或响应正文在其位置显示 `[REDACTED]`。并非每个流程都会掩盖它们；下面的开发者指南列出了那些没有的内容。参与者自己的容器输出不会被触及。
> **开发者指南：** 有关如何记录包含秘密的原型，请参阅[记录最佳实践](../dev/best-practices/logging.md)。
---
## 2. 指标
Agent Substrate 发出基础的 OpenTelemetry 系统和服务器指标来监控控制平面服务的整体运行状况和性能。下面的每个指标都是由服务二进制文件通过 OTLP 发出的，并且**独立于部署**——Kind 开发集群获得与生产环境相同的工具；仅后端不同（请参阅[遥测走向](#4-where-telemetry-goes)）。
> [`docs/metrics/registry/metrics.yaml`](../metrics/registry/metrics.yaml) 定义每个乐器。当您需要所有标签、存储桶限制或标签允许的值时，请阅读它。下表并未列出每种仪器。请求停放工具和参与者资源使用工具 (`ate.actor.stats.*`) 仅位于注册表中。参考[公制注册表](#the-metric-registry)；每个演员的使用​​详细信息位于[使用记录](#per-actor-usage-events)。
|公制|发射者 |类型 |措施|
|--------|------------|------|----------|
| `rpc.server.call.duration` | ateapi、atelet、atenet-router、atenet-egress、ateworker-gvisor、ateworker-microvm 和 credprovider（gRPC 服务器，通过 `otelgrpc`）|直方图|每个方法的 gRPC 延迟、请求率和错误（标签 `rpc.method`、`rpc.response.status_code`）|
| `ate.actor.crashes` | ateapi |柜台 |演员过渡到 `ACTOR_STATE_CRASHED`（标签 `ate.actor.operation.name`、`ate.template.atespace`、`ate.template.name`、`ate.workerpool.namespace`、`ate.workerpool.name`、`ate.sandbox.class`）的次数 |
| `atenet.router.route.duration` | atenet 路由器、atenet 出口 |直方图| Substrate E2E — Envoy 接收到 Envoy 的请求，将其转发给已解析的工作线程，不包括 actor 计算和响应（标签 `ate.template.atespace`、`ate.template.name`、`ate.router.outcome`、`ate.router.resume`）|
| `atelet.snapshot.size` |作品集 |直方图|检查点期间写入的每个快照映像的未压缩分配大小（以字节为单位）（`st_blocks * 512`，不包括 microVM `memory-ranges` 中的稀疏孔）（标签 `file.name`、`ate.template.atespace`、`ate.template.name`）|
| `ate.workerpool.desired_workers` | ATE控制器|加/减计数器 |为 WorkerPool 请求的工作 Pod 数量，来自 `spec.replicas`（标签 `ate.workerpool.namespace`、`ate.workerpool.name`）|
| `ate.workerpool.ready_workers` | ATE控制器|加/减计数器 |当前准备好用于 WorkerPool 的工作 Pod 数量，来自 `status.readyReplicas`（标签 `ate.workerpool.namespace`、`ate.workerpool.name`）|
| `ate.workerpool.workers` | ateapi |加/减计数器 |每个池的实时工作人员数量，按状态 (`idle`/`partial`/`at_capacity`/`unschedulable`) 和沙箱类别划分，以提供车队容量和饱和度一目了然。每个 ateapi 副本都会报告整个队列：首先按池命名空间、池、状态和沙箱类获取 `avg`，然后是 `sum`（表下方的示例查询）|
| `ate.actor.lifecycle.operation.duration` | ateapi |直方图|每个参与者操作（创建/恢复/挂起/删除/恢复）需要多长时间以及是否失败（`error.type` 存在 = 失败，缺席 = 成功）；按操作、模板、池 (`ate.workerpool.namespace` + `ate.workerpool.name`)、沙箱类、恢复快照类型以及恢复和挂起快照保真度进行标记；已运行的恢复无操作不会被记录，因此直方图跟踪实际激活，而不是路由器流量 || `ate.scheduler.assignment.duration` | ateapi |直方图|一次尝试将工作人员分配给演员的时间，每个简历都有一条记录（ateapi 重试一次尝试，该尝试失败了工作人员的竞争并仅记录最后一次尝试），结果（`assigned` / `no_capacity` / `error`），分配的池（`ate.workerpool.namespace` + `ate.workerpool.name`）和沙箱类以捕获调度延迟和容量匮乏问题 |
| `ate.actor.restore.duration` |作品集 |直方图|恢复的每个阶段在工作节点上花费多长时间，这是 ateapi 移交后冷启动延迟实际发生的情况（标签 `ate.snapshot.phase`、`ate.snapshot.kind`、`ate.snapshot.fidelity`、`ate.template.atespace`、`ate.template.name`、`ate.sandbox.class`）|
| `ate.actor.checkpoint.duration` |作品集 |直方图|写入快照的相同阶段细分，因此缓慢的暂停可以归因于 ateworker 或上传（与恢复直方图相同的标签）|
| `atelet.snapshot.upload.duration` |作品集 |直方图|将本地快照后台上传到对象存储需要多长时间以及是否失败（`error.type` 存在 = 失败，不存在 = 成功；标签 `ate.snapshot.fidelity`） |
| `atelet.snapshot.detach.duration` |作品集 |直方图|后台分离需要多长时间才能删除参与者的本地快照和节点文件（不包括任何快照上传），以及是否失败（`error.type` 存在 = 失败，缺席 = 成功；标签 `ate.snapshot.fidelity`）|
| `atelet.snapshot.upload.overdue.duration` |作品集 |直方图|由于工作人员启动后台快照上传后多长时间：上传工作人员空闲时接近零，当节点的上传工作人员落后时增长（无标签）|
| `atelet.snapshot.detach.overdue.duration` |作品集 |直方图|后台分离发生后多久，由于工作人员启动了它：当分离工作人员空闲时接近零，当节点的分离工作人员落后时增长（无标签）|
| `atelet.snapshot.upload.overdue.actors` |作品集 |加/减计数器 |节点上的参与者在 `--snapshot-upload-delay` 之前有不持久的本地快照，正在等待上传完成，并按过期时间存储（标签 `ate.snapshot.upload_overdue_band`：`under_1m`、`1m_to_5m`、`5m_to_15m`、`over_15m`）|| `atelet.snapshot.undurable.age.max` |作品集 |仪表|尚未持久化的节点上最旧的本地快照的年龄，从参与者的状态不再持久化时开始计算，或者当每个本地快照都是持久化时为 0；健康节点保持在 `--snapshot-upload-delay` 加上一次上传 |
| `ate.imagecache.requests` |作品集 |柜台 |按结果 (`ate.imagecache.outcome`) 在节点本地图像缓存中进行图像查找，`error.type` 在 `error` 结果上。未命中会导致拉取和解包，因此每个节点的命中率是恢复延迟的主要指标 |
| `ate.filecache.size` |作品集 |加/减计数器 |节点本地文件缓存占用的磁盘字节数，由 `ate.filecache.name` 在每个集合上读取；与`--sandbox-asset-cache-max-bytes`比较|
| `ate.filecache.evictions` |作品集 |柜台 |由 `ate.filecache.name` 从节点本地文件缓存中删除逐出过程的条目；预算稳定意味着缓存会受到冲击，演员需要再次付费下载|
| `ate.filecache.gc.passes` |作品集 |柜台 |逐出通过 `ate.filecache.name` 传递节点本地文件缓存，该缓存按结果有工作要做（`ate.filecache.gc.outcome`：`complete`、`shortfall`、`skipped`）；预算内及格不计入|
| `ate.dns.queries` | ateworker-gvisor 和 ateworker-microvm |柜台 |参与者 DNS 通过 `ate.dns.decision`（`allowed` 或 `denied`）查询根据参与者的出口策略检查的沙箱 DNS 中继；被拒绝的查询会得到 `NXDOMAIN`，并且大多数查找也会导致对工作单元 pod 的搜索域的拒绝，解析器首先会尝试这些搜索域 |
下表列出了 OpenTelemetry 仪器名称。名称在查询中的显示方式取决于后端（云监控 (GMP)/Kind 收集器）。
对于 `ate.workerpool.desired_workers` 和 `ate.workerpool.ready_workers`：
* **供应方饱和黄金信号**：衡量是否交付了命令的容量。专用仪器符合 Kubernetes 语义约定 (`k8s.deployment.desired_pods` / `k8s.deployment.available_pods`)，因为所需 + 就绪不是不相交和。
* **自动扩展控制循环和防饱和**：`desired - ready > 0` 持续超过几分钟表示由于节点池耗尽、配额限制或卡住的工作 Pod 导致未交付容量，充当需求反应容量扩展的防饱和输入。
对于 `ate.workerpool.workers`：
* 每个ateapi副本都会报告整个队列，因此普通的`sum`会对每个副本的每个worker进行一次计数（[#3055](https://github.com/agent-substrate/substrate/issues/3055)）。副本读取单独的工作缓存，并且可能会在几秒钟内不一致：更改状态的工作在一个副本上处于旧状态，而在另一个副本上处于新状态（[#3162](https://github.com/agent-substrate/substrate/issues/3162)）。首先跨副本采用 `avg`，保留池命名空间、池、状态和沙箱类，然后是 `sum`。 `max` 会将该工人保留在两个状态下，并且总池会超出其实际大小。平均值使总和等于池大小；当副本不一致时，计数可以是分数。每个池的工人：
  
```promql
  sum by ("ate.workerpool.namespace", "ate.workerpool.name") (
    avg by ("ate.workerpool.namespace", "ate.workerpool.name", "ate.worker.state", "ate.sandbox.class") (
      {"ate.workerpool.workers"}
    )
  )
  
```

当一个后端接收到多个集群时，将 `cluster` 添加到两个分组中，或者将不同集群中的同名池合并。
* 工作人员在 `ate.sandbox.class` `unknown` 下进行计数，直到其进程报告类别，并且只有具有已知类别的工作人员才会为其池提供该类别的零值系列。根本不存在 `Worker` 的池（例如，当其任何 pod 均未调度时）在 `ate.workerpool.workers` 上没有系列。因此，当池中的每个工作线程都是 `unknown` 或池中没有 `Worker` 时，单独的 `idle == 0` 不会触发。每个池的空闲工人，两种情况都为 0：
  
```promql
  (
    sum by ("ate.workerpool.namespace", "ate.workerpool.name") (
      avg by ("ate.workerpool.namespace", "ate.workerpool.name", "ate.worker.state", "ate.sandbox.class") (
        {"ate.workerpool.workers", "ate.worker.state"="idle", "ate.sandbox.class"!="unknown"}
      )
    )
    or
    0 * sum by ("ate.workerpool.namespace", "ate.workerpool.name") (
      avg by ("ate.workerpool.namespace", "ate.workerpool.name", "ate.worker.state", "ate.sandbox.class") (
        {"ate.workerpool.workers"}
      )
    )
    or
    0 * max by ("ate.workerpool.namespace", "ate.workerpool.name") (
      {"ate.workerpool.desired_workers"} > 0
    )
  )
  
```

关于 `== 0` 的警报。第二个分支覆盖一个池，其工作人员均报告 `unknown`。第三个分支覆盖了一个带有 `spec.replicas > 0` 但还没有 `Worker` 的池。该分支需要一个接收 `atecontroller` 指标的后端，而 Prometheus 则不需要（请参阅 [Prometheus 的本地指标](#local-metrics-with-prometheus-kind-cluster)）。
对于 `atenet.router.route.duration`：
* `ate.router.outcome` 对路线尝试结果进行分类：`ok`、`cancelled`、`timeout`、`no_capacity`、`failed_precondition`、`lock_conflict`、`not_found`、`unavailable`、`rate_limited`、`denied` 或 `resume_error`。 `denied` 是路由器被策略拒绝的请求（403 或 `PermissionDenied`），例如参与者出口策略之外的出口请求； `resume_error` 留给因任何其他原因（路由器缺陷）而失败的恢复。
* 路由器和调度程序都针对一种情况报告 `no_capacity`，但它们对不同的事件进行计数。调度程序在 `ate.scheduler.assignment.duration` 上为每个简历记录一个样本。路由器为每个请求记录一个样本。许多请求可以加入一份简历，而一个搁置的请求可能会导致多个简历。因此，不要直接比较两个计数。
* `ate.router.resume` 表示 actor 恢复的单次执行状态：`none`（恢复发现 actor 已在运行）、`triggered`（此请求完成冷激活）、`joined`（此请求等待另一个请求的恢复，从而激活了 actor）或 `unknown`（恢复未完成，因此激活是否运行未知）。当路由器没有命名模板时，`ate.template.atespace` 和 `ate.template.name` 保留 `unknown`。
对于 `ate.imagecache.requests`：
* 当节点保存完整的图像记录（记录名称存在的每个层目录）时，`ate.imagecache.outcome` 是 `hit`；当必须拉取查找时，`miss` 是 `miss`。查找失败两者都不是：无论什么原因，`error` 都是查找失败，而 `cancelled` 或 `timeout` 是调用者放弃，就像 `ate.router.outcome` 一样。因此，命中率为 `hit / (hit + miss)`，其中失败和放弃的查找超出了分母。
* `error.type` 仅出现在 `error` 结果上，并携带注册表自身的拒绝 HTTP 状态，来自固定组：`401`、`403`、`404`、`429`、`500`、`502`、`503`、`504`。该集合是一个允许列表，因为注册表客户端会报告远程返回的任何内容。每个其他状态以及每个不携带状态的故障都会报告 `_OTHER`。
对于 `ate.filecache.*` 工具，`ate.filecache.name` 下的每个缓存有一个系列：用于沙盒资产缓存的 `sandbox_asset` 和用于快照缓存的 `snapshot`（请参阅 [沙盒资产缓存](../concepts/sandbox-asset-cache.md) 页面）：
* 缓存仅驱逐没有链接的内容：参与者的分阶段资产和每个工作人员的默认运行时都是到缓存的硬链接，并且无论压力如何，带有链接的条目都会保留。当通票因此无法达到预算时，`ate.filecache.gc.outcome` 为 `shortfall`；然后，大小衡量参与者和节点上的默认值需要什么，而不是浪费。 `skipped` 表示atelet 无法读取缓存目录并且没有执行任何操作。
`ate.workerpool.namespace` 和 `ate.workerpool.name` 在每台指定一个的仪器上一起标识一个池。 WorkerPool 是一种命名空间资源，因此其名称本身将来自不同命名空间的同名池合并为一个系列。该对表示容量 (`ate.workerpool.workers`、`ate.workerpool.desired_workers`、`ate.workerpool.ready_workers`) 按池加入需求 (`ate.scheduler.assignment.duration`、`ate.actor.lifecycle.operation.duration`、`ate.actor.crashes`)。
**无键**意味着该操作没有池。以 actor 为中心的工具省略了这对，因此在 actor 到达工作者之前发生崩溃，或者 `no_capacity` 结果，没有命名池。没有仪器发送两个密钥都为空的对。
这三个快照标签是正交的，并且在带有它们的每个直方图上含义相同：
* `ate.snapshot.kind`：操作读取或写入哪个快照。 `local`（节点上的副本：异步挂起写入它，恢复在节点仍然有它时读取它，无论其上传到持久存储是否完成。同步挂起是`latest`，但它还在节点上保留副本，因此它之后的恢复可以是`local`），`latest`（持久快照，包括模板的黄金快照）或`boot`（从头开始，所以它永远不会）出现在 atelet 直方图上）。
* `ate.snapshot.fidelity`：它保持什么状态。 `volumes`、`rootfs` 或 `memory`。
* `ate.snapshot.phase`：哪个步骤被计时。恢复时 `volume_mount`、`manifest_fetch`、`sandbox_assets`、`download`、`oci_unpack`、`worker_restore`；检查点上有 `sandbox_assets`、`worker_checkpoint`、`persist`、`cleanup`； `total` 两者都有。
黄金快照在控制平面和 atelet 直方图上都使用 `latest`，因此
由此产生的系列还包括其他持久恢复，并且不隔离
金色第一恢复。要调查单个激活，请将
Actor 记录的快照及其日志和痕迹，而不是添加 Actor
度量标签的标识。
**阶段重叠，且总和不等于 `total`。** 下载与资产获取和 OCI 解包同时运行，因此每个阶段都是独立的观察；使用 `total` 作为分母。从未开始的阶段不存在而不是零。
`ate.*` 控制平面指标标签要么是固定值集（操作、结果、状态、类、种类、范围、阶段），要么是部署目录的范围（模板和池名称是操作员创建的，从不从请求负载派生），并且标签集因操作而异：恢复包含最多维度，仅删除操作和错误类型。 `ate.sandbox.class` 源自参与者的工作分配或快照的运行时（每个工作池只有一个类），因此它不会在池标签旁边添加额外的系列；它的存在是为了仪表板可以按类聚合，而无需枚举池名称。高基数参与者身份（名称/uid/atespace）完全脱离指标，而是依赖于日志和跟踪——对于资源使用情况，依赖于[每个参与者使用事件](#per-actor-usage-events)。
### 指标注册表
[`docs/metrics/registry/metrics.yaml`](../metrics/registry/metrics.yaml) 定义 ate 系统组件发送的每个工具、任何信号使用的每个属性以及每个属性的允许值。 [`events.yaml`](../metrics/registry/events.yaml) 旁边定义了[日志事件](#the-same-records-over-otlp)。将它们用作此数据的唯一来源。
那里定义了一些属性，但禁止使用度量标签——首先是参与者身份。每个上的 `note` 都这么说，下面的基数规则就是条形所在的位置。
它是一个 [OpenTelemetry Weaver](https://github.com/open-telemetry/weaver) 注册表。 Weaver 读取整个目录，解析每个 `ref`，并拒绝不正确的组或属性：
```sh
hack/verify/metrics.sh                           # the command that CI uses
weaver registry check -r docs/metrics/registry   # the same command, direct
```

`hack/verify-all.sh` 运行脚本。如果有的话，它使用本地 `weaver` 二进制文件，如果没有，则使用官方映像。
**要添加或更改仪器：**遵循[指标最佳实践](../dev/best-practices/metrics.md)，其中涵盖仪器选择、标签、Go、测试和注册表项；然后更改 `metrics.yaml` 并运行脚本。
四个文件，而不是一个：
|文件 |内容 |谁读过它 |
|---|---|---|
| `docs/metrics/registry/manifest.yaml` |注册表的名称和架构 URL。 |韦弗|
| `docs/metrics/registry/metrics.yaml` | `groups`：每个指标，每个属性。 |韦弗|
| `docs/metrics/registry/events.yaml` | [演员事件](#the-same-records-over-otlp)。 |韦弗，`TestEventsMatchTheRegistry` |
| `docs/metrics/substrate.yaml` | Weaver 无法掌握 Substrate 的规则。 |一个人，一个代理人 |
Weaver 仅允许 `groups` 和 `imports` 位于注册表文件的顶层，并且拒绝具有任何其他顶层密钥的文件。因此，`substrate.yaml` 位于注册表目录旁边，而不是在其中。它记录了：
* **`upstream_semconv_version`** — Substrate 借用 `error.type`、`file.name` 和 `rpc.*` 属性的上游语义约定的版本。
* **`bridged_metric_families`** — atecontroller 导出但 Substrate 未定义的指标，作为前缀。 `controller_runtime_version` 记录列表来自的控制器运行时的版本。
* **`cardinality_rules`** — 保持系列数量较小的规则。目前没有强制执行任何规则。每条规则都说明了可以执行的内容。
* **`lint_exceptions`** — 已知债务。
* **`blind_spots`** — 没有指标的子系统。在给出故障原因之前，请先阅读此列表。商店没有工具，但每个生命周期操作都使用它。
**检查不执行的操作。** Weaver 读取注册表，而不是 Go 代码。因此，如果有人将工具添加到代码而不是注册表中，或者仅在代码中重命名工具，则构建保持正确。 `weaver registry generate` 可以从注册表中生成 `internal/ateattr`，这将消除属性的差异。 `weaver registry live-check` 可以将注册表与端到端测试的遥测数据进行比较。两者都是未来的工作。
### 桥接控制器运行时指标 (atecontroller)
atecontroller 将控制器运行时的私有 Prometheus 注册表桥接到其 OTLP 读取器上，管理器仅在 `OTEL_METRICS_EXPORTER` 保持打开状态（请参阅[抓取而不是推送](#scraping-instead-of-pushing)）时在 `:8080` 上提供服务。因此，`controller_runtime_*`、`workqueue_*`、`certwatcher_*`、`rest_client_*`、`leader_election_*`、`go_*` 和 `process_*` 也会到达收集器，保留它们的 Prometheus 名称，因为它们是上游仪器，重命名它们会破坏现有的控制器运行时仪表板。
这些可用于回答控制器是否跟上，例如`workqueue_depth` 或 `workqueue_queue_duration_seconds` 上升意味着协调落后，`controller_runtime_reconcile_errors_total` 表示哪个控制器。
`docs/metrics/substrate.yaml` 将这些记录为 `bridged_metric_families` 下的前缀，而不是一次一个指标。上游库拥有名称、标签和存储桶，版本升级可以添加一个系列。注册表中的副本出现错误且没有信号。 `controller_runtime_version` 列出了列表的日期，因此凹凸有一个明显的地方可以检查。
请注意，控制器运行时在 `controller_runtime_reconcile_time_seconds`、`workqueue_queue_duration_seconds` 和 `workqueue_work_duration_seconds` 上启用本机直方图，因此这三个以 OTLP 指数直方图形式出现，而不是固定桶直方图。
从未处理过项目的队列桥接为没有正存储桶的指数直方图，Telemetry API（Cloud Monitoring OTLP 端点）在提取时会拒绝这种情况。 atecontroller 在 OTLP 推送 (`cmd/atecontroller/metrics.go`) 之前为每个此类数据点提供一个计数为 0 的正存储桶，因此空闲队列不再在每个周期内导致错误。填充不包含任何观察结果，因此其他后端不受影响。
### 刮擦而不是推挤
ateapi、atelet、atenet-router 和凭证提供程序还为其 Prometheus `/metrics` 端点上的每个工具提供服务。抓取这些端点的集群在组件上设置 `OTEL_METRICS_EXPORTER=prometheus`，因此每个系列到达后端一次。对于 `prometheus`，组件无需安装 OTLP 指标读取器并保留 Prometheus 一个；痕迹和日志不受影响。 `none` 也停止推动。凭证提供程序是抓取的例外：其 NetworkPolicy 只允许出口网关，因此没有任何东西可以抓取其 `/metrics`，并且对于 `ate-otel-config` 中的 `prometheus` 或 `none`，其指标不会让 Pod 走上任何路径。目前，`/metrics` 对每个值都保持打开状态，包括 `otlp` 和 `none`。运行状况探测器已移至 `:9091` 上自己的服务器，因此 `:9090` 仅服务于 `/metrics`；在 [#2067](https://github.com/agent-substrate/substrate/issues/2067) 中跟踪 `otlp` 和 `none` 的关闭状态。该变量采用逗号分隔的列表，其规则与 `OTEL_LOGS_EXPORTER` 相同。在ateworker 上未设置的是`otlp,prometheus` 或`otlp`。 `otlp` 保持推动，`prometheus` 或 `none` 停止推动。 ateworker 不提供 `/metrics`，因此 `prometheus` 会因未知而被跳过并带有警告，并且除非变量是 `none`，否则推送将保持开启状态。
`ate-controller` 不会将其自身的值传播到工作单元：ateworker 不提供 `/metrics` 服务，而 `none` 将使其根本不导出任何指标。要在 ateworker 上设置变量，请在 `ate-otel-config`（或控制器的 `--otel-metrics-exporter` 标志）中设置 `ATE_WORKER_OTEL_METRICS_EXPORTER`。
atecontroller 的 `:8080` 监听器跟随变量。当变量未设置或 `otlp,prometheus` 时，atecontroller 将每个指标推送到 OTLP，并且 `:8080` 为控制器运行时系列和 `ate.workerpool.*` 仪器提供服务。通过 `otlp`，atecontroller 推动每个指标并关闭 `:8080`。对于 `prometheus`，atecontroller 不会推送，`:8080` 为控制器运行时系列和 `ate.workerpool.*` 仪器提供服务。对于 `none`，atecontroller 不会推动并关闭 `:8080`。
### Prometheus 的本地指标（类集群）
对于 `kind` 集群内的本地开发，Agent Substrate 会自动在 `otel-system` 命名空间中配置 Prometheus 服务器。
要在本地探索指标：
1. **通过端口转发公开 Prometheus UI**：   
```bash
   kubectl port-forward -n otel-system svc/prometheus 9090:9090
   
```

2. **在 Web 浏览器中打开 Prometheus UI**：
 [http://localhost:9090](http://localhost:9090]
3. **查询指标**：运行 `up` 以确认每个抓取的目标已启动（每个目标一个系列，值 `1`），然后通过表达式浏览器的自动完成功能探索 `rpc_*` 系列。 **状态 > 目标** 列出已发现的 Pod。
> **注意：** 存储是短暂的 (`emptyDir`)，因此 Prometheus Pod 重新启动时指标会丢失。
> **注意：** 这个 Prometheus 并不能看到所有仪器。它会刮取注释为 `prometheus.io/scrape` 的 Pod 的 `/metrics` 端点 (`:9090`)，这些 Pod 是 `ate-api-server`、`atelet` 和 `atenet-router`。从收集器中，它仅保留计数连接器的 `substrate_*` 计数和收集器自己的 `otelcol_*` 计数器 ([`manifests/ate-install/kind/prometheus.yaml`](../../manifests/ate-install/kind/prometheus.yaml))，因此抓取的服务不会被计数两次。 ateworker（包括其 `rpc.server.call.duration`）和 atecontroller（`ate.workerpool.desired_workers`、`ate.workerpool.ready_workers` 和桥接控制器运行时系列）通过 OTLP 推送的指标到达收集器，但不会出现在此 UI 中。凭证提供者的指标也会到达收集器，但不会到达此 UI：其 pod 不带有抓取注释，并且其 NetworkPolicy 不允许抓取器。
> **路线图注释（参与者级指标）：** 上述控制平面延迟、快照性能和队列利用率工具均已到位。剩下的是参与者级别的相关性：参与者发出的遥测数据尚未携带 Substrate 注入的身份（[#853](https://github.com/agent-substrate/substrate/issues/853)、[#761](https://github.com/agent-substrate/substrate/issues/761)）。
### SLO 和警报
请参阅[SLO 和警报](slos-and-alerts.md) 页面，了解有关如何设置 SLO、基于 SLO 的警报和其他警报的建议，以确保您的部署正常运行。
---
## 3. 追踪
分布式跟踪跟踪请求通过 Agent Substrate 网关、路由器、工作容器和外部服务时的端到端流。
默认情况下，Agent Substrate 会对痕迹进行采样。每个组件以每个组件的比例（控制平面组件上 10％，atenet 路由器上 1％）根无父请求，每个组件可通过标准 `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG` 环境变量覆盖。每个组件都使用基于父级的采样器，因此客户端还可以强制端到端跟踪请求（例如通过 `--trace` 标志）。 Agent Substrate 利用 OpenTelemetry (OTel) 在调用堆栈中进行上下文传播。每个跟踪的请求都会生成一个唯一的跟踪哈希/ID，您可以使用它来检查 Jaeger 或 OpenTelemetry 跟踪后端内的详细请求生命周期和跨层次结构。请参阅[跟踪最佳实践](../dev/best-practices/tracing.md) 中的每个组件默认值表。
具有 `OTEL_TRACES_EXPORTER=none` 的组件不导出跨度。它仍然采样并传播跟踪上下文，因此其周围组件的跟踪保持完整。该变量采用逗号分隔的列表，与 `OTEL_LOGS_EXPORTER` 具有相同的规则，并且知道 `otlp`（默认）和 `none`。它不涵盖工作 Pod：在 `ate-otel-config`（或 `ate-controller` 的 `--otel-traces-exporter` 标志）中为它们设置 `ATE_WORKER_OTEL_TRACES_EXPORTER`。 aatelet 中继按原样转发ateworker 的跨度，并且不应用atelet 自己的值。
### 使用 Jaeger 进行本地跟踪（Kind Cluster）
对于 `kind` 集群内的本地开发，Agent Substrate 会自动配置本地 OpenTelemetry Collector 和 Jaeger 实例。
要在本地可视化痕迹：
1. **通过端口转发公开 Jaeger 查询 UI**：   
```bash
   kubectl port-forward -n otel-system svc/jaeger 16686:16686
   
```

2. **在 Web 浏览器中打开 Jaeger UI**：
 [http://localhost:16686](http://localhost:16686]
3. **生成跟踪**：使用 `--trace` 标志运行 CLI 命令或 API 调用，例如：   
```bash
   kubectl ate get actor -A --trace
   # or
   kubectl ate suspend actor <actor-name> -a <atespace> --trace
   
```
这种类型覆盖引脚 `ateapi` 到 `parentbased_always_on`，因此即使没有 `--trace`，API 调用也会显示；该标志还打印跟踪 ID 并强制在每一跳上进行采样。
4. **搜索和检查**：从 CLI 输出中复制打印的跟踪 ID，并将其粘贴到 Jaeger 搜索框（右上角）中，或者在 **服务** 下拉列表下选择 `ateapi`、`atelet` 或 `ateworker-gvisor`，然后单击 **查找跟踪** 以检查详细的调用堆栈、数据库事务、状态更新和工作 Pod 切换。
> ateworker 没有手动跨度 - 它唯一的工具是 gRPC 表面 `atelet` 调用上的 `otelgrpc` 拦截器。因此，它会为 Actor 生命周期操作（`suspend`、`resume`）生成一个跨度，而不会像 `kubectl ate get actor` 那样生成任何读取内容。它的采样器是基于父级的，因此每当 `ateapi` 根采样跟踪时，生命周期命令就会被端到端地跟踪到 ateworker 中，这种覆盖使之成为无条件的；每个组件的比例永远不会进入其中。要检查 ateworker 是否通过 [OTLP 中继](#the-ateworker-otlp-relay) 导出其跨度，而不是回退到直接网络出口，请检查跨度的资源属性：`ate.otlp.relay` 将设置为 `"relay"`（而不是 `"direct"`）。
> `ateapi` 跟踪其 PostgreSQL 存储。在提供采样请求时发出的每个语句都会成为 RPC 跨度下的客户端跨度，由其查询摘要（`SELECT actors`、`UPDATE workers`）命名，参数化语句位于 `db.query.text` 中，而不是参数值。当 `begin` 和 `commit` 跨度时，事务控制也会出现，因此提交延迟是可见的。存储跨度仅加入已采样的跟踪：它们遵循 `ateapi` 的采样器并且没有自己的开关，并且诸如发件箱轮询和租约维护之类的后台工作不会产生任何结果。
> **开发人员指南：** 有关在服务器或客户端中配置 OpenTelemetry 跟踪器提供程序、中间件和导出器的详细说明，请参阅 [跟踪最佳实践](../dev/best-practices/tracing.md) 指南。
---
## 4. 遥测技术的发展方向
遥测数据通过 OTLP 发送到您配置的 OpenTelemetry Collector。
> 在 Kind 中，`ateapi`、`atelet`、`ate-controller`、`atenet-router`、`atenet-egress` 和 `k8s-credential-provider` 指向 `otel-system` 中的集群内 `opentelemetry-collector`，并且控制器将端点传播到它创建的工作单元 pod，因此这些组件和工作单元的遥测数据会落在本地（`:8889` 上的 Prometheus 导出器、Jaeger UI）用于跟踪，收集器的 `debug` 导出器用于 OTLP 日志）。 Kubernetes 凭证提供程序仅发送指标，因此它不属于跟踪和 OTLP 日志的来源，并且其指标也不在 Kind Prometheus UI 中（请参阅 [有关 Kind Prometheus 的注释](#2-metrics)）。
>
> 每个组件都从共享 `ate-otel-config` ConfigMap 中读取该端点（[`manifests/ate-install/ate-otel-config.yaml`](../../manifests/ate-install/ate-otel-config.yaml)，在 [`manifests/ate-install/kind/`](../../manifests/ate-install/kind/ate-otel-config.yaml) 下使用同名的 Kind 替换）。编辑它不会重新启动使用它的 Pod — 使用 `kubectl rollout restart` 进行更改。
>
> Workers 根本不读取 ConfigMap。它们通常通过 [`atelet` 中继](#the-ateworker-otlp-relay) 导出，该中继转发到 `atelet` 自己的端点，因此重新启动 `atelet` 会将中继工作人员移动到新端点。 `ate-controller` 还在创建时将值复制到每个工作 Pod 中，以进行直接回退。该副本仅在控制器本身重新启动后才会更改，并且重新启动后会滚动每个 WorkerPool 部署，替换正在运行的工作人员及其上的参与者。
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ate-otel-config
  namespace: ate-system
data:
  OTEL_EXPORTER_OTLP_ENDPOINT: http://opentelemetry-collector.otel-system.svc:4317
  OTEL_METRIC_EXPORT_INTERVAL: "10000"
  OTEL_METRIC_EXPORT_TIMEOUT: "10000"
  OTEL_LOGS_EXPORTER: otlp
```

### ateworker OTLP 中继
ateworker 是一个不直接与收集器对话的组件。它通过 `/var/lib/ate/atelet-otlp.sock` 处的 unix 套接字导出日志、跟踪和指标，由 `atelet` 提供服务并将其转发到节点网络上的收集器 ([`internal/otlprelay`](../../internal/otlprelay))：
```
ateworker ──OTLP/gRPC over unix socket──► atelet relay ──OTLP/gRPC──► collector
```

该套接字位于已安装到两者中的 `BasePath` hostPath 中，因此不会安装任何新内容。 `atelet` 是一个 DaemonSet，因此节点上的每个 ateworker 共享一个中继，并且每个 Pod 的许多收集器连接会分解为每个节点一个。有四个因素激励它：工作 Pod 运行不受信任的代理代码，一旦直接回退被淘汰，就不再需要到收集器的出口；连接数下降； ateworker 自己的遥测技术不受其为参与者安装的透明出口重定向的影响；并且 `atelet` 的寿命比工作容器的寿命长，因此在拆卸时仍在排队的跨度不会随之丢失。
中继是尽力而为的。如果 ateworker 启动时套接字不存在（`atelet` 尚未启动、`--otlp-relay-socket=""` 或没有为中继配置转发到的收集器），ateworker 会记录该套接字并直接导出到 `OTEL_EXPORTER_OTLP_ENDPOINT`（或每个信号 `OTEL_EXPORTER_OTLP_{TRACES,METRICS,LOGS}_ENDPOINT`）。当 `atelet` 的端点使用 `https`（中继通过明文 gRPC 转发并拒绝降级）、其每个信号端点或压缩设置不一致（中继通过一个连接承载每个信号）或无法解析其 `OTEL_EXPORTER_OTLP_*_HEADERS` 时，`atelet` 会记录 `Failed to create the OTLP relay` 且不启动中继。 ateworker 仅检查套接字文件是否存在，因此早期 `atelet` 留在节点上的套接字仍会将其发送到中继：没有任何内容为套接字提供服务，并且每次导出都会因 `connection refused` 失败而不是回退。如果没有任何端点，ateworker 不会导出任何跟踪、指标或日志，而不是调用 SDK 默认 `localhost:4317`（其中没有收集器运行），并使用 `reason="no OTLP relay or endpoint"` 记录每个信号的警告。该回退是在启动时决定的，而不是每次导出时决定的，并在遥测中标记为 `ate.otlp.relay` 资源属性（`relay` 与 `direct`）。在未设置 `ate-controller` 传播端点的安装中，在其节点的中继套接字存在之前启动的 ateworker 因此不会导出任何内容，直到工作容器重新启动。
> **有关网络出口锁定的说明：** 一旦中继路径得到充分验证并且不推荐使用直接回退，计划将工作节点到收集器的出口的完整网络策略锁定作为第 2 阶段的里程碑。当回退路径保持活动状态时，工作 Pod 保留到收集器的网络出口，并且 `ate-controller` 在有一个时继续注入 `OTEL_EXPORTER_OTLP_ENDPOINT`。
对于经过验证的 ateworker 源，中继会逐字转发每个请求，而不是解码和重新导出，这使得每个 ateworker 在 Jaeger 或您的跟踪后端中拥有自己的服务，而不是被吸收到 `atelet` 中。 `ate-controller` 通过 Kubernetes Downward API 将 `k8s.pod.name`、`k8s.namespace.name`、`k8s.pod.uid`、`k8s.node.name` 和 `service.instance.id` 直接注入 `OTEL_RESOURCE_ATTRIBUTES`，无论它是否有要传播的端点；由于中继会逐字保留资源，因此即使到收集器的 TCP 连接源自 `atelet` 而不是工作节点 Pod IP（绕过对收集器端基于 IP 的 `k8sattributes` 丰富的依赖），Kubernetes 属性也保持不变。
逐字转发仅限于已知的 ateworker 来源，并拒绝使用 `PermissionDenied` 的任何其他内容。 Actor 遥测排除了以下内容：Actor 共享主机名 (`actor`) 和内部 IP，因此除非从 Actor 外部注入身份，否则它们的系列会合并 ([#761](https://github.com/agent-substrate/substrate/issues/761)) — 重写，它将与此转发器一起实现为显式重写路径。
### Actor 遥测需要出口策略
参与者自己的 OpenTelemetry SDK 不使用中继。它像任何其他出站连接一样通过网络拨打收集器，并且该连接受到 [网络出口](network-egress.md) 中描述的参与者出口锁定的约束：每个参与者 TCP 连接都被重定向到 `atunnel` 并传送到出口网关，该网关拒绝参与者的 `EgressPolicy` 不允许的任何内容。没有策略的参与者，或者没有匹配规则的策略，根本无法到达收集器。如果没有策略，或者策略的规则不包含收集器的主机名，参与者甚至无法解析收集器的名称：沙箱的 DNS 中继会回答其查询 `NXDOMAIN`，因此每次导出在连接之前都会失败。如果规则允许其他协议或端口上的主机名（例如，端口 `443` 上的 `*`），则 DNS 会解析该名称，SDK 在每个导出上看到 `Unavailable: connection reset by peer`，并且网关会记录拒绝连接的原因。
要让参与者导出，请为其提供 `http` 规则，命名收集器的服务和 OTLP 端口。它必须是 `http` 规则，而不是 `https`：OTLP/gRPC 导出器是 `4317` 上基于明文 HTTP/2 (h2c) 的 gRPC，`http` 规则承认这一点，而 OTLP/HTTP 导出器是 `4318` 上的明文 HTTP/1.1。在 Kind 上，收藏家是 `opentelemetry-collector.otel-system.svc`。无论名称如何，它都必须与主持人、演员的 `OTEL_EXPORTER_OTLP_ENDPOINT` 名称相匹配，因为该规则与请求权限相匹配。
```bash
kubectl ate create egress-policy <actor-name> -a <atespace> -f - <<'EOF'
rules:
- http:
    hostnames: ["opentelemetry-collector.otel-system.svc"]
    ports:
      numbers: [4317, 4318]
EOF
```

已经具有针对其他目的地的策略的参与者保留这些规则并获得此规则：`kubectl ate update egress-policy` 替换整个规则列表，因此将现有规则包含在清单中。 `kubectl ate get egress-policy <actor-name> -a <atespace> -o yaml` 打印当前的。
应用此方法时需要注意三件事：
* **它是针对每个参与者的。** 该策略是参与者下的一种资源，目前默认情况下没有任何应用。每个导出遥测数据的参与者都需要自己的，在该参与者之后以及恢复之前或之后不久创建。 [#1430](https://github.com/agent-substrate/substrate/issues/1430) 中请求模板级默认策略。
* **正在运行的 Actor 恢复缓慢。** 如果在 Actor 已经导出并失败时创建策略，则 SDK 的 gRPC 客户端处于重新连接退避状态，沙箱的 DNS 中继最多需要 5 秒才能注意到该策略，并且网关会缓存 `--egress-policy-cache-ttl` 丢失的策略（默认情况下为 10 秒）。预计首次成功导出会在策略出现后 45 秒到两分钟内完成。策略在开始之前就存在的参与者不会有这样的延迟。
* **收集器看到的是网关，而不是参与者。** 与收集器的 TCP 连接来自出口网关 Pod，因此通过源 IP（`k8sattributes` 处理器）丰富的收集器会使用网关的 `k8s.pod.name`、`k8s.deployment.name=atenet-egress` 和 `k8s.namespace.name` 来标记参与者的跨度和指标。演员的 `service.name` 及其放入 `OTEL_RESOURCE_ATTRIBUTES` 中的任何内容都会保留下来。如果后端需要演员的身份，请自行设置；在 [#853](https://github.com/agent-substrate/substrate/issues/853) 和 [#761](https://github.com/agent-substrate/substrate/issues/761) 中跟踪将为参与者执行此操作的基于中继的路径。
**写入 stdout 和 stderr 的日志不需要这些。** ateworker 读取工作 Pod 内容器的输出流，并将其写入 Pod 自己的 stdout，这是 [`kubectl ate logs`](#active-actor-inspection-via-cli) 和节点日志代理拾取它的地方。该路径永远不会离开网络上的沙箱，因此它不会受到出口锁定的影响，并且适用于没有任何策略的参与者。该策略仅适用于遥测，Actor 内部的 SDK 会推送自身：跟踪、指标和 OTLP 日志（如果在 Actor 中设置了 `OTEL_LOGS_EXPORTER=otlp`）。
Substrate 不会将 OTLP 配置放入参与者容器中。在ActorTemplate的容器`env`中设置`OTEL_EXPORTER_OTLP_ENDPOINT`；如果没有它，SDK 默认为 `localhost:4317`，沙箱内没有任何内容侦听，并且每个导出都会被丢弃，收集器上不会出现错误。