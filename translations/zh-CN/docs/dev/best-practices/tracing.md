# Tracing Best Practices

本文档概述了使用 OpenTelemetry 的 Agent Substrate 项目的跟踪最佳实践。
## 为什么我们需要追踪？
跟踪对于调试和性能优化非常重要。它允许您查看请求的处理方式以及哪里可能会很慢。
## What is Tracing?

Tracing is a way to track the flow of a request through a system. It allows you to see how long each step takes and where the bottlenecks are.

理想情况下，跟踪概述了从客户端到服务器并返回的请求的整个流程，并包括调用的所有服务。
跟踪由 **spans** 和 **trace** 组成。跨度是单个操作，跟踪是彼此相关的跨度的集合。
Span 具有开始和结束时间，并且它们可以具有提供有关操作的附加信息的属性（键值对）。
迹线有迹线ID和跨度ID，用于标识迹线和跨度。
## 追踪的工作原理
跟踪数据保存在 Golang 的上下文对象中，这允许状态通过调用堆栈传播。
当发出 HTTP 请求时，跟踪数据可能包含在 HTTP 标头中。对于 gRPC，跟踪数据包含在元数据对象中。
Otel 中间件自动处理跟踪数据的提取和注入。
服务器有一个导出服务，可以批量处理跨度并将它们推送到远程收集器进行分析。
## 实现跟踪
### 对于服务器
所有服务器都需要初始化 OpenTelemetry 导出器和跟踪器提供程序。 有关示例，请参见 `internal/serverboot.InitTracing()`（由 `cmd/ateapi/main.go` 使用）：
```go
tp, err := serverboot.InitTracing(ctx, serverboot.TracingOptions{
	ServiceName: "ateapi",
	Sampling:    serverboot.ResolveTraceSampling(ctx, serverboot.ParentRatioSampling(serverboot.ControlPlaneTraceRatio)),
})
if err != nil {
	serverboot.Fatal(ctx, "Failed to initialize tracing", err)
}
defer serverboot.ShutdownProvider("TracerProvider", tp.Shutdown)
```

`InitTracing` 注册 OTLP 导出器、资源、采样器和 TraceContext 传播器。请务必推迟关闭（如上所述），以确保跟踪器提供程序在服务器退出时正确关闭。
请注意以下重要特征：
* 我们不会验证收集器的 TLS 证书
* 我们向导出器提供服务名称，以识别哪个进程正在发出跨度
* 每个组件默认按照每个组件的比例进行采样（见下文）；带有采样跟踪上下文的客户端始终会被端到端地跟踪
 * 对于生产，出于安全目的，我们将希望控制谁/如何启用客户端强制跟踪
### Sampling defaults and overrides

采样器通过 `serverboot.ResolveTraceSampling` 解析，它在每个组件的默认值之上应用标准 `OTEL_TRACES_SAMPLER` / `OTEL_TRACES_SAMPLER_ARG` 环境变量。传递组件默认值；永远不要将原始采样器传递给提供者，因为显式采样器会使环境变量保持沉默。
|组件|默认|
|---|---|
| ateapi、atelet、ateworker-gvisor、ateworker-microvm | `parentbased_traceidratio` 0.1 |
| atenet 路由器（数据平面根）| `parentbased_traceidratio` 0.01，镜像到 Envoy 的 `RandomSampling` |
|贪吃者（基准测试）| `parentbased_always_off` |
|婴儿潮一代（基准测试）|通过 dynconfig 运行时控制，忽略环境变量 |
所有默认值都是 `ParentBased`，因此已采样到达的请求将在每一跳上保持采样状态，而明确未采样到达的请求将保持未采样状态。只有无父请求才会受到该比率的影响，无论跟踪源自哪个组件。
`ateapi` 存储遵循相同的规则，并且没有自己的开关。仅当请求已被采样时，其 pgx 跟踪器才会为每个 PostgreSQL 语句（包括 `begin` 和 `commit`）打开一个客户端范围。因此，`ateapi` 上的 `always_off` 会静默存储跨度以及其他所有内容，并且来自后台工作的语句永远不会产生任何结果。
An invalid sampler name, or a missing or unparsable ratio arg, keeps the component default and logs a warning. This deliberately diverges from the OTel SDK's own env handling, which falls back to 100% sampling on invalid input and reads a missing arg as ratio 1.0.

在代理网关模式下，数据平面根部分位于代理网关 ConfigMap 中（`randomSampling`，默认值相同为 0.01）。与 Envoy 的 `RandomSampling` 不同，它是静态配置，路由器上的 env 覆盖无法达到，因此请一起调整两者。
这些是限制离开流程的头部采样比率。根据请求结果（错误、延迟）做出的决策属于收集器管道，而不是底层二进制文件。
### Disabling tracing (perf/load tests)

在被测组件上设置 `OTEL_TRACES_SAMPLER=always_off`（对于工作人员，通过控制器的 `--otel-traces-sampler` 标志）。在负载生成器下，`parentbased_always_off` 是不够的：boomer 和 locust 发送比率采样的跟踪上下文，并且基于父级的采样器尊重它。或者将生成器的 `trace_probability` 设置为 0 并保留服务器。在 kind 上，还覆盖 ateapi 的 `parentbased_always_on` 引脚。
您的服务器的 YAML 清单需要设置 `OTEL_EXPORTER_OTLP_ENDPOINT`，以便
导出器知道将跨度推到哪里。不要对其进行硬编码——使用共享的
`ate-otel-config` ConfigMap 通过 `envFrom`，因此您的服务器跟随收集器
无论部署到哪个环境的地址：
```yaml
      containers:
        - name: ateapi
          image: ko://go.ate.dev/substrate/cmd/ateapi
          ports:
            - containerPort: 443
          # Supplies OTEL_EXPORTER_OTLP_ENDPOINT (and, on kind, the metric
          # export tunables) for every control plane component.
          envFrom:
            - configMapRef:
                name: ate-otel-config
```

