# 代码布局
本文档解释了该存储库的顶级目录结构和
代码所在位置背后的基本原理。当不确定在哪里放置新的
文件，请先阅读此内容。
## 顶级目录
```
substrate/
├── api/          # Public APIs: protos and CRD types, one directory per API and version
├── cmd/          # Binary entry points (one subdirectory per binary)
├── internal/     # Shared Go packages, not importable outside this module
├── pkg/          # Shared Go packages, intentionally importable by external users
├── docs/         # Design documents and developer guides
├── hack/         # Scripts used during development, CI, and cluster management
├── manifests/    # Kubernetes manifests for deploying Substrate
├── demos/        # Self-contained demo applications
├── benchmarking/ # Load testing tools and workloads
├── tools/        # Standalone Go tools (runnable with `go run ./tools/<name>`)
└── bin/          # Vendored or pinned tool binaries (e.g. protoc)
```

## 决策规则
### `pkg/` vs `internal/`
**`pkg/`** 适用于具有外部 API 合约的 Go 包 - 用户或
第三方工具可以直接从
`go.ate.dev/substrate/pkg/...`。将包放在这里会发出信号
对向后兼容性和可发现性的承诺。
**`internal/`** 适用于在多个二进制文件之间共享的 Go 包
在此模块内，但不属于任何外部 API 的一部分。 Go 工具链
强制 `go.ate.dev/substrate` 之外的任何内容都不能导入
这些。
> **谨慎使用 `pkg/`。** 一旦项目达到 GA，任何导出类型，
> `pkg/` 中的函数或字段受到兼容性保证 —
> 删除或重命名它对于外部消费者来说是一个重大变化。更喜欢
> 将新代码保留在 `internal/` 中，直到其 API 稳定为止。酒吧为
> 添加到 `pkg/` 的是：“我相信外部用户需要导入它，并且我
> 准备无限期地维护其 API。”
### `api/`
公共 API，每个 API 和版本一个目录：`api/<name>/<version>`，以及
`api/infra/k8s/<group>/<version>` 适用于 CRD 类型。
|目录 |应用程序接口 |
|---|---|
| `api/ateapi/v1` |控制平面 gRPC API |
| `api/credprovider/v1` |凭证提供者插件 gRPC API |
| `api/objectstore/v1` |对象存储插件 gRPC API |
| `api/infra/k8s/ate/v1` | Kubernetes CRD 类型，组 `ate.dev` |
每个 `.proto` 都位于其生成的 Go 旁边。原型包是
`substrate.<name>.<version>`。 Go 包以 API 命名，如下所示
`package ateapi`，因此导入不需要别名。 CRD 类型遵循 Kubernetes
改为约定：`package v1`，导入为 `atev1`。一个新版本
API 进入旧目录旁边的新目录。
### 插件
Core 保留每个插件 API 的参考实现，例如
Kubernetes Secrets 凭证提供者。我们用它们来开发和测试
`kind` 上的基板。
任何人都可以实现插件 API 并运行自己的插件。我们还主办
中的额外实施
[代理-基板-插件](https://github.com/agent-substrate-plugins)
组织，须经底层维护者批准。这些进口
仅substrate的公共`api/`和`pkg/`包，并且每个存储库都被命名
对于它实现的插件 API，然后是它的后端，如下所示
[credprovider-gcp-secret-manager](https://github.com/agent-substrate-plugins/credprovider-gcp-secret-manager)。
### `cmd/<binary>/`
`cmd/` 的每个子目录对应一个已编译的二进制文件：
|目录 |二进制/目的|
|----------------------------------|--------------------------------------------------------------------------------|
| `cmd/ateapi` |控制平面 API 服务器 (gRPC) |
| `cmd/atecontroller` | WorkerPools（和网络/出口资源）的 Kubernetes 控制器 |
| `cmd/atelet` |节点管理器（DaemonSet）|
| `cmd/atenet` |网络代理/Envoy 外部处理服务器 |
| `cmd/ateworker-gvisor` | Pod 内 gVisor 容器映像入口点 |
| `cmd/ateworker-microvm` | In-pod kata + cloud-hypervisor microVM 容器镜像入口点 |
| `cmd/kubectl-ate` |用于与 Substrate 交互的 `kubectl` 插件 |
| `cmd/podcertcontroller` |颁发 pod TLS 证书的控制器 |
每个 `cmd/<binary>/` 包含：
- `main.go` — 入口点，保持精简（标志解析、接线、信号处理）
- `internal/` — 该二进制文件私有的包； **不**与其他二进制文件共享
如果一个包仅由一个二进制文件使用，请将其放在 `cmd/<binary>/internal/` 下。
如果两个或多个二进制文件共享一个包，请将其移至 `internal/`（或 `pkg/`，如果
外部消费者也需要它）。
### `hack/`
人类脚本：设置开发环境、运行验证器、生成
代码，管理集群。 `hack/` 中的任何内容都不会作为 Go 包导入。更喜欢
shell 脚本在这里；对于更复杂的自动化，请在 `tools/` 中放置一个 Go 工具。
### `tools/`
用 Go 编写的开发/CI 工具。这些是构建时或
操作工具是存储库的一部分但未编译到任何
发送二进制文件。示例：`tools/junittool` 检查 CI 测试运行是否已写入
JUnit 结果。
每个工具必须有自己专用的 `go.mod`（和 `go.sum`）。
### `manifests/`
用于部署 Substrate 组件的 Kubernetes YAML。
### `demos/`
示例应用程序展示了如何在 Agent Substrate 上构建。
### `benchmarking/`
负载测试工具和基准工作负载。
## 安置清单
添加新的 Go 包时，询问：
1. **是否仅由一个二进制文件使用？** → `cmd/<binary>/internal/<pkg>`
2. **它是否被多个二进制文件共享但不适合外部导入？** → `internal/<pkg>`
3. **是否是故意向外部用户公开的API？** → `pkg/<pkg>`
4. **它是公共API，还是protobuf生成的包？**
 - 公共 gRPC API → `api/<name>/<version>`
 - Kubernetes CRD 类型 → `api/infra/k8s/<group>/<version>`
 - 内部 gRPC API（atelet、ateworker）→ `internal/proto/<name>`
5. **它是脚本还是开发工具？** → `hack/` (shell) 或 `tools/<name>` (Go)