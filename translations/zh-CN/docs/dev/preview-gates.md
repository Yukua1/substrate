# 预览门
预览门允许新功能在发布中发布，同时保持关闭状态
默认。这为用户提供了尝试新事物的机会，但也保护了他们免受
不小心使用了我们不自信的东西。操作员启用门
明确地在服务器端，API 客户端也必须表明他们打算使用
预览功能。门为粗调开关；它们不是访问控制。
只有两种状态：一个功能要么是**预览**（门禁，关闭，除非
已启用）或 **GA**（始终开启）。没有阿尔法或贝塔。
## How a gate is enabled

Two independent switches must both be on before a request can use a gated
feature:

1. **服务器端：** 每个底层二进制文件都需要 `--preview=<gates>`，一个
 以逗号分隔的门名称列表，或全部为 `ALL`。安装与
 ate-setup 的 `preview` 设置（`ATE_PREVIEW`、`--preview=<gates>`），其中
 将相同的值传递给每个基质容器。 atecontroller 通过其
 每个 WorkerPool 的 ateworker 容器都有自己的大门。
2. **客户端：** 对 ate-api 的 gRPC 请求必须发送
 `Ate-Preview-Allowed: true` 元数据标头 (`preview.Header`)。 
`kubectl ate --preview` 发送。没有它的请求将被视为
 每个门都关着。
Substrate 自己的组件（ateleta tenet、atecontroller）调用 ate-api 与
`preview.DialOptionsWithOptIn()`，因此它们永远不会被标头阻塞
检查。 ate-setup 在使用预览门运行时会执行相同的操作。
## 添加门
在 `internal/preview/preview.go` 中声明门：
```go
const (
	GateExternalVolumes Gate = "ExternalVolumes"
	GateMyFeature       Gate = "MyFeature"
)

var realKnownGates = []Gate{
	GateExternalVolumes,
	GateMyFeature,
}
```

门应始终以大驼峰命名。
## Gating API fields

使用声明性验证标签来控制 **用户** 设置的字段
`.proto`，然后重新生成（`hack/update/codegen.sh`）：
```proto
  // +ate:preview=MyFeature
  // +k8s:ifDisabled(MyFeature)=+k8s:forbidden
  // +k8s:optional
  MyFeatureConfig my_feature = 7;
```

- `+ate:preview=<Gate>` marks the field as part of a preview feature, for
  readers and docs. It does not enforce anything.
- `+k8s:ifDisabled(<Gate>)=+k8s:forbidden` rejects the field when the gate is
  off for this request.

门状态通过 `apivalidation.MakeCreateOp(ctx)` 到达验证器
和`apivalidation.MakeUpdateOp(ctx)`。每个 `Validate*` 包装器都必须构建其
`operation.Operation` 与其中之一，而不是裸露
`operation.Operation{...}` 文字；否则，该场永远不会被门控。
未更改的值不会在更新时重新验证，因此在更新时创建的对象
门已打开，门关闭后仍可使用。
**Do not gate fields the server writes**, such as `status`. The server writes
them while doing system work, such as deleting an actor, and gating them can
leave objects that cannot be cleaned up after a gate is turned off.  This is
subtle and will require careful thinking when implementing a gated feature.

## 代码中的门控行为
对于在处理用户请求时进行的检查，请使用上下文感知形式：
```go
if !preview.IsEnabledFor(ctx, preview.GateMyFeature) {
	return nil, resources.ToAPIError(field.ErrorList{field.Forbidden(
		path, "requires the MyFeature preview gate and a client that opts in to "+
			"preview features (kubectl ate --preview, or the "+preview.Header+" header)")})
}
```

Use `preview.IsEnabled(gate)` only for checks that are about the process, not
the request, e.g. whether a component should start a feature at all.

仔细考虑当门被关闭时会发生什么，而
功能正在使用中。更喜欢保留清理路径（删除、挂起、分离）
无论门如何工作，关闭它都不会滞留
资源。
## 请求上下文和工作流程
ate-api 的 gRPC 拦截器将请求的上下文标记为选择退出，除非它
发送了标头。请求启动但在系统上运行的工作
代表不得继承该限制。每个导出的 `ActorWorkflow` 和
因此，`WorkerWorkflow` 方法开始于：
```go
ctx = preview.ContextWithOptIn(ctx)
```

`TestWorkflowsOptInToPreview` 强制执行此操作。从未去过的情境
通过拦截器（例如后台协调器）不会选择退出。
## 测试
测试带门和不带门的门控代码。
- 单元测试：`preview.InitForTest(t, "MyFeature")`，或者没有门名称
 全部关闭。当测试结束时它会恢复之前的状态。使用的测试
 它不能并行运行。
- 门机构本身的测试使用`preview.InitForTestFake`与假货
 门名称，因此它们不依赖于真实的门。
- `apivalidation` 牌桌：`assertValidate` 拿下 `want`（关门）并且
 `wantWithPreview`，由 `--preview` 值（例如 `"ALL"`）键入。
- 功能测试 (`controlapi/functionaltest`)：`setupPreviewTest` 给出
 发送标头的客户端，以及不发送标头的 `tc.noOptInClient` 客户端。 
两者都不能启用门；致电 `preview.InitForTest` 即可。
- E2E 测试：开始测试预览功能
 `e2e.RequirePreview(t, preview.GateMyFeature)`。它会跳过，除非套件
 运行时使用 `--preview` 命名该门，该门必须与
 集群安装有：
  
```shell
  hack/run-e2e-kind.sh -v -args --preview=ALL
  
```

  CI runs every e2e lane with preview gates both off and on, and requires
  `--preview` to be passed (even as empty) so a lane cannot silently skip
  every preview test.

## Graduating or removing a gate

当该功能变为 GA 或被删除时，请将门名称保留在
`realKnownGates` 一段时间，因此现有的 `--preview` 值仍然可以解析，但是
使该功能始终打开（GA）或始终关闭（删除）。然后删除
`ifDisabled` 标签、`IsEnabled`/`IsEnabledFor` 检查和 `RequirePreview`
来电。
<!-- TODO: how do we gate a new RPC method or service? -->
<!-- TODO: how do we gate a new feature in the CLI? -->