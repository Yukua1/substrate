# 端到端测试
```shell
$ source .ate-dev-env.sh
$ go test -v ./internal/e2e/suites/... -args --e2e
```

## 原则
* 保持简单——使用 go test 来测试线束。
* e2e 测试在 `internal/e2e/suites/<suite>` 下进行。升级套房住在
 相反，`internal/e2e/upgrade`，因此默认运行将其排除：它会升级
 它运行的集群。 `.github/workflows/upgrade-e2e.yaml` 运行它。
* 每个套件应该使用 e2e.RunTestMain() 实现 TestMain
 * 普通单元测试将跳过 e2e 测试，除非 `--e2e` 标志
 被设置为例如`go test ./internal/e2e/suites/... -args --e2e`
* 辅助库位于 `internal/e2e` 下
* 设置和拆卸以每个组件为基础，并且组件的
 作者的责任。
## 前提条件
e2e 测试假设您设置了一个安装了 Agent Substrate 的集群
使用 `--e2e-tuning` 组件，例如通过
`go run ./cmd/ate-setup deploy ate-system --e2e-tuning --credential-provider='{"name":"k8s.io"}'`
（为本地 Kind 集群添加 `--kind`）。
出口凭证注入套件需要捆绑的提供程序，即
CI 在特使通道上安装了什么；参见 `internal/e2e/suites/egresscredinject`。
## 沙箱类
这些套件与运行时无关：针对 gVisor 和针对
microVM（kata + 云管理程序）沙箱类。 `E2E_SANDBOX_CLASS`
通过将每个灯具重新指向其变体来选择哪个——参见
`e2e.CounterFixture`、`e2e.EgressFixture` 和 `e2e.RenderFixtureManifest`
[sandbox.go](sandbox.go)。取消设置意味着 gVisor。
```shell
# gVisor (the default), against the counter and egress demos
$ hack/run-e2e-kind.sh -v -args --no-color

# microVM, against the counter-microvm and egress-microvm demos
$ E2E_SANDBOX_CLASS=microvm hack/run-e2e-kind.sh -v -args --no-color
```

microVM 通道需要首先安装其固定装置，这还需要一个节点
使用 `/dev/kvm`（`hack/create-kind-cluster.sh` 检测到一个并标记该节点）：
```shell
$ go run ./cmd/ate-setup --kind deploy demo counter-microvm # counter-microvm
$ go run ./cmd/ate-setup --kind deploy demo egress-microvm  # egress-microvm
```

少数旋钮会覆盖类默认值，主要针对以下集群：
在其他地方安装固定装置：`E2E_SUBSTRATE_TEMPLATE_ATESPACE` /
`E2E_SUBSTRATE_TEMPLATE_NAME` / `E2E_SUBSTRATE_POOL_NAMESPACE` /
`E2E_SUBSTRATE_POOL_NAME` 将柜台固定装置指向其他地方，并且
`E2E_TEMPLATE_READY_TIMEOUT` 取代了黄金快照预算（90 年代
gVisor，microVM 上的 10m，其中黄金是云管理程序冷启动 plus
检查站）。升级套件使用 `--config 运行 `ate-setup`
$E2E_ATE_SETUP_CONFIG` when it is set, and otherwise with `--kind`，其中
`E2E_ATE_SETUP_FLAGS` 取代。通过预先构建的图像记录，它可以滚动
池到工作图像的记录标签处的沙箱类。
## 设置
除了中的设置之外，安装程序还会读取这些设置
[docs/guides/operator-install.md](../../docs/guides/operator-install.md#settings)，通过相同的
标志、环境变量和配置文档通道：
* `e2e.tuning` 层 `manifests/ate-install/components/e2e` 过度控制
 平面和数据平面适用，配置短atelet快照延迟
 端到端测试运行。
* `e2e.envoyConcurrency` 设置工作线程数（`--concurrency`）
 `atenet-egress` 中的特使容器； `0` 保持清单不变。的
 [夜鹰出口基准](../../benchmarking/nighthawk-egress/README.md)
 将其设置为 `1` 以测量单 CPU Envoy 性能。
|关键|环境变量|旗帜|默认|适用于 |
|------------------------|-----------------------------|----------------------------|---------|------------|
| `e2e.envoyConcurrency` | `E2E_ATE_ENVOY_CONCURRENCY` | `--e2e-envoy-concurrency` | `0` | （全球）|
| `e2e.tuning` | `ATE_INSTALL_E2E_TUNING` | `--e2e-tuning` | `false` | （全球）|
## 预览功能
预览功能的测试从 `e2e.RequirePreview(t, preview.Gate...)` 开始，
除非 `--preview` 标志指定该门，否则它将跳过它们。需要同样的
语法为 `ATE_PREVIEW` 并且应该与集群安装的内容匹配：
```shell
$ hack/run-e2e-kind.sh -v -args --no-color --preview=ALL
```

未设置或空意味着没有门。 CI 必须通过它，即使只是作为空，所以
忘记的车道不能默默地跳过每一个预览测试；看到
[预览.go](preview.go)。
## 仅 GCS 套件
`internal/e2e/suites/snapshotcredentials` runs only against an install that
stores snapshots in GCS, which it reads from the objectstore-plugin sidecar on
ate-api-server, and skips on any other backend, such as the kind lane's
S3-compatible service. A lane that is meant to be GCS sets
`E2E_REQUIRE_GCS=true`, which turns that skip into a failure, so a lane
misconfigured as S3 cannot pass by running nothing.

## 失败后
套件仅在通过时才会删除其创建的命名空间。失败的运行
保留它们，因为失败通常是在工作单元（worker pod）内解释的
工作人员日志，对于 microVM 工作人员来说是来宾控制台尾部），并删除
命名空间带有这些 pod：
```shell
$ kubectl logs -n <kept-namespace> <worker-pod>
```

之后没有任何东西会回收它们，并且每个名称空间都拥有 WorkerPool 的价值
正在运行的 Pod，因此请在阅读完后进行清理：
```shell
$ hack/cleanup-e2e.sh   # deletes every namespace labeled ate.dev/e2e
```

## 创建一个新的测试套件
将 `testmain_test.go` 从 `internal/e2e/suites/example` 复制到您的新套件中。它将
看起来像这样：
```go
func run(m *testing.M) int {
	Setup()
	defer Teardown()
	// return allows the deferred Teardown to run.
	return e2e.RunTestMain(m)
}

func TestMain(m *testing.M) { os.Exit(run(m)) }
```

这将处理标准标志并检查运行 e2e 测试套件。