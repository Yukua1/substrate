# OpenTelemetry Collector 最佳实践
本文档介绍如何为 Agent 部署 OpenTelemetry Collector
Kubernetes 集群中的 Substrate，以及如何将 Substrate 的组件指向
它。
有关如何*检测* Substrate 服务，请参阅
[追踪最佳实践](tracing.md)。 Substrate 发射什么以及在哪里发射
出现，请参阅[Actor 可观测性](../../guides/observability.md)。
## 可用的内容
| |拓扑 |谁在运营？
|---|---|---|
| [GKE 托管 OpenTelemetry](#gke-managed-opentelemetry-gke-only) | ClusterIP 服务背后的部署 | GKE |
| [自我管理的DaemonSet](#self-managed-daemonset) |每个节点一个收集器 |你|
| [种类](#local-development-kind) |单副本部署加 Jaeger |与 `ate-setup --kind` 捆绑 |
本指南不推荐其中一种 - 这取决于您的集群，
您的遥测量，以及谁在值班收集器。它记录了什么
每个选项及其后果。
无论您运行哪个，它都必须终止端口 **4317** 上的 OTLP/gRPC。基材
无法在 4318 上使用 HTTP 端点 — 请参阅
[约束](#constraints-you-cannot-configure-around)。
## GKE 托管 OpenTelemetry（仅限 GKE）
GKE 可以为您运行和升级收集器。参见
[GKE 托管 OpenTelemetry](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/managed-otel-gke)
获取权威文档。
在现有集群上启用它：
```bash
gcloud container clusters update CLUSTER_NAME \
    --location=LOCATION \
    --managed-otel-scope=COLLECTION_AND_INSTRUMENTATION_COMPONENTS
```

（`--managed-otel-scope=NONE` 再次禁用它。）
您可以通过以下方式联系收集者：
```
opentelemetry-collector.gke-managed-otel.svc.cluster.local:4317
```

在 GKE 上运行时，这是每个 Substrate 清单已经存在的地址
默认为，因此不需要进一步配置。遥测数据转发至
Google Cloud Observability 以及 Cloud Trace、Cloud Monitoring 中的表面
云日志记录。
**该功能处于预览阶段。**它受 Pre-GA 产品条款的约束，并且
它仅限于 GKE - 任何内容都不会转移到 EKS、AKS 或本地。
### 拓扑
托管 OTel 作为 HPA 规模的部署在一个 ClusterIP 服务（一个
集群中的每个 Pod 通过网络发送到的网关层。在 GKE 上
启用该功能的 1.36 集群有 4 个副本，HPA 范围 1-5，
目标是 80% CPU 和内存。
## 自管理 DaemonSet
每个节点一个收集器，通过 OTLP 接收**跟踪、指标和日志**。
Pod 通过 Service 到达自己节点上的收集器
`internalTrafficPolicy: Local`，保持稳定的 DNS 名称，但从不
节点外路由。
所有三个信号共享端口 4317 上的单个 OTLP 接收器 — 没有
每个信号都有单独的端口或接收器，只有单独的管道。
如果您需要代理拓扑，此清单提供了它。它的配置
反映了 GKE 自己的托管收集器中的做法 - 每个信号批处理、
内存限制器、分层 pod 关联、gRPC keepalive 和自我指标
pipeline——适用于节点本地代理和后端无关的导出器。
保存为`otel-collector-daemonset.yaml`和`kubectl apply -f`。
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: otel-system
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: opentelemetry-collector
  namespace: otel-system
---
# The k8s_attributes processor reads pod metadata to tag incoming telemetry.
# No apps/replicasets grant: k8s.deployment.name is derived from the pod's
# ownerReference, so no ReplicaSet informer is started. Add that grant if you
# extract k8s.deployment.uid or any `from: deployment` label/annotation.
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: opentelemetry-collector
rules:
- apiGroups: [""]
  resources: ["pods", "namespaces"]
  verbs: ["get", "watch", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: opentelemetry-collector
subjects:
- kind: ServiceAccount
  name: opentelemetry-collector
  namespace: otel-system
roleRef:
  kind: ClusterRole
  name: opentelemetry-collector
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: opentelemetry-collector-config
  namespace: otel-system
data:
  otel-collector-config.yaml: |
    extensions:
      health_check:
        endpoint: ${env:K8S_POD_IP}:13133

    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: ${env:K8S_POD_IP}:4317
            keepalive:
              server_parameters:
                # Reap idle connections from actor pods that have exited.
                max_connection_idle: 5m
                time: 5m
                timeout: 1m
                # Only matters if you later put a multi-replica gateway
                # behind a Service: gRPC balances at connection time, so
                # recycling connections is what redistributes load.
                max_connection_age: 10m
                max_connection_age_grace: 1m
          http:
            endpoint: ${env:K8S_POD_IP}:4318

      # Self-observability: the collector's own metrics are looped back in
      # through a dedicated receiver so they flow out via the same exporter
      # as everything else. See service::telemetry below.
      otlp/self-metrics:
        protocols:
          grpc:
            endpoint: ${env:K8S_POD_IP}:14317

    processors:
      # Shed load before the container hits its memory limit. Without this a
      # burst becomes an OOMKill, which drops everything queued.
      memory_limiter:
        check_interval: 1s
        limit_percentage: 80
        spike_limit_percentage: 10

      k8s_attributes:
        auth_type: serviceAccount
        passthrough: false
        extract:
          # k8s.deployment.name must be listed for the attribute to be set at
          # all; it is derived from the pod's ReplicaSet ownerReference by
          # trimming the pod-template-hash, which needs no ReplicaSet informer.
          metadata:
          - k8s.namespace.name
          - k8s.deployment.name
          - k8s.statefulset.name
          - k8s.daemonset.name
          - k8s.cronjob.name
          - k8s.job.name
          - k8s.replicaset.name
          - k8s.node.name
          - k8s.pod.name
          - k8s.pod.uid
          - k8s.pod.start_time
        filter:
          # Agent mode: only watch pods on this collector's own node. Without
          # this, every one of the N collectors caches metadata for the whole
          # cluster and watches every pod -- N times the API server load and
          # N times the memory. KUBE_NODE_NAME comes from the downward API
          # below.
          node_from_env_var: KUBE_NODE_NAME
          # Only running pods can be producing telemetry; skipping the rest
          # keeps the informer cache smaller still.
          fields:
          - key: status.phase
            value: Running
            op: equals
        # Layered fallback. Connection-based association is reliable here
        # precisely because the collector is node-local: the peer IP is
        # always a pod on this node. The resource-attribute sources come
        # first so a client that already knows its own identity wins.
        pod_association:
        - sources:
          - from: resource_attribute
            name: k8s.pod.ip
        - sources:
          - from: resource_attribute
            name: k8s.pod.uid
        - sources:
          - from: connection

      # Per-signal batching. Traces are small and numerous, so they batch
      # large; logs and metrics batch small to bound per-request latency and
      # payload size.
      batch/traces:
        send_batch_size: 8192
        send_batch_max_size: 8192
        timeout: 5s
      batch/metrics:
        send_batch_size: 200
        send_batch_max_size: 200
        timeout: 5s
      batch/logs:
        send_batch_size: 200
        send_batch_max_size: 200
        timeout: 5s

      # Keep only the self-metrics that answer "is the collector coping?",
      # and drop the rest before they reach your backend.
      # Keep only the self-metrics that answer "is the collector coping?".
      # filter drops what its conditions match, so the condition is negated:
      # anything NOT in the allowlist is dropped.
      filter/self-metrics:
        error_mode: ignore
        metric_conditions:
        - >-
          not IsMatch(metric.name,
          "^otelcol_(receiver_(accepted|refused)_(spans|metric_points|log_records)|exporter_(sent|send_failed)_(spans|metric_points|log_records)|exporter_queue_(size|capacity)|exporter_enqueue_failed_spans|processor_(incoming|outgoing)_items)$")

    exporters:
      # Replace with your backend. See "Choosing an exporter" below.
      debug:
        verbosity: normal

    service:
      extensions: [health_check]
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, k8s_attributes, batch/traces]
          exporters: [debug]
        metrics:
          receivers: [otlp]
          processors: [memory_limiter, k8s_attributes, batch/metrics]
          exporters: [debug]
        # Logs arrive over the same OTLP receiver on 4317 -- one port serves
        # all three signals. This pipeline carries ateapi's actor lifecycle
        # events and any workload instrumented with the OTel logs SDK; see
        # "A Note on Logs" below. Do not add a sampler or a filter to it.
        logs:
          receivers: [otlp]
          processors: [memory_limiter, k8s_attributes, batch/logs]
          exporters: [debug]
        metrics/self:
          receivers: [otlp/self-metrics]
          processors: [filter/self-metrics, k8s_attributes, batch/metrics]
          exporters: [debug]
      telemetry:
        logs:
          encoding: json
        metrics:
          level: detailed
          readers:
          - periodic:
              interval: 60000
              exporter:
                otlp:
                  protocol: grpc
                  endpoint: http://${env:K8S_POD_IP}:14317
                  insecure: true
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: opentelemetry-collector
  namespace: otel-system
  labels:
    app: opentelemetry-collector
spec:
  selector:
    matchLabels:
      app: opentelemetry-collector
  template:
    metadata:
      labels:
        app: opentelemetry-collector
    spec:
      serviceAccountName: opentelemetry-collector
      # A node with no collector pod silently blackholes telemetry under
      # internalTrafficPolicy: Local, so tolerate everything. Any tainted pool
      # that runs Substrate workloads -- a dedicated sandbox pool, for
      # instance -- would otherwise lose its actor and ateworker spans.
      tolerations:
      - operator: Exists
      containers:
      - name: otel-collector
        image: otel/opentelemetry-collector-contrib:0.153.0@sha256:93aad750175cbf1a973ae1c5886c3371f4d800f61be25cdd26870b8441ffe9fa
        args:
        - --config=/conf/otel-collector-config.yaml
        env:
        - name: K8S_POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        # Scopes k8s_attributes to this node -- see filter.node_from_env_var.
        - name: KUBE_NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        # memory_limiter's limit_percentage is read against the container's
        # cgroup limit below. GOMEMLIMIT makes the Go runtime collect more
        # aggressively before that ceiling, rather than after.
        - name: GOMEMLIMIT
          value: 400MiB
        ports:
        - name: otlp-grpc
          containerPort: 4317
        - name: otlp-http
          containerPort: 4318
        livenessProbe:
          httpGet:
            path: /
            port: 13133
        readinessProbe:
          httpGet:
            path: /
            port: 13133
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            memory: 512Mi
        volumeMounts:
        - name: config
          mountPath: /conf
      volumes:
      - name: config
        configMap:
          name: opentelemetry-collector-config
          items:
          - key: otel-collector-config.yaml
            path: otel-collector-config.yaml
---
apiVersion: v1
kind: Service
metadata:
  name: opentelemetry-collector
  namespace: otel-system
spec:
  type: ClusterIP
  # Route only to the collector on the caller's own node. This is what makes
  # the DaemonSet an agent tier rather than a load-balanced gateway.
  internalTrafficPolicy: Local
  selector:
    app: opentelemetry-collector
  ports:
  - name: otlp-grpc
    port: 4317
    targetPort: 4317
  - name: otlp-http
    port: 4318
    targetPort: 4318
```

然后将 Substrate 指向它：
```
OTEL_EXPORTER_OTLP_ENDPOINT=http://opentelemetry-collector.otel-system.svc:4317
```

### 选择出口商
清单随 `debug` 导出器一起提供，以便您可以验证交付
立即，但它只写入收集器自己的标准输出。更换它
有一个真正的后端：
- **Google Cloud** — `googlecloud`（或 `otlp` 至 `telemetry.googleapis.com:443`）
 使用 `googleclientauth` 扩展，这是管理 OTel 本身的功能
 确实）。
- **Jaeger / Tempo / 任何 OTLP 后端** — `otlp` 指向后端
 gRPC 端点。
- **Prometheus** — `prometheus` 导出器，从收集器中刮取。
### 验证交付
通过路由器发送请求，然后检查收集器：
```bash
kubectl logs -n otel-system daemonset/opentelemetry-collector | grep -A5 ResourceSpans
```

您应该看到 `service.name` 值与 Substrate 的组件匹配 —
`ateapi`、`atelet`、`atenet-router-envoy` 以及任何乐器演员。
如果您有导出 OTLP 日志的工作负载，则相同的命令会显示
`ResourceLog` 沿着跨度块。记录应携带
`k8s.pod.name` 和 `k8s.namespace.name`；如果他们不这样做，`k8s_attributes`
无法关联它们 — 检查 ClusterRole 是否已绑定。
## 将 Substrate 指向您的收集器
每个 Substrate 组件都读取标准
`OTEL_EXPORTER_OTLP_ENDPOINT` 环境变量。端点出现在
这些体现：
| File | Component |
|---|---|
| `manifests/ate-install/ate-api-server.yaml` | ateapi |
| `manifests/ate-install/ate-controller.yaml` | ate-controller |
| `manifests/ate-install/atelet.yaml` | atelet |
| `manifests/ate-install/atenet-router.yaml` | atenet-router (and, indirectly, its Envoy) |
| `benchmarking/locust/manifests/locust.yaml` | load generators |

设置变量对于每个组件就足够了。两人还露出一面旗帜
默认为它，因此您通常不需要：
`ate-controller` 的 `--otel-exporter-otlp-endpoint`，它也传播到
它创建的工作单元，以及 `atenet-router` 的
`--otlp-collector-address`，这是其 Envoy 通过 xDS 获得的。
`ateworker` 仅当其节点的 `atelet` 不服务时才使用传播端点
OTLP 继电器。当`atelet`有集电极时，它通过继电器输出，
当两者都没有时，则不输出任何内容。
与其编辑基本清单，不如使用 kustomize 覆盖
替换 `ate-otel-config` ConfigMap — 请参阅
`manifests/ate-install/kind/ate-otel-config.yaml`，该种叠加
作为一个有效的示例，列出而不是基本文件。
### 关于日志的注释
**Substrate 通过 OTLP 导出一件事：参与者事件**、ateapi 的
生命周期记录和员工的使用样本，通过
`serverboot.InitLogging`。 `OTEL_LOGS_EXPORTER=otlp` 通过 OTLP 发送它们
而不是 stdout 和 `otlp,console` 两者；只有种类覆盖设置它，以
`otlp,console` 与 `ATE_WORKER_OTEL_LOGS_EXPORTER` 一起用于
吃饭的人。参见
[OTLP 上的相同记录](../../guides/observability.md#the-same-records-over-otlp)。
其他一切都是标准输出。 `serverboot.InitLogger` 在那里写入结构化 JSON，
`ateworker` 使用 `ate.*` 元数据标签包装 actor 容器输出
在[Actor可观测性](../../guides/observability.md)中描述。 ateworker 接力
携带日志、跟踪和指标。
这些标签位于嵌套组中（`labels` 或 `logging.googleapis.com/labels`
在 GKE 上，按键将组提升为 `LogEntry.labels`）。文件日志
接收者拾取这些线希望它们作为平面记录属性，即
一条 OTTL 语句而不是对生产者进行更改：
```yaml
transform:
  log_statements:
    - merge_maps(attributes, attributes["labels"], "upsert") where attributes["labels"] != nil
```

The trace-context fields (`trace_id`, `span_id`, `trace_flags`) are already
top-level and lowercase hex, so the filelog receiver's `trace_parser` maps them
onto the log record's own trace fields with no transformation.

Those logs are collected by whatever agent already reads container stdout on
your nodes. The collector is not in that path.

日志管道还为**您的**工作负载提供服务：参与者或服务
使用 OpenTelemetry 日志 SDK 进行检测，将 OTLP 日志记录推送到
相同的端点。除了配置之外，它不需要对收集器进行任何更改。
## 您无法配置的约束
这些是 Substrate 当前导出器设置的属性
(`internal/serverboot/serverboot.go`)，不是你的收藏家的。追踪到
[#563](https://github.com/agent-substrate/substrate/issues/563)。
**TLS is not supported.** All three exporters are constructed with
`WithInsecure()` — traces, metrics, and logs alike — which overrides scheme
inference, so setting
`OTEL_EXPORTER_OTLP_ENDPOINT=https://…` does **not** produce a TLS
connection — it silently stays plaintext. Keep the collector in-cluster and
let it own the authenticated hop to your backend.

TODO：将此与其他集群内跃点的 pod 证书 mTLS 保持一致
已经使用了。
**协议固定为 gRPC。** `otlptracegrpc` 和 `otlpmetricgrpc` 是
编译进去，所以 `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` 被忽略。你的
收集器必须公开 OTLP **gRPC** 接收器，并且端点必须命名
端口 **4317**，而不是 4318 — 包括 GKE 管理的 OTel，其文档
通告 4318 HTTP 端点。
**`atenet-router` 在端点上禁用 Envoy 端跟踪 Envoy 无法
use.** Envoy 的跟踪器集群是明文 h2c，因此 `https://` 端点是
既不荣幸也不默默降级：路由器记录警告，然后转向
Envoy端追踪，并正常启动。它自己的跨度不受影响。
通过跟踪为每个入口 Envoy 关闭 xDS 控制平面
对于路由器自己的导出器来说工作正常的端点会更大
失败。
## 本地发展（种类）
`ate-setup --kind`安装一个收集器加Jaeger到
`otel-system` 命名空间 — 请参阅
`manifests/ate-install/kind/otel-collector.yaml`。这是一个单副本
部署，适合单节点类型的集群。那种
覆盖修补每个组件的 `OTEL_EXPORTER_OTLP_ENDPOINT` 以指向
它。
查看痕迹：
```bash
kubectl port-forward -n otel-system svc/jaeger 16686:16686
# then open http://localhost:16686
```

## 尺寸和注意事项
收集器自行报告。上面的 DaemonSet 配置路由其
通过专用的 `metrics/self` 管道进行自我度量，以便它们达到
与其他一切相同的后端；托管 OTel 在内部执行相同的操作。
无论拓扑如何，这些都会告诉您它正在挣扎：
|公制|意义|
|---|---|
| `otelcol_receiver_refused_spans` |收集器拒绝数据——数据已饱和 |
| `otelcol_exporter_send_failed_spans` |后端被拒绝或无法访问 |
| `otelcol_exporter_queue_size` 与 `_capacity` |队列已满——裁员迫在眉睫|
| `otelcol_processor_incoming_items` 与 `_outgoing_items` |间隙意味着处理器正在丢弃数据 |
### 体积模型
底物遥测有两个独立的速率驱动器，每一个
在不同的轴上增加。
下面的模型给出了每个驱动器的形状。它没有给出任何值：那些
随着每个版本的工具和集群的变化而变化。测量它们
使用遥测仪，按服务计数。参见
[benchmarking/observability.md](../../../benchmarking/observability.md) 为
场景阶梯。
**指标随着运行的组件数量的增加而增加**，而不是随着组件数量的增加而增加
他们所做的工作量：
```
datapoints/min ≈  nodes                  × atelet_dp
                + ateapi_replicas        × ateapi_dp
                + router_replicas        × router_dp
                + worker_pods            × worker_dp
                + instrumented_actors    × actor_dp
```

每个基质二进制文件以 SDK 默认值 60 秒推送 `PeriodicReader`，
无抖动（`newMeterProvider` 在
[`serverboot.go`](../../../internal/serverboot/serverboot.go))。因此处理
一起开始也一起推动。本学期请求率发生变化
只有少量。演员生命周期率的大幅提高使
数据点量很少。
不要假设任何术语的值。每个版本都可以添加或删除仪器，
因此，今天发送很少的组件可以稍后发送，而组件
看起来沉默的人可能并非如此。使用以下方法测量您自己的集群的术语
遥测仪表，按服务计数；看到
[基准测试/遥测/README.md](../../../benchmarking/telemetry/README.md)。
One term is a matter of configuration and not of volume: an actor container
sends telemetry only if its image has instrumentation **and** its ActorTemplate
sets an OTLP endpoint. Substrate puts no OTLP configuration in an actor
container.

**痕迹随着操作速率的增加而增加：**
```
spans/sec ≈ (actor_lifecycle_ops/sec + actor_requests/sec)
            × P(root sampled)
            × spans_per_op
```

以低采样率测量您自己的集群的 `spans_per_op`，其中没有
组件丢弃数据，然后将其保持为较高速率的常数。的
每个组件的共享随着加载使用的代码路径而移动，因此读取
它来自您运行的场景的仪表。
> [!重要]
> **使用 `ParentBased`，调用者做出根本决定。** 因为
> [#711](https://github.com/agent-substrate/substrate/pull/711) 默认值为
> 对于 `ateapi`、`atelet` 和 `ateworker-*`，`ParentBased(TraceIDRatioBased)` 为 0.1，
对于 `atenet-router` 和 Envoy，> 和 0.01。这些费率仅适用于操作
> 到达时没有 `traceparent`。发送 `traceparent` 的客户端使得
> 全链的决定，底物的默认值不适用。
> 要更改一个进程的速率，请设置 `OTEL_TRACES_SAMPLER` 并
> `OTEL_TRACES_SAMPLER_ARG`。
这些指标是具有许多组件的集群中的限制。痕迹是
限制在具有大量负载的集群中。计算较大的尺寸
二。如果收集器已满，请首先降低迹线采样率。
### 部署或 DaemonSet
用户经常询问收集器必须从什么吞吐量改变
部署到 DaemonSet。测量结果表明**吞吐量是错误的
轴**。在基板的最大演员吞吐量下，收集器使用
其内存限制和 CPU 限制的一小部分。但它停留在
`maxReplicas` 同时。使用吞吐量的规则显示出很大的
在所有这种情况下的保证金。
The variable that sets the limit is the **number of pods in the cluster**,
because of the size of the `k8sattributes` cache:

|模式|在每个实例中缓存 |当集群变大时 |
|---|---|---|
|部署| O(集群中的 Pod) |增加无限制。 HPA 无法降低它。 |
| DaemonSet，范围为节点的过滤器 | O(节点上的 Pod) |保持限制，因为节点拥有有限数量的 pod |
DaemonSet 仅当** `k8sattributes` 作用域为节点时才更好
（`filter: node_from_env_var`）。如果没有这个范围，DaemonSet 会更糟：
缓存不会按节点分片，因此每个节点都会保留一份完整的副本
集群缓存。
按以下顺序做出决定：
1. **是否需要trace-complete处理？** 尾部采样需要所有span
 一个实例中的跟踪，因此 DaemonSet 会破坏它。要保留 DaemonSet，
 在 `loadbalancingexporter` 后面添加一个网关层，用于发送所有跨度
 同一实例的一条跟踪。 `spanmetrics` 不需要这个：它读取
 每个跨度都有自己的。这种情况经常做出决定。
2. **集群中pod的数量。** 在小集群中，一个Deployment是
 更简单、更便宜。随着集群变大，缓存
 期限不断增加，直到部署没有 HPA 余量为止。测量
 每个副本的内存与 pod 数量的关系来找到这一点
 你自己的集群。
3. **每个节点的集中度**，如果某些节点持有发送的工作负载
 很多遥测。
也计算另一个方向的成本。 DaemonSet 放置一个收集器
每个节点上，每个收集器都有一个空闲内存层。因此是一个 DaemonSet
总共使用比少量部署副本更多的内存，直到
缓存项变得比该层更大。交叉点就是值
来测量。
> [!警告]
> **没有测量涵盖 DaemonSet 模式。** 以上陈述针对
> DaemonSet 是从部署模式的值推断出来的。至
> 确认它们，针对越来越多的 Pod 来测量两种模式，以及
> 比较每个实例的内存和整个集群的内存。