ConfigMap 定义在
[`manifests/ate-install/ate-otel-config.yaml`](../../../manifests/ate-install/ate-otel-config.yaml)
对于 GKE，用同名替换
[`manifests/ate-install/kind/ate-otel-config.yaml`](../../../manifests/ate-install/kind/ate-otel-config.yaml)
指向集群内收集器。编辑其中任何一个都不会重新启动
消耗它的豆荚；使用 `kubectl rollout restart` 跟踪更改。
有关如何部署该收集器（GKE 托管选项、自我管理的 DaemonSet 以及 Substrate 可以与哪些端点通信的限制），请参阅 [OpenTelemetry Collector 最佳实践](otel-collector.md)。
#### gRPC 服务器
实现 gRPC 服务器时，您应该包含以下中间件来处理跟踪：
```go
server := grpc.NewServer(
    grpc.StatsHandler(otelgrpc.NewServerHandler())
)
```

#### HTTP 服务器
实现 HTTP 服务器时，您应该使用 `otelhttp.NewHandler` 包装根多路复用器：
```go
tracedMux := otelhttp.NewHandler(
    mux,
    "/",
)
```

虽然此模型确保所有请求都符合跟踪条件，但它不会将请求的性质添加到范围中。因此，您应该在处理程序中创建一个范围来捕获请求的性质：
```go
tracer := otel.Tracer("my-server-name")

func someHandler(w http.ResponseWriter, r *http.Request) {
  ctx, span := tracer.Start(r.Context(), "operationIdentifier")
  defer span.End()
  // ... rest of your handler
}
```

#### 子跨度
如果您想提供服务器内部工作的可见性，您可以随时创建子跨度：
```go
tracer := otel.Tracer("my-package-name")

func someFunc(ctx context.Context) {
  ctx, span := tracer.Start(ctx, "operationIdentifier")
  defer span.End()
}
```

### For Clients

客户端不需要实例化导出器，但他们应该提供包括在内的选项
跟踪请求中的元数据，使用户能够启动跟踪。
#### 戈兰
与服务器一样，跟踪器提供程序必须初始化并关闭，但不需要导出程序。当未请求跟踪时，不安装任何内容：具有 `NeverSample` 采样器的提供程序将注入显式未采样的跟踪上下文，该上下文将下游的每个 `ParentBased` 服务器采样器固定为不采样并破坏服务器端比率。当 OTel 全局变量保留为 noop 时，不会注入任何上下文，并且服务器本身会根 据跟踪。
```go
func initTracing(ctx context.Context, enabled bool) (*sdktrace.TracerProvider, error) {
	if !enabled {
		return nil, nil
	}

	res, err := resource.New(ctx,
		resource.WithAttributes(
			semconv.UserAgentOriginal("my-client-name"),
		),
	)
	if err != nil {
		return nil, fmt.Errorf("failed to create resource: %w", err)
	}

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithResource(res),
		sdktrace.WithSampler(sdktrace.AlwaysSample()),
	)
	otel.SetTracerProvider(tp)
	otel.SetTextMapPropagator(propagation.TraceContext{})

	return tp, nil
}
```

如果你的服务器同时也是客户端，则这一步是多余的，可以省略。
请注意，我们在此处设置 UserAgentOriginal 属性是因为我们假设这是面向用户的客户端。
如果这是系统服务，我们必须设置 ServiceName 属性。
##### gRPC 客户端
使用 gRPC 客户端时，请包含统计处理程序：
```go
clientConn, err := grpc.NewClient(
    serverAddr,
    grpc.WithStatsHandler(otelgrpc.NewClientHandler()),
)
```

##### HTTP 客户端
对于 HTTP 客户端，将 Otel 的传输包装器添加到您的传输中：
```go
client := &http.Client{
  Transport: otelhttp.NewTransport(http.DefaultTransport),
}
```

#### Python
就像 Go 一样，必须初始化提供程序（请注意，因为 Python 仅
用于负载测试，我们使用基于概率的跟踪）：
```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.sampling import TraceIdRatioBased
from opentelemetry.sdk.resources import SERVICE_NAME, Resource
from opentelemetry.propagate import set_global_textmap, inject
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

def init_tracing(probability: float = 1.0):
  sampler = TraceIdRatioBased(probability)
  resource = Resource(attributes={
      SERVICE_NAME: "my-locust-service"
  })
  provider = TracerProvider(sampler=sampler, resource=resource)

  trace.set_tracer_provider(provider)
  set_global_textmap(TraceContextTextMapPropagator())
```

##### gRPC 客户端
使用 gRPC 客户端时，只需实例化一个跨度并注入标头，将它们作为元数据发送：
```python
from opentelemetry import trace
from opentelemetry.propagate import inject

tracer = trace.get_tracer("my-service")

def call_with_trace(stub, method, request):
  with tracer.start_as_current_span("operationIdentifier") as span:
    headers = {}
    inject(headers)
    metadata = list(headers.items())
    response = stub.GetActor(
        ateapi_pb2.GetActorRequest(actor_ref=ateapi_pb2.ActorRef(atespace="default", name="my-actor")),
        metadata=metadata
    )
```

##### HTTP 客户端
对于 HTTP 客户端，实例化一个跨度并将标头注入到 HTTP 请求中：
```python
from opentelemetry import trace
from opentelemetry.propagate import inject

tracer = trace.get_tracer("my-service")

def call_with_trace(stub, method, request):
  with tracer.start_as_current_span("operationIdentifier") as span:
    headers = {}
    inject(headers)
    response = requests.get(
        "http://example.com",
        headers=headers
    )
```
