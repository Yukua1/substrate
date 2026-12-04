<!--
版权所有 2026 The Agent Substrate 作者
根据 Apache 许可证 2.0 版（“许可证”）获得许可；
除非遵守许可证，否则您不得使用此文件。
您可以在以下位置获取许可证副本：
http://www.apache.org/licenses/LICENSE-2.0
除非适用法律要求或书面同意，否则软件
根据许可证分发是在“按原样”基础上分发的，
不提供任何类型的明示或暗示的保证或条件。
请参阅许可证以了解特定语言的管理权限和
许可证下的限制。
-->
# 遥测仪
仪表测量遥测基板发送的量以及哪个组件
发送它。
托管收集器仅将其自身指标发送到 Cloud Monitoring，并且
没有给出每个来源的数据。因此 [`meter.yaml`](meter.yaml) 是第二个
按 `service.name` 计算跨度和数据点的收集器。仪表
是一个 tee：它对数据进行计数，然后将其发送到托管收集器，因此
托管收集器保留运行的负载。
有关先决条件和场景阶梯，请阅读
[可观察性.md](../observability.md)。对于体积模型，请阅读
[OTel收集器](../../docs/dev/best-practices/otel-collector.md)。
## 进行测量
安装仪表，然后向其发送控制平面：
```bash
kubectl apply -f benchmarking/telemetry/meter.yaml

METER=http://telemetry-meter.benchmarking.svc.cluster.local:4317

go run ./cmd/ate-setup deploy ate-system \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/benchmarking/sa/default \
  --otlp-endpoint "${METER}"
```

`--otlp-endpoint` 修补 `ate-otel-config` ConfigMap 并重新启动
读取它的工作负载。对于 `ateapi`、`ate-controller`、`ateapi`、`ate-controller`、一个补丁就足够了
`atelet`、`atenet-router`、`atenet-egress` 和 `k8s-credential-provider`，
因为每个人都是通过`envFrom`来读取ConfigMap的。 `ate-controller`也
将值复制到它创建的工作 Pod。
演员容器不同。 Substrate 中没有放置 OTLP 配置
他们，因此他们使用 ActorTemplate 的 `env`：
```bash
./benchmarking/workloads/deploy.sh --deploy
```

如果没有 `--otlp-endpoint`，脚本会从
`ate-otel-config` 配置映射。上面的步骤已经改变了ConfigMap，
因此，参与者跟随控制平面到达仪表。给`--otlp-endpoint`
只是将参与者发送到与控制平面不同的地址。
将负载生成器保留在常用的收集器上。如果不这样做，仪表就会计数
负载生成器的遥测作为来自基板的遥测。
## 在一个同类集群上
请勿将仪表安装在实物上。那里的收藏家是我们的，因此
[`manifests/ate-install/kind/otel-collector.yaml`](../../manifests/ate-install/kind/otel-collector.yaml)
持有相同的计数连接器并给出相同的两个计数。前方一米处
它会增加一个跳跃并且测量不到任何新的东西。该仪表仅适用于 GKE，
其中托管收集器无法容纳连接器。
`ate-setup --kind` 安装了收集器和 Prometheus，因此
kind 集群不需要其他步骤：
```bash
kubectl port-forward -n otel-system svc/prometheus 9090:9090
```

下面的查询是相同的。三项不同：
- 普罗米修斯和收集器位于 `otel-system`，而不是 `benchmarking`。
- 不给`--otlp-endpoint`。 `ate-otel-config` ConfigMap 已经命名的类型
 收集器，`benchmarking/workloads/deploy.sh` 读取 ConfigMap，
 因此，演员遵循没有旗帜的控制平面。
- ConfigMap 类型将 `OTEL_METRIC_EXPORT_INTERVAL` 设置为 10 秒，而不是
 GKE 60 年代。因此 `[1m]` 的范围就足够了。
`monitoring.yaml` 和 cAdvisor 适用于 GKE。一种簇测量体积
only：它的收集器是没有HPA的单个副本，并且是一个节点的内存
是机器的内存，因此成本数字不会转化为实际成本
集群。
## 读取数字
[`monitoring.yaml`](../monitoring.yaml)刮米。读取数值
通过普罗米修斯。不要手动比较原始刮痕。
```bash
kubectl apply -f benchmarking/monitoring.yaml
kubectl port-forward -n benchmarking svc/prometheus 9090:9090
```

