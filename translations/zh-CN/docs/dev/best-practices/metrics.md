# 指标最佳实践
本文档解释了如何向 Substrate 组件添加指标：
选择的乐器、如何命名、它可能带有哪些标签、如何书写
去吧，怎么测试，怎么注册。它是指标对应的
[追踪最佳实践](tracing.md)。
如果您有，请先阅读[演员可观察性](../../guides/observability.md#2-metrics)
不是：它解释了已经存在的内容以及如何使用注册表。这个
文档是关于添加到它的。
## 何时添加指标，何时不添加
当有人**聚合**值时添加一个指标：比率、比率、
百分位数、结果计数、车队总数。缓存命中率、每阶段
延迟分布和队列深度是指标。
当问题涉及**一个参与者**时，请勿添加指标。演员身份是
禁止使用度量标签（请参阅[标签](#labels-and-cardinality)），因此度量
无法回答“演员X花了多长时间”。写入结构化日志记录
改为`ateattr.ActorLogAttrs`； atelet中的`Restore timing breakdown`是
模型。指标和日志记录不是替代品：atelet 为
恢复，舰队视图的直方图和每个演员视图的记录。
不要为一次性或启动事实（配置值、版本）添加指标。
将其放在启动时的日志行或资源上。
## 清单
每个公关指标都有这些部分。审稿人对每一项进行检查。
1. 该工具在Go against an Injected `metric.Meter`中定义，nil-safe，
 带有 `metric.WithUnit` 和 `metric.WithDescription`。
2. `internal/ateattr`中每个标签键都是一个常量，每个标签值
 要么来自那里定义的有界集合，要么命名一个运算符创建的
 对象（模板、池），如[标签规则](#labels-and-cardinality)
 允许。
3. 单元测试通过 `ManualReader` 收集仪器并断言
 每个系列的名称、单位、仪器种类和标签集。
4. 仪器和任何新属性都在
 `docs/metrics/registry/metrics.yaml`、`hack/verify/metrics.sh` 通过。
5. 如果该指标有注册表无法容纳的规则，或者它关闭的盲点，
 `docs/metrics/substrate.yaml` 已更新。
6. `docs/guides/observability.md` 中的指标表有一行。
## 选择仪器
|你想知道|仪器|去构造函数 |树中的示例 |
|---|---|---|---|
|某件事发生了多少次及其发生率 |专柜| `Int64Counter` | `ate.imagecache.requests` (`internal/imagecache/metrics.go`) |
|作为分布，每次出现的时间有多长或有多大 |直方图| `Float64Histogram`（秒）、`Int64Histogram`（字节）| `ate.actor.restore.duration` (`cmd/atelet/metrics.go`)、`atelet.snapshot.size` (`cmd/atelet/main.go`) |
|现在存在多少东西，通过加减法进行计数 |增减计数器 | `Int64ObservableUpDownCounter`（您可以在收集时枚举它们），`Int64UpDownCounter`（您拥有增量；罕见）| `ate.workerpool.workers` (`cmd/ateapi/internal/controlapi/metrics.go`) |
|您可以读取和写下的表盘，无需添加或减去任何内容 |仪表| `Int64ObservableGauge` / `Float64ObservableGauge` | `ate.actor.stats.memory.working_set` (`cmd/atelet/statspoller.go`) |
经验法则：
* **更喜欢“存在多少”的可观察形式。** 可观察回调
 在收集时读取真相（缓存、映射），因此丢失了减量
 不能漂移值，并且从源中消失的组
 从导出中消失。当变化时使用同步UpDownCounter
 位于请求路径上，并且一系列在之后保留其最后的值
 最终的减量是可以接受的，因为路由器的停放请求计数
 确实；当您要镜像数据时，请使用可观察形式
 您已经拥有的结构。
* **UpDownCounter 或仪表：您是在计数还是在读取表盘？**
 UpDownCounter 是一个你自己保存的计数：某事开始，你加一；
 结束了，你减一。 `ate.workerpool.workers` 是其中之一，因为 ateapi
 分配和释放每个工人，因此是负责记录的人。一个
 仪表是您读取的刻度盘：内存工作集是沙箱报告的内容
 当atelet轮询它时（gVisor上的cgroup，microVM上的来宾代理），
 每个模板写下来。问“我是通过
 加减法，还是看？”答案就是仪器。 
仪表板后来如何聚合数字并没有纳入其中。的
 type 是对管道的关于数据点是什么的承诺，并且
 Rollups 和 Actor Relay 会在不检查的情况下执行该承诺。
* **请勿在成功计数器旁边添加失败计数器。** 一台仪器，
 `error.type` 出现故障；没有钥匙就意味着成功。参见
 [报告失败](#reporting-failures)。
* **一个直方图，多个阶段**，而不是每个阶段一个直方图，当
 这些阶段共享尺寸。 `ate.actor.restore.duration`携带
 `ate.snapshot.phase` 作为标签，因此各个阶段位于一张图表上。
## 命名
* 仪器名称为点号和小写字母：`ate.<subsystem>.<noun>` 表示
 基板范围概念（`ate.actor.crashes`、`ate.imagecache.requests`），或
 `<component>.<subsystem>.<noun>` 当度量与组件自身有关时
 力学（`atenet.router.parking.active`、`atelet.snapshot.size`）。当在
 怀疑，`ate.*`：以组件开头的名称将指标与该组件联系起来
 二进制，并且来自第二个组件的相同测量结果需要第二个
 名字。
* 命名测量的事物，而不是聚合。 `duration`、`size`、`requests`、
 `workers`。该单位位于仪器的单位字段和每个导出器中
 以自己的方式呈现它：Prometheus 导出器在种类上附加 `_seconds`，
 `_bytes` 和 `_total`，而 Cloud Monitoring 保留 OpenTelemetry 名称
 并仅附加 `_bucket`、`_count` 和 `_sum`（随附的仪表板
 查询`atelet.snapshot.size_bucket`）。不放置单位或聚合
 名称，否则一个后端会显示两次。
* 使用上游语义约定度量（如果存在）及其名称
 （`rpc.server.call.duration` 原样来自 `otelgrpc`）。当上游有
 形状而非概念，以 `ate.*` 名称镜像形状：
 `ate.workerpool.desired_workers` 和 `ate.workerpool.ready_workers` 紧随其后
 `k8s.deployment.desired_pods` 和 `k8s.deployment.available_pods`，两个
 仪器而不是由国家标记的仪器，因为所需的加上准备好的是
 不是一个总和。
* 遵循上游属性模式（如果存在）：`*.operation.name`，
 `*.duration`、`error.type`。逐字重用上游属性而不是
 将其别名为 `ate.*`（`error.type` 和 `file.name` 按原样使用）。
* 属于子系统的标签密钥以子系统为根
 (`ate.imagecache.outcome`)，不在 `actor` 下，当每个演员共享
 它描述的东西。
## 单位和桶
使用 UCUM 单位，与树的其余部分使用的单位相同：
|数量 |单位|走价值|
|---|---|---|
|时间 | `s` | `time.Since(start).Seconds()` 为 `float64` |
|尺寸| `By` | `int64` 字节 |
|计数一件事|大括号中的 `{thing}`：`{request}`、`{worker}`、`{crash}` | `int64` |
|比率| `1`（UCUM；树中还没有仪器使用它）| `float64` |
记录秒数，而不是毫秒，即使是快速路径：桶携带
分辨率和跨仪器的混合单元破坏了每个仪表板
彼此分开。
每个直方图都设置明确的存储桶边界。 SDK 默认值（`0, 5, 10,
25 … 10000`) 被选择为毫秒，并且对于记录在中的值来说是错误的
秒：零到五秒之间的所有内容都会落入一个桶中。选择边界
涵盖了你所看到的两端，并在评论中写下
结束了这些。当数量相当时，重复使用现有的集合：
|数量 |树中使用的边界 |
|---|---|
|生命周期操作 | `0.005 … 30` (`cmd/ateapi/internal/controlapi/metrics.go`) |
|调度程序步骤| `0.0005 … 5`（同一文件）|
|快照阶段| `0.005 … 60`（`cmd/atelet/metrics.go`、`snapshotPhaseBuckets`）|
|请求等待| `0.001 … 60` (`cmd/atenet/internal/router/ingress/metrics.go`) |
|大小（以字节为单位）| `1e6 … 1e10` (`cmd/atelet/main.go`) |
|一小部分（工人）| `0, 1, 2, 3, 5, 10, 20, 50, 100, 250` (`cmd/ateapi/internal/scheduling/metrics.go`) |
注册表项重复 `annotations.substrate.buckets` 下的边界
这样读者就可以在没有代码的情况下找到它们。
## 标签和基数
规则位于 `cardinality_rules` 下的 `docs/metrics/substrate.yaml` 中。的
每个新指标都满足：
* **无演员身份。** `ate.actor.name`、`ate.actor.uid`、`ate.atespace`、
 `ate.actor.version` 和 `ate.actor.container.name` 绝不是公制标签。 
它们属于跨度和日志记录。这是保持系列的规则
 计数与曾经存在过的演员数量无关。
* **有界或目录范围。** 每个 `ate.*` 标签都是枚举
 使用固定值列表，或命名操作员创建的对象（模板，
 一个水池）。指标标签上的任何内容都不是来自请求负载、错误
 消息、主机名或路径。
* **在生产者处标准化。** 当一个值从线路或从
 文件没有经过验证，在记录之前将其映射到有界集：
 `ateattr.NormalizeSandboxClass`、`ateattr.NormalizeOperationName`、
 `ateattr.SnapshotFidelityValue`。无法识别的值报告 `unknown`，从不
 原始字符串。
* **省略一个你不知道的标签，而不是将其清空。** 一份简历
 在工人被挑选之前失败没有池；池密钥不存在，不存在
 `""`。对于这种情况，`ateattr.WorkerPoolAttributes` 返回 nil。
* **配对钥匙一起旅行。** `ate.workerpool.namespace` 带有
 `ate.workerpool.name`。使用返回该对的 `ateattr` 帮助程序。
每个标签键都是 `internal/ateattr/ateattr.go` 中的常量，并且每个
有界值集是它旁边的一组常量。一个度量从来没有
本地声明 `attribute.Key("...")`；唯一能做到这一点的仪器
路由器的停车 `outcome` 标签，早于规则并记录在
`substrate.yaml` 中的 `lint_exceptions`。将键及其值添加到 `ateattr`
第一；然后注册表项和代码通过构造一致。
添加标签之前，询问仪表板按什么分组。没人会贴的标签
分组或过滤乘以系列计数毫无意义。三四个
标签是典型的；恢复直方图，最多的，有八个，还有几个
是有条件的。
SDK 强制执行硬性限制：每个仪器 2000 个不同的属性集，
每个读者持有（`OTEL_GO_X_CARDINALITY_LIMIT` 改变它；未设置意味着 2000）。
除此之外，每一个新组合都被折叠成一个系列，仅携带
`otel.metric.overflow=true`，默默地。乘以标签的价值计数
并将产品保持在该水平以下。该限制适用于一个进程内部，因此
atelet 上的每个模板标签受一个节点托管的模板限制，而不是
集群。
## 报告失败
一件乐器承载着成功和失败。成功是缺乏
失败密钥，`error.type`：在 RPC 边界，它保存 gRPC 状态代码
(`status.Code(err).String()`)，如 `ate.actor.lifecycle.operation.duration`
确实如此。它也适合一组有界的协议状态，如
`ate.imagecache.requests` 使用 HTTP 代码和 `_OTHER` 的允许列表
对于其他一切。
将因失败而放弃的调用者分开：`context.Canceled` 和
`context.DeadlineExceeded` 是他们自己的结果（`cancelled`，`timeout`）
结果标签，而不是 `error`。并记录它们：取消的拉动仍在运行。
将请求上下文按原样传递给 `Add` 和 `Record`，无论是否取消。的
SDK从不检查`ctx.Err()`，因此不会丢失任何内容；它唯一读到的东西
上下文中的 是跨度，因此示例可以指向采样的迹线。
## 编写 Go
### 形状
将包中的工具放入一个 `metrics.go` 持有中：工具名称
常量、仪器结构、采用 `metric.Meter` 的构造函数、
以及未导出的 `record*` 方法，这些方法是零安全的。 `internal/imagecache`,
`cmd/atelet`和`cmd/ateapi/internal/controlapi`遵循这个形状。
```go
const requestsMetric = "ate.snapshotcache.requests"

// Instruments holds the snapshot cache's instruments. A nil *Instruments is a
// valid no-op, so call sites need no guard.
type Instruments struct {
	requests metric.Int64Counter
}

func NewInstruments(meter metric.Meter) (*Instruments, error) {
	requests, err := meter.Int64Counter(
		requestsMetric,
		metric.WithUnit("{request}"),
		metric.WithDescription("Number of snapshot lookups in the node-local snapshot cache, by outcome."),
	)
	if err != nil {
		return nil, fmt.Errorf("create %s counter: %w", requestsMetric, err)
	}
	return &Instruments{requests: requests}, nil
}

// recordRequest counts one lookup. kind is known before the lookup starts, so
// the label is present on every outcome, which is what lets the registry mark
// it required. failureOutcome and errorType are the same two helpers as in
// internal/imagecache/metrics.go.
func (i *Instruments) recordRequest(ctx context.Context, kind, outcome string, err error) {
	if i == nil || i.requests == nil {
		return
	}
	if err != nil {
		outcome = failureOutcome(err)
	}
	attrs := []attribute.KeyValue{
		ateattr.SnapshotCacheOutcomeKey.String(outcome),
		ateattr.SnapshotKindKey.String(kind),
	}
	if outcome == ateattr.SnapshotCacheOutcomeError {
		attrs = append(attrs, ateattr.ErrorTypeKey.String(errorType(err)))
	}
	i.requests.Add(ctx, 1, metric.WithAttributes(attrs...))
}
```

零安全很重要：测试、基准测试和无度量部署构建
没有仪器的子系统，并且调用站点保持无条件。
注册表标记 `required` 的每个标签都必须在每条路径上设置
记录方法。这里 `kind` 是一个参数而不是派生的东西
事后，所以一次失误、一次击中和一次失败都会带来它。如果一个标签只是
在某些路径上已知，在注册表中将其标记为 `conditionally_required` 并省略
影响到其他人；不要将其发射为空。
### 获取仪表
将meter作为依赖；不要在库深处调用 `otel.Meter`
包。二进制文件的 `main` 传入 `otel.Meter("<component>")`，其中
组件名称作为范围（`"atelet"`、`"ateapi"`、`"atecontroller"`）：
* 带有选项结构的包添加了 `WithMeter(metric.Meter) Option`
 （`internal/imagecache`）。
* 在 `main` 中构建一次的包需要在其中构建 `*Instruments`
 （`cmd/atelet`）。
仪表提供程序本身每个二进制文件设置一次
`serverboot.InitMetrics`（Prometheus阅读器加OTLP推送），
`serverboot.InitMetricsBridged`（使用国外 Prometheus 注册表进行 OTLP 推送
桥接到它，或者单独在 `OTEL_METRICS_EXPORTER=prometheus` 下的注册表，
以及是否提供服务； atecontroller），或`serverboot.InitMetricsPushOnlyVia`
（仅限 OTLP 推送，当给定一个时，通过 atelet 中继；ateworker）。
新组件调用其中之一并推迟 `ShutdownProvider`；一个新的包裹
在现有组件内部不添加任何内容。
### 可观测仪器
对于可以在收集时枚举的值，请注册回调，而不是
而不是跟踪增量。这是尺寸仪器
[工作示例](#worked-example-a-node-local-snapshot-cache)：
```go
const sizeMetric = "ate.snapshotcache.size"

// The cache owns its index and the bytes per kind partition it, so this is
// an UpDownCounter and not a gauge; observable, because the index is the
// truth to read at collection time.
size, err := meter.Int64ObservableUpDownCounter(sizeMetric,
	metric.WithUnit("By"),
	metric.WithDescription("Bytes of snapshots held in the node-local cache, by snapshot kind."))
...
_, err = meter.RegisterCallback(func(_ context.Context, o metric.Observer) error {
	for kind, n := range cache.bytesByKind() {
		o.ObserveInt64(size, n, metric.WithAttributes(ateattr.SnapshotKindKey.String(kind)))
	}
	return nil
}, size)
```

来自ateapi中`RegisterWorkerCount`的两个习惯：如果源不可用，
返回 nil 并且在本周期中不观察任何内容，而不是观察零；和种子
警报所依赖的系列具有明确的零，因此“没有闲置工人”是
`0`并不是一个缺失的系列。来自来源所知道的种子。 ateapi 学习一个
池及其工作人员的沙箱类，因此没有 `Worker` 或其
工人没有报告班级没有零系列。的
`docs/guides/observability.md` 的 `ate.workerpool.workers` 部分给出
允许两者的查询。
尽可能保持回调便宜且无锁。它在每个集合上运行
（实物上每 10 秒，生产中每 60 秒）以及每次 Prometheus 刮擦。
统计轮询器发布带有原子指针的预先计算的快照和
回调仅读取它。
## 测试
通过`ManualReader`进行测试；从未通过全球提供商，这使得
测试顺序相关并阻止 `t.Parallel`。中的模式
`cmd/atelet/metrics_test.go` 和 `internal/imagecache/metrics_test.go`：
```go
func newTestInstruments(t *testing.T) (*Instruments, *sdkmetric.ManualReader) {
	t.Helper()
	reader := sdkmetric.NewManualReader()
	mp := sdkmetric.NewMeterProvider(sdkmetric.WithReader(reader))
	inst, err := NewInstruments(mp.Meter("atelet"))
	if err != nil {
		t.Fatalf("NewInstruments: %v", err)
	}
	return inst, reader
}
```

然后 `reader.Collect(ctx, &rm)` 并步行 `rm.ScopeMetrics[*].Metrics` 找到
仪器的名称。断言：
* **名称**和**单位**（此处的拼写错误会默默地破坏每个仪表板）；
* **数据类型**（对于 `metricdata.Sum[int64]` 和 `IsMonotonic` 为 true
 计数器，`metricdata.Histogram[float64]` 用于持续时间直方图，a
 `Gauge` 为仪表）；
* **每个系列的标签集**，包括当标签不存在时
 应该是（成功时 `error.type`，分配之前的池对）；
* **值归一化**：未知线值变为 `unknown`，a
 取消的呼叫显示为 `cancelled` 而不是 `error`。
测试保持基数有限的行为，而不仅仅是快乐路径。的
图像缓存测试提供具有未列出状态和断言的注册表错误
`_OTHER`。
一旦指标存在于实物上，e2e 指标套件
(`internal/e2e/suites/metrics`) 可以断言它通过抓取到达了收集器
收集器的 Prometheus 端点 (`e2e.ScrapeCollectorMetrics`)。将其添加到
套件检查的列表，当它是操作员将发出警报的指标时。
## 注册它
### `docs/metrics/registry/metrics.yaml`
注册表是一个 [OpenTelemetry Weaver](https://github.com/open-telemetry/weaver)
语义约定注册表和唯一权威的底物列表
发出。两种进入方式：
**一个属性**，在其子系统的 `attribute_group` 中，每个
作为会员所允许的价值。在 `registry.ate.imagecache` 旁边放置一个新组：
```yaml
  - id: registry.ate.snapshotcache
    type: attribute_group
    brief: >
      The labels of the snapshot cache on the node. The key starts with the name
      of the subsystem and not with actor: every actor on the node shares it.
    attributes:
      - id: ate.snapshotcache.outcome
        stability: development
        brief: >
          The result of one snapshot lookup. Calculate the hit ratio as
          hit / (hit + miss). Do not put the failures or the stopped lookups in
          the denominator.
        type:
          members:
            - id: hit
              stability: development
              value: hit
              brief: The node holds the snapshot.
            - id: miss
              stability: development
              value: miss
              brief: The lookup must download the snapshot.
            - id: error
              stability: development
              value: error
              brief: The lookup failed. Only this outcome has an error.type key.
            - id: cancelled
              stability: development
              value: cancelled
              brief: The caller stopped the lookup.
            - id: timeout
              stability: development
              value: timeout
              brief: The time limit of the caller ended.
```

**一个指标**，在其组件部分：
```yaml
  - id: metric.ate.snapshotcache.requests
    type: metric
    metric_name: ate.snapshotcache.requests
    instrument: counter
    unit: "{request}"
    stability: development
    brief: The number of snapshot lookups in the snapshot cache on the node, by outcome.
    note: >
      A miss causes a download. Thus the hit ratio of a node is an early sign
      of the resume time.
    annotations:
      substrate:
        emitted_by: [atelet]
        golden_signals: [latency, errors]
        code_anchor: cmd/atelet/internal/snapshotcache/metrics.go
        cuj: Resumes became slower on one node. Does the snapshot cache miss?
    attributes:
      - ref: ate.snapshotcache.outcome
        requirement_level: required
      - ref: ate.snapshot.kind
        requirement_level: required
      - ref: error.type
        requirement_level:
          conditionally_required: The outcome is error.
```

`annotations.substrate` 块是基板自己的，Weaver 传递它
通过：`emitted_by` 命名二进制文件，`code_anchor` 命名创建的文件
仪器，`cuj` 操作员用它回答的问题，
`golden_signals` 它服务于四个黄金信号中的哪一个（`latency`，
`traffic`、`errors`、`saturation`；列出每一个适用的，所以仪表板
作者可以在不阅读每个简介的情况下找到饱和度工具），并且
`buckets` 直方图边界。填写所有适用字段，包括
`buckets` 为直方图；注册表的读者不需要该代码。
已存在的属性（`ate.template.name`、`ate.snapshot.kind`、
`error.type`) 与 `ref:` 一起引用，而不是重新定义。
标记标签 `conditionally_required` 并说明何时，而不是 `required`，如果
代码在某些路径上省略了它。
然后运行检查 CI 运行：
```sh
hack/verify/metrics.sh      # local weaver only if it is exactly v0.25.1 (another version is an error), else the pinned image via docker
```

### `docs/metrics/substrate.yaml`
当指标关闭列出的 `blind_spot` 时更新此文件（删除
条目），当它有一条 Weaver 无法表达的规则时（将其添加到
`cardinality_rules` 可以强制执行它），或者当它故意时
打破约定（添加 `lint_exceptions` 条目并说明原因）。
### `docs/guides/observability.md`
在“2. Metrics”下的指标表中添加一行：名称、发射组件、
仪器类型，以及用标签列表说明其测量内容的一句话。如果
标签语义需要的不仅仅是一个句子（就像快照标签所做的那样），添加
表格下方的一小段而不是增加行。
## 工作示例：节点本地快照缓存
快照下载前面的一个缓存，在atelet中，想回答：是缓存
帮助，失败的成本是多少，以及它可以容纳多少磁盘。那就是
四件乐器，而不是一件：
|问题 |仪器|标签|
|---|---|---|
|有帮助吗？ | `ate.snapshotcache.requests` 计数器，按结果 | `ate.snapshotcache.outcome`、`ate.snapshot.kind`、`error.type` 出现错误 |
|错过会付出什么代价？ | `ate.snapshotcache.fill.duration` 直方图，秒，与 `cmd/atelet/metrics.go` 中的 `snapshotPhaseBuckets` 相同的边界（未导出，因此复制或提升它）| `ate.snapshot.kind`、`ate.template.atespace`、`ate.template.name`，故障时的故障对 |
|它能容纳多少？ | `ate.snapshotcache.size` 可观察的 UpDownCounter，字节（缓存拥有其总分区和类型分区，因此不是计量表），加上 `ate.snapshotcache.evictions` 计数器 | `ate.snapshot.kind`；驱逐还带有 `ate.snapshotcache.eviction.reason` 枚举（`capacity`、`ttl`、`explicit`）|
故意**不是**标签：快照名称或摘要（每个
actor，无界）、对象存储 URL（路径）、actor。每个演员
“这个演员的简历命中了哪个快照”问题是一个日志记录
恢复路径上的 `ateattr.ActorLogAttrs`，其中 `Restore timing breakdown`
已经活了。
步骤，按顺序：
1. 在`internal/ateattr/ateattr.go`中：`SnapshotCacheOutcomeKey`，
 `SnapshotCacheEvictionReasonKey`，以及它们的值常数。重复利用
 `SnapshotKindKey`、`TemplateAtespaceKey`、`TemplateNameKey`、`ErrorTypeKey`、
 `FailureAttributes`。
2. `cmd/atelet/internal/snapshotcache/metrics.go`（一个二进制文件使用的包
 位于 `cmd/<binary>/internal/` 下）：`Instruments` 结构体、构造函数
 针对 `metric.Meter`、nil-safe `record*` 方法，大小回调
 在现有锁下读取缓存的索引。
3. `cmd/atelet/main.go`：使用 `otel.Meter("atelet")` 构建仪器并
 将它们传递到缓存中。
4、`cmd/atelet/internal/snapshotcache/metrics_test.go`：`ManualReader`；先失后中
 测试，仅在 `error` 上断言 `error.type` 的故障测试，驱逐
 每个原因的测试，插入和逐出后的大小测试。
5. `docs/metrics/registry/metrics.yaml`：`registry.ate.snapshotcache`
 属性组和四个度量条目； `hack/verify/metrics.sh`。
6. `docs/metrics/substrate.yaml`：没什么可补充的。规模和驱逐
 仪器附带缓存，因此启动时没有盲点；的
 `image cache cost and eviction`条目存在图像缓存的间隙，不
 这个的。
7. `docs/guides/observability.md`：表中四行，上一段
 结果语义。