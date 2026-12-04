# 对象存储插件
树内对象存储插件。它通过 Unix 为 `objectstore.v1` API 提供服务
套接字作为边车：`node`在atelet旁边，移动快照文件和沙箱
资产，以及 ate-api-server 旁边的 `control`，复制并删除整个
快照。 `ATE_STORAGE_BACKEND` 选择 GCS（默认值）或 S3。参见
`docs/concepts/architecture.md` 的位置。
## GCS 上的每个参与者快照凭证
在 GCS 上，`control` 模式还提供凭证交换，当
`--exchange-listen` 已设置：节点插件呈现 JWT atelet 交给它
通过转账并接收仅限于该参与者的 GCS 访问令牌
快照前缀，可自行读写，且在其所在标签上为只读
创建自。该交换是该插件私有的，定义于
`internal/proto/objectstoreexchangepb`。
在节点侧，GCS 上的 `node` 模式拨号交换，位于
`--exchange-address` 通过 ate-api-server 服务，通过验证
`--exchange-ca-file` 和 `--exchange-server-name`。每个 `FetchSnapshot` 或
`UploadSnapshot` 在使用参与者令牌构建的存储客户端上运行。的
令牌和客户端缓存在它们获取的 JWT 下，永远不会
根据宣读的声明，至少还剩下二十分钟，所以
参与者之间的连续传输共享连接。一位客户
留下的缓存没有关闭，它的连接一旦空闲就会关闭。一个请求
GCS 拒绝使用缓存的令牌，并使用交换的令牌重试一次
重新推导，第二次拒绝是`PERMISSION_DENIED`。无转移
`actor_jwt` 在 GCS 上是 `INVALID_ARGUMENT`。 S3忽略该字段并传输
使用 Pod 自己的凭据。
JWT 是 ate-api-server 为 atelet 打造的一个 ate-api-server
`WorkerService.MintWorkerActorJwt`，观众命名为
`actor_jwt` 原场。它的形状在 `internal/actoridjwt` 中定义，并且
交易所只接受工人换演员的类型，从不接受演员自己的类型
令牌。交易所通过OpenID Connect获取发行人的公钥
在 `<issuer>/.well-known/openid-configuration` 发现，边车启动
然后当 `oidcjwt.Verifier` 刷新它们时。无法联系的发行人
与 `UNAVAILABLE` 交换失败。
颁发者的证书必须根据 CA 捆绑包进行验证
`--actor-jwt-issuer-ca-file` 名称，默认为服务 DNS 信任捆绑包。
对于主机以 `.svc` 结尾的发行者，只有该捆绑包是受信任的。对于任何
其他发行者，系统根也是可信的。当bundle发生变化时，sidecar会重新读取bundle，因此旋转的bundle
无需重启即可生效。如果重新读取失败，它将保留最后一个包
并记录警告。如果颁发者的证书在开始时未验证，则
边车退出。启动时的任何其他错误都会被记录，并且 sidecar 会提供服务并
在下一次交换时再次获取。
交易所背后的四个软件包不知道任何存储提供商，并且是一个
提供商自己的插件二进制文件重用。其余的都是这个二进制文件的。
每个提供商都可以重复使用：
- `internal/objectstoreplugin/actorauthz`：每次交换都适用的检查
 在颁发基于以下三项的证书之前。
- `internal/oidcjwt`：根据发行者发布的密钥验证 JWT。
- `internal/objectstoreplugin/actorlookup`：获取演员
 环回，拒绝重新创建的环回。
- `internal/objectstoreplugin/actorscope`：将演员的状态变成
 授予，在其自己的前缀上读写，在其标签上只读。
该二进制文件的 GCS 和 S3：
- `internal/objectstoreplugin`：背后的节点、资产和控制插件
 套接字，以及传输从 `Credentials` 接缝获取其存储客户端，
 S3 上 pod 自己的。
- `internal/proto/objectstoreexchangepb`：之间的专用线路格式
 节点和控制边车。