|寻找|查询 |
|---|---|
|每个服务的跨度/秒| `sum by (service_name) (rate(substrate_spans_total[5m]))` |
|每项服务的数据点/分钟 | `60 * sum by (service_name) (rate(substrate_datapoints_total[5m]))` |
|如果数据到达| `sum(rate(otelcol_receiver_accepted_spans[5m]))` |
|如果收集器拒绝了数据 | `sum(rate(otelcol_receiver_refused_spans[5m]))` |
|如果计数下降了一系列 | `sum(otelcol_deltatocumulative_datapoints{error="limit"})` |
|距离流量限制有多近？ `otelcol_deltatocumulative_streams_tracked / otelcol_deltatocumulative_streams_limit` |
将范围保持在 60 秒推送间隔的三倍或以上。 `[5m]` 不错
默认。小于 3m 的范围会产生噪音。
始终读取最后四个计数器。报告零流量的服务不会给出
数据本身：`accepted` 必须大于零，`refused` 必须为零
对于同一个窗口。如果不是，零表明数据没有
到达，并不是说服务没有发送数据。
最后两个计数器涵盖了 `max_streams` 的不同故障。计数
Connector将资源复制到每个count，serverboot给每个进程
它自己的 `service.instance.id`，因此一个进程为每个进程保存一个流
计数。超出限制 `deltatocumulative` 会丢弃每个新流且没有日志
线，该系列留下了痕迹。然后音量读数很低并且没有任何声音
报告错误。丢弃的计数必须为零，并且比率必须保持低于
1、进行全窗口运行。
## 仪表是一个 T 恤
仪表对遥测数据进行计数，然后将其发送到托管收集器。
因此，一次运行给出了两种测量结果：每项服务的体积，来自
来自托管收集器的仪表和负载成本。
```promql
max_over_time(
  container_memory_working_set_bytes{namespace="gke-managed-otel", container!=""}[5m]
)
```

使用内存的工作集。 `kubectl top` 读取指标服务器，其中
计算其自己窗口的平均值并隐藏短峰值。工作中
set 是 OOM Killer 使用的值。将工作集除以
`container_spec_memory_limit_bytes` 获取正在使用的限制的分数。
记录CPU和内存的副本数。所管理的
收集器是 HPA 规模的部署。如果没有副本数量，
处于最大副本数量的收集器和具有大量余量的收集器
同一张桌子。
### 开球的三个条件
**托管收集器将遥测归因于仪表。**它适用
`k8sattributes` 与 `from: connection`，现在每个转发的项目都来自
仪表吊舱。卷和 CPU 保持正确，但按分组进行查询
托管端的 pod 则不然。按资源中的 `service.name` 进行分组，
跳跃后保持正确。
**负载的形状发生变化。**通常许多进程各自保留一个
与托管收集器的连接。对于发球台，有一个发送者，并且
较大批量。因此总数是正确的，但分布在
副本则不然，连接粘性的影响消失了。
**米可以成为极限。**它是一个复制品。添加自己的计数器
通过标准：
```promql
sum(rate(otelcol_receiver_refused_spans[5m]))              # must be 0
sum(rate(otelcol_exporter_sent_spans[5m]))                 # must be more than 0
max_over_time(otelcol_exporter_queue_size[5m])             # must stay level
absent(otelcol_exporter_sent_spans)                        # must give no result
sum(otelcol_deltatocumulative_datapoints{error="limit"})   # must be 0
otelcol_deltatocumulative_streams_tracked
  / otelcol_deltatocumulative_streams_limit                # must stay below 1
```

请勿单独使用 `otelcol_exporter_send_failed_spans`。默认
`retry_on_failure.max_elapsed_time` 为 5 分钟，因此导出器重试
算作失败之前的那段时间。提供数据的仪表看起来是正确的
一小步的长度。队列的深度立即移动，因此
这是需要注意的信号。 `absent()` 捕获不同的条件，其中
仪表什么也没报告。
如果电表流失数据，则数量和成本均不正确，并且
两个错误互相隐藏。
[`meter.yaml`](meter.yaml) 中的 `memory_limiter` 和 `GOMEMLIMIT` 保持一米
达到其内存限制拒绝数据，因此可见
`otelcol_receiver_refused_*`，而不是被内核停止。举起
较大运行的容器限制：限制器使用百分比并遵循它，
但 `GOMEMLIMIT` 是绝对值，需要新值。
要制作仪表终端，请删除其中的两个前向管道
[`meter.yaml`](meter.yaml)。使用终端仪表进行长时间浸泡，以保持
云监控中的遥测。托管收集器的资源值
则属闲藏者，不可录之。
## 客户端掉落计数器
仪表显示到达的数据。它没有显示数据
客户端掉线了。打开SDK中的检测：
```bash
kubectl set env -n ate-system deployment/ate-api-server OTEL_GO_X_OBSERVABILITY=true
```

在工艺上刮`:9090/metrics`。该端点是 Prometheus 读取器
不使用 OTLP 路径。因此，它在期间继续运行
它测量的拥塞。
|公制|演出 |
|---|---|
| `otel_sdk_span_started_total{otel_span_parent_origin,otel_span_sampling_result}` |根跨度和继承跨度的示例决策 |
| `otel_sdk_processor_span_processed_total{error_type="queue_full"}` |客户端删除的跨度 |
| `otel_sdk_processor_span_queue_size` 与 `_capacity` |跌幅开始前的保证金 |
如果没有跌幅计数器，客户的损失看起来与
稳定的高原。
该标志是实验性的。它位于 `sdk/internal/x` 中，因此名称
当您升级 SDK 时，指标可能会发生变化。每次之后再次检查名称
升级。
## 移除仪表
```bash
go run ./cmd/ate-setup deploy ate-system \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/benchmarking/sa/default
./benchmarking/workloads/deploy.sh --deploy
kubectl delete -f benchmarking/telemetry/meter.yaml
```

当您不给出时，这两个脚本将返回到默认端点
`--otlp-endpoint`。