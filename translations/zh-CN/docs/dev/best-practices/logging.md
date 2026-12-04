# 日志记录最佳实践
本文档介绍了如何在 Substrate 组件中写入日志。它是
[指标最佳实践](metrics.md) 的日志记录对应项以及
[追踪最佳实践](tracing.md)。
有关如何读取参与者和组件日志，请参阅
[演员可观察性](../../guides/observability.md#1-logging)。
## 记录保存秘密的原型
标记为 `debug_redact` 的字段（请参阅
[API 风格指南第 12 节](../../api-style-guide.md#12-sensitive-fields-debug_redact))
当使用下面的共享处理程序的进程记录原型时，它们会被屏蔽。
该标签适用于该存储库中的每个原型，而不仅仅是公共 API：
atelet、ateworker、凭证提供程序和对象存储原型均被记录
同样的方式。
屏蔽是由 `internal/contextlogging` 中的共享日志处理程序完成的，它
`serverboot.InitLogger` 和 `InitLoggerWithWriter` 默认安装
记录器。服务器必须通过其中之一设置日志记录；一个过程
构建自己的处理程序没有任何屏蔽。如今，这些流程已经形成了自己的流程：
- `podcertcontroller`
- `atenet sdsmint`
- `boomer-worker`
处理程序屏蔽原型中的标记字段，并将其作为属性值传递
(`slog.Any("resp", resp)`)，在 `slog.Group` 内，作为
`slog.LogValuer`，或与`logger.With`结合。这涵盖了请求和
gRPC 拦截器日志的响应主体。单个字符串字段变为
`[REDACTED]`。任何其他类型的字段（字节、重复、映射、消息）是
已删除，因为没有占位符适合它。呼叫者的消息未被修改。
- 将原型记录为它自己的属性。处理程序无法看到以下原型：
 - 在切片、映射或普通 Go 结构中：`slog.Any("env", []*EnvVar{...})`；
 - 首先变成字符串。 protobuf-go 的 `String()`、`%v`、`prototext`、
 `protojson` 均以透明方式打印标记字段；
 - 包装在 `google.protobuf.Any` 中。
- 该标签仅影响该处理程序写入的日志。跨度属性、度量
 标签、错误消息和参与者事件的 OTLP 副本（由
 `internal/actorevent`) 未被屏蔽；对他们保守秘密。
- 添加或删除标签无法通过 `internal/protoredact` 中的测试，直到
 那里的标记字段列表已更新，因此更改将被视为
 决定日志可能显示的内容。
处理程序所涵盖内容的确切列表位于 `ContextHandler.Handle` 中
`internal/contextlogging`。