- `internal/objectstoreplugin/exchange`：处理程序和 `Issuer` 接口
 那是其后端之间的接缝。
- `internal/objectstoreplugin/gcsboundary`：授予凭证访问边界
 规则。
- `internal/objectstoreplugin/gcsissuer`：GCS `Issuer`、STS 交换和
 令牌缓存。
- `internal/objectstoreplugin/exchangeclient`：GCS上的节点侧，
 每个 JWT 的交换调用以及令牌和存储客户端的缓存。的
 `internal/objectstoreplugin`中的`Credentials`接口就是它的接缝。
- `cmd/objectstore-plugin`：二进制及其接线。
S3 没有发行者：它的节点插件忽略 JWT 并使用
pod 自己的凭证，并且交换在那里回答 `UNIMPLEMENTED`。一个
除了这两个之外的提供商都带来了自己的二进制文件，以及自己的交换
为其凭证、自己的发行者和存储而设计的处理程序和原型
客户。在此存储库中，它导入了四个可重用包。在它之外，
它导入 `pkg/objectstore/actorauthz`，运行相同的检查并返回
每个前缀作为以 `/` 结尾的 URI 的授权。
## 上传内存
节点插件在所有快照请求之间共享一个上传内存预算。
`--upload-memory-budget` 接受 Kubernetes 数量，默认为 `512Mi`。
上传会在分配压缩器或后端缓冲区之前等待。等待请求
通过 RPC 取消，失败的上传在完成后释放其保留
压缩和上传工作停止。
预留涵盖并行压缩输入缓冲区、排队压缩帧、
zstd 状态和存储客户端的上传缓冲区。 GCS范围上传储备
串行编码器和可恢复上传缓冲区在一起。大文件会减少它们
压缩或范围并行以适应预算；文件大小不需要适合
记忆中。稀疏格式和下载阅读器保持不变。
对于当前缓冲区大小，GCS 和 `224Mi` 的最小预算为 `384Mi`
对于S3。启动拒绝较小的值。每次上传都会保留其路径
需要：在 GCS 上，分割成范围部分的文件仅保留这些部分，稀疏
填充数据少于 `8Mi` 的文件可扩展其压缩块
缓冲到 `1Mi`，并且是一个对象，其流限制在一个请求之下
(`64Mi`) 将其前瞻缓冲区和单请求块缓冲区的大小调整为该大小
绑定而不是复合上传缓冲区。仍然有无限的流对象
保留复合上传，即使它们最终适合一个请求。
提高预算以换取更多同时上传的内存。
预算**不是进程内存限制**。 Go 运行时，垃圾正在等待
收藏、连接、下载和资产转移都需要额外的内存。
调整 sidecar 的 Kubernetes 内存请求大小以及这些成本的限制；
现有的 `128Mi` 请求对其使用没有限制。如果设置`GOMEMLIMIT`，
将余量保留在 Go 堆外部内存的容器限制以下。
仅在所有这些文件之后上传包含数据文件的清单
成功。现有的双 RPC 流程（数据，然后清单）也使用相同的
预算；清单小到足以容纳一个请求，仅保留该请求的
缓冲区。
### 验证
```sh
go test -race ./pkg/objectstorage ./internal/objectstoreplugin ./cmd/objectstore-plugin -count=2
go test ./pkg/objectstorage -run '^$' -bench '^BenchmarkConcurrentSnapshotUploads$' -benchtime=1x -count=1
```

测试涵盖十个重叠快照，每个快照有八个数据文件，已取消
服务员、源和目标失败、失败后重试、清单排序、
大量稀疏源，通过真正的 S3 上传管理器和 GCS 上传速度缓慢
作家。他们的网络对等体是模拟的；他们不需要云凭据。
该基准测试将接受所有 80 个小文件上传与共享
预算，使用停滞 20 毫秒的目的地。它对峰值堆增长进行采样
并每秒报告文件数。隔离压缩背压；它不是一个
云吞吐量或 sidecar 总驻留内存的测量。