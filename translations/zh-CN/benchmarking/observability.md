# 可观察性基准测试
此页面显示了遥测基板发送的数量以及遥测的内容
OTel 收费员承担费用。
- 要进行测量，请阅读 [telemetry/README.md](telemetry/README.md)。
- 有关体积模型和收集器尺寸指南，请阅读
 [OTel收集器](../docs/dev/best-practices/otel-collector.md)。
- 此页面包含场景阶梯。
该页面没有结果。自动化将每次运行的值写入
GCS。更改后，此存储库中的结果变得不正确
采样率或仪器，然后没有读者可以看到哪个副本是
正确。
---
## 1.场景阶梯
梯子在 [automation/tests.yaml](automation/tests.yaml) 中，作为四个测试
其名字以 `observability_` 开头。每一次都是一个步骤的一次运行或
更多：
| ＃|测试|持续时间 |步骤|
|---|---|---|---|
| **S0** | `observability_s0_idle_floor` | 5m|无负载|
| **S1** | `observability_s1_user_sweep` |每一步3m |用户 5 → 10 → 15，位于 `--trace-probability 0.1` |
| **S2** | `observability_s2_sample_rate_sweep` |每一步3m | 10 个用户。采样率从 0 → 0.1 → 1.0 |
| **S3** | `observability_s3_soak` | 10m | 12个用户，S1最大的80% |
每次测试都使用`GluttonUser`，因此负载来自婴儿潮一代工人。
不要在 Python 用户类上放置梯子。 Python 和 gRPC 相互竞争
大量用户：延迟就是负载生成器的延迟，
并且运行测量的是发生器而不是底物。
一次运行的步数为 `--ladder users:duration[:trace_probability]`，即
[`locust/shapes/ladder_shape.py`](locust/shapes/ladder_shape.py) 读取。的
形状在其持续时间内保留每个步骤，然后转到下一个步骤，因此
run 提供了整个扫描，包括一个部署和一个基线。命名的步骤
概率在开始时改变采样率：该值变为
解析了 master 的选项，boomer 从 `/boomer-config` 处读取它
生成步骤更改所产生的消息。
每一步的时间不要短于 3 分钟。指标推送间隔为 60
秒。较短的步骤为每个系列提供少于三个数据点。你
然后无法区分趋势和噪音。
S1 的用户数停在 15，而不是更高的值，因为
运行池有 10 名工人。上面的步骤测量了队列的
调度程序而不是工作系统的遥测。提高 `workerCount`
走得更高的台阶。
Locust Web UI 仅用于手动检查，并且没有梯子。两个
那里适用条件。 `boomer-worker` 边车自行装载
您在表单中选择的每个用户类别。另外，表格改变了样本
婴儿潮一代工人的比率，而不是 Python 工人的比率：`locust.yaml` 给出
boomer `--master-web-port`，因此 boomer 从主机读取 `/boomer-config`
在每次生成消息时。
**通过标准。** `otelcol_receiver_refused_*` 必须为零。
`otelcol_exporter_enqueue_failed_*` 必须为零。客户端上的 `queue_full`
必须为零。收集器副本的数量必须保持在 `maxReplicas` 以下。
在S3中，收集器工作集的斜率和
`otelcol_exporter_queue_size` 必须等于零。
还检查阳性对照。 `otelcol_receiver_accepted_*`一定要多
对于每个必须发送数据的服务来说不为零。如果您不检查它，
不发送任何内容的出口商看起来与运行良好相同。
---
## 2. 未清项目
- 将每个服务的卷写入每次运行的工件。 `runner.py`
 写入蝗虫统计数据，读者仍然必须查询 Prometheus
 运行的 `substrate_*` 计数。
- 测量工作集中的收集器 CPU 和内存。请勿使用
 `kubectl top`，计算平均值并隐藏峰值。
- 记录`otelcol_receiver_accepted_*`，每个卷表为正
 控制。
- 记录CPU和内存的收集器副本数量。没有
 副本数、无容量收集器和有容量收集器
 同一张桌子的容量很大。
- 测量演员的音量。 `glutton` 模板现在设置 OTLP 端点，
 因此，演员遥测首次出现。
- 测量收集器大小指南中的 DaemonSet 配置。