# Third_party/kata — 供应的 kata 容器源
源复制自 [kata-containers](https://github.com/kata-containers/kata-containers)
并由 `cmd/ateworker-microvm` 使用。该目录下的上游`LICENSE`涵盖
其下的一切。
- **上游：** github.com/kata-containers/kata-containers
- **版本：** 标签 `3.31.0`。 microVM 演示的运行时资产跟踪较新的 kata
 （参见`cmd/ate-setup/internal/steps/microvm.go` `defaultKataVersion`，目前为`4.3.1`）；四个
 供应的 `.proto` 文件在 `3.31.0` 和 `4.3.1` 之间字节相同（已验证
 2026-10-23），所以生成的Go不需要重新供应商。
- **许可证：** Apache-2.0 — `./LICENSE` 是逐字的上游许可证（镜像到
 `LICENSES/third_party/kata/LICENSE` 由 `hack/update/licenses.sh`)；每个文件
 版权标头（HyperHQ、Ant Group、Intel、Databricks）逐字保留在
 每个源文件。
## agentpb — kata-agent ttrpc protobufs
kata-agent 协议缓冲区 API 的副本，用于通过 ttrpc 驱动 kata-agent
当 ateworker 启动来宾时。
- **路径：** `src/libs/protocols/protos/{agent,oci,types,csi}.proto`
`.proto` 文件与 3.31.0 版本的字节相同，除了一行：
`option go_package` 被重新指向该包的导入路径，因此生成的 Go
落在树上。
### 为什么是副本而不是模块依赖
kata-containers 是一个大模块；将其添加到 `go.mod` 以使用少量消息
类型会将一个沉重的、不相关的依赖关系树拉入主模块。我们反而
供应商只提供这四个 `.proto` 文件及其生成的 Go.
### Generated code

`*.pb.go` 文件是用 `protoc-gen-go v1.36.11-devel` 生成的，
`protoc v4.25.3`（请参阅每个文件的标头）。故意**不**生成
ttrpc 服务存根：`internal/kata/agentclient.go` 通过字符串方法调用代理
通过 `ttrpc.Client.Call(ctx, "grpc.AgentService", "<Method>", req, resp)` 命名，所以仅
需要消息类型。
### RPCs actually used

ateworker 驱动 `AgentService` 的一小部分：
`CreateSandbox`、`CreateContainer`、`CloseStdin`、`StartContainer`、`SignalProcess`、
`WaitProcess`、`StatsContainer`、`ReseedRandomDev`、`UpdateInterface`、`UpdateRoutes`、
`AddARPNeighbors`、`ReadStdout`、`ReadStderr`。
### 再生
1.检查匹配的kata-containers标签并复制
 `src/libs/protocols/protos/{agent,oci,types,csi}.proto` 变为 `agentpb/`。
2. 将每个 `option go_package` 设置为
 `go.ate.dev/substrate/cmd/ateworker-microvm/internal/third_party/kata/agentpb;agentpb`。
3.使用`protoc --go_out=...`（protoc-gen-go）重新生成，与上面的版本匹配。