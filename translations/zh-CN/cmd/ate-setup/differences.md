# ate-setup 与安装 shell 脚本
`ate-setup` 是 `hack/install-ate.sh` 的 Go 端口，七个
它来源的 `hack/install-demo-*.sh` 脚本、`hack/setup-csi-*-kind.sh` 和
`hack/install-microvm-deps.sh`。
港口已经取代了它们。 `hack/install-ate.sh` 和演示、CSI 和
microVM 资产脚本已删除。请参阅 [`commands.md`](commands.md) 了解
命令。
本文档涵盖了端口的设计决策，针对外壳它
更换。对于此处未列出的任何内容，该端口旨在
行为保留。
## 故意改变什么
这些被视为合同并准确复制：
- **步骤日志行。** `log.Step` 打印相同的青色 `[step]: name` 和
 相同的步骤名称（`deploy_ate_system`、`create_api_server_env_vars`、
 `demo-counter_deploy`），这样 CI 日志抓取器就可以继续工作。
- **清单排序。** 应用目录是非递归和词法的，如
 `kubectl apply -f <dir>` 是。 `delete_ate_system` 取决于该订购
 shell 注释指出了特定的文件名危险，所以
 `kube.LoadPath` 保留它。
- **覆盖选择。** `steps.SystemOverlay` 与
 `render_ate_system_manifests` 计算的种类 × 路由器
 嵌套 `if`，包括渲染 `base` 的普通 GKE 安装
 kustomization 而不是原始目录，这将重新应用
 podcertificate-controller 并撤消其 size10 标志和工作人员计数。
- **超时。** 60 秒命名空间，60 秒推出（`--rollout-timeout` /
 `ATE_INSTALL_ROLLOUT_TIMEOUT`，如脚本中所示），120 秒
 podcertificate-controller 和 CSI 等待在那里修复的脚本，300 秒
 信任捆绑包（两者共享一个截止日期），300 秒演示。 
`--rollout-timeout` 现在也达到了 120 秒和 300 秒的等待时间，但它没有
 在 shell 中，但仅当它通过时： `Config.WaitTimeout` 离开每个
 否则，该站点将保持其历史价值，因此 60 年代的默认值无法缩短
 缓慢的引导路径。
- **渲染字节。** `authentication.yaml` 被修剪掉其尾随换行符
 因为外壳将其内置于 `$(...)` 内部，从而剥离了它们。安装中
 通过 shell 安装的集群不得重写 ConfigMap。
- **ko 的 ldflags.** shell 脚本标记为 `-X=<version pkg>.Version=$(git
 描述 --tags --always --dirty)`; `ko.Runner.ldflags` 计算相同的
 字符串。
## 执行模型
| |壳 | ate-设置 |
|---|---|---|
|每次运行的操作数 |许多，每个标志一个，按命令行顺序 |恰好是一个子命令 |
|论证错误 |在先前的操作已经运行之后，调度循环到达标志时检测到 |在任何运行之前被 cobra 拒绝 |
|值标志 |预先扫描，以便它们可以出现在任何地方 |位置、每个命令、标准标志解析 |
|配置|环境变量（`ATE_INSTALL_KIND`，`ATE_ATENET_DATAPLANE`，`KUBECTL_CONTEXT`，...）|标志，环境变量仍然被视为默认值 |
|存储库根 | `git rev-parse --show-toplevel`，然后 `cd` |步行至`go.mod`；没有 `chdir`，所有路径绝对 |
每次运行一个操作的变化是最明显的：通过的一行
`--deploy-ate-system --deploy-demo-counter` 变成两个 `ate-setup` 调用。
现在，无效输入在任何集群突变之前都会失败。 `--atenet-dataplane=nginx`
曾经被预扫描验证通过捕获； `--worker-count 0` 不是
在 microvm 之后从 `deploy_locust.sh` 内部完全捕获并浮出水面
依赖项已经安装。 `--setup-csi` 的检查方式相同：
在参数验证期间，未知驱动程序被拒绝
甚至加载配置，并且 `--setup-csi=hostpath` 针对集群
在 `deploy ate-system` 安装任何东西之前，is not Kind 被拒绝。
`.ate-dev-env.sh` 仍然是通过 bash 获取的——开发人员的文件可以包含
任意 shell - 但它的变量然后在进程下分层
环境和旗帜，而不是批发出口。
## 外部二进制文件
完全删除：**kubectl**、**kubectl kustomize**、**jq**、**openssl**、
**sed**、**base64**、**grep**、**make** 和 `go run ./cmd/kubectl-ate`。
仍然需要，以及为什么：
|二进制|用于 |
|---|---|
| `ko` |构建和发布图像（仅限 `ko resolve`）；不与 `--image-repo` 一起使用 |
| `go` |定位固定的 `ko` 工具，与 `hack/run-tool.sh` 完全相同；不与 `--image-repo` 一起使用 |
| `git` | `git describe`版本印章传递给ko；不与 `--image-repo` 一起使用 |
| `docker` | kind CSI 设置（`docker exec` 到节点中），将 microVM 资产暂存到 Kind 的 `rustfs` 中，以及 claude-code- Multiplex 工作负载构建 |
| `gcloud` |在 GKE 上暂存 microVM 资产时，GKE `get-credentials`（当设置 `PROJECT_ID` 且未给出上下文时）和 `gcloud storage` |
| `bash` |采购`.ate-dev-env.sh` |
仍然会调用一个 shell 脚本而不是重新实现，因为它
协调基准图像构建和 Locust 堆栈部署：
`benchmarking/deploy_locust.sh`。它接收 `Config.ScriptEnv()`，其中
重建 shell 安装程序将导出到的环境，并且
前面是 `deploy`/`delete benchmarks`。
microVM 资产组件（`kata-static` `.tar.zst` 提取和
`cloud-hypervisor` 下载），对象存储暂存（Kind 上的 `rustfs`，
GKE 上的 `<BUCKET_NAME>-assets`）和 `microvm` `SandboxConfig` 现在适用于
作为 `deploy ate-system`（和 `deploy sandboxconfig`）的一部分。
`ko` 不再被要求应用任何内容。脚本运行 `run_ko apply`，其中
让 ko shell 到 kubectl 并强制使用尴尬的 `-- --context=` 特殊情况
（仅 `apply`/`create`/`delete`/`run` 在 `--` 之后接受参数；`resolve` 拒绝
他们）。现在 ko 只解析，并且生成的清单通过
客户去。
## 图片来源
shell 安装程序只有一个：从结账中构建每个图像
`ko` 并将其推送到 `KO_DOCKER_REPO`。这仍然是默认值
不变。 `--image-repo` 添加了第二个，其中没有任何内容。
无论哪种方式，清单都带有 `ko://<import path>` 引用。配`--image-repo`
每个在 `images.Components` 中查找并重写为
`<repo>/<base of the import path>:<tag>`，这是ko自己的
`--base-import-paths` 命名，发布图像也是如此
已发布 — `ateapi`、`atelet`、`atenet`、`ateworker-gvisor` 等。
`--image-tag` 提供标签。两者都需要另一个：一个带有
不会删除任何要从中提取的存储库，从而留下来自源的构建
看起来像发布标签名称。
然后，重写的引用保留该标签并添加它命名的摘要，如下所示
`<repo>/<image>:<tag>@sha256:...`，这是 ko 自己生产的形状
标记发布。解析摘要是每个图像的一个 HEAD 请求，缓存用于
安装，因此 `--image-repo` 需要从任何地方读取注册表
`ate-setup` 不仅仅从集群运行。它不是可选的：
ActorTemplate 的容器图像和图像卷的引用各自携带
CEL 规则 `self.contains('@')`，因此未固定的参考文献会被录取拒绝
并且每个演示都无法部署。
Pinning 还提供了一个预建安装，`ko` 安装的属性是免费的，
之后移动的标签不能改变正在运行的内容。
重写是文本式的，一次一个标记。
无论出现在哪里，引用都会被替换，因此代码不需要列出引用的列表
字段保存图像 — CRD 规范中的 `workerImage:` 与其他规范一样被重写 —
并且应用的清单仅在图像中与签入的 YAML 不同
参考文献。
每个参考文献都必须在列表中。模块路径之外的引用，一
携带未扩展的 `${PLACEHOLDER}`，并且命名一个未扩展的包
可安装的所有文件都以同样的方式失败 - 命名每个未映射的引用时出现错误
一次，而不是无法拉取的图像到达集群并失败
二十分钟后`ImagePullBackOff`。匹配整个参考文献而不是
替换列出的内容是使这一点成立的原因：扩展的参考
否则列出的包将继承其映像。 `images.Components` 已选中
与测试的真实清单相反，因此添加组件会导致测试失败
而不是安装——尽管只有列表是这样检查的。此次发布的还有
在与其余图像相同的存储库和标签下发布新图像，以及
在此之前，安装必须构建它或从注册表中获取它
持有它。
发布 `images.ReleaseComponents` 和
`images.ReleaseDockerfileImages`，两个白名单：仅发布图像
一旦它被添加到其中，那么 `images.Components` 中就有一个新条目
不会被发布，直到有人故意添加它。参见
[`docs/dev/releasing.md`](../../docs/dev/releasing.md#release-images) 为了什么
释放封面。在 `--image-repo` 下，不在允许列表中的组件
像其他任何东西一样被查找，因此保存它的注册表可以工作。如果查找
失败，错误补充说版本不会发布它。
## 集群访问
**服务器端应用。** `kubectl apply -f -` 默认为客户端应用。
`ate-setup` 通过带有现场管理器 `ate-setup` 的动态客户端使用 SSA
和`force: true`。这是重复协调和支持的路径
避免 `last-applied-configuration` 注释无限制地增长
生成的大量 CRD。先前在客户端应用的对象将同时显示
`managedFields` 中的经理直到下一次应用对它们进行协调。
**发现缓存是一种新的故障模式。** 每个 `kubectl` 调用都会启动
具有冷发现缓存，因此 `kubectl apply -f generated` 后面是
应用 `SandboxConfig` 刚刚起作用。一个长期存在的进程会保留一个缓存
RESTMapper，它将继续提供 CRD 前的发现文档和报告
`no matches for kind`。采取了三项缓解措施： `Apply` 在之后失效
同一流中的 CRD 文档，`DeployCRDs` 显式无效，并且
`resourceFor` 在放弃之前重试一次新发现。
**发布状态已重新实现。** `kubectl rollout status` 不是库
调用，因此 `kube.RolloutStatus` 轮询 Deployments、DaemonSets 和 StatefulSets
与 kubectl 状态查看器使用的条件相同 — 包括
`ProgressDeadlineExceeded` 检查和partitioned-StatefulSet 情况。两个
故意的差异：*等待*尚不存在的工作负载
而不是立即出错，并且失败消息携带最后的
观察到的状态 (`3/5 replicas available`) 而不仅仅是超时。
**删除更精确。** `kubectl delete --ignore-not-found -f` 是
模型，因此 NotFound 被忽略——并且不再解析的类型也是如此，因为
CRD 消失后的拆卸一定不能失败。除此之外，删除是
严格。
**集群配置文件是新的。** `--cluster-size` 和 `--cordon-system-infra-components`
更新外壳安装程序。 `size10`
渲染 `podcert-size10` 覆盖并调整捆绑的 PostgreSQL 的大小
`postgres-size10/postgres-config-patch.yaml`；
`--cordon-system-infra-components` 组成
`cordon-system-infra-components` 组件适用于每个系统基础设施
路径。 size10 PostgreSQL 更改是在解码之前对对象进行的
一次服务器端应用，之后不修补：一次推出，推出等待
看到调整大小的 Pod，并且没有第二个字段经理可供稍后申请
与. 战斗.
**计时线是新的。** `ate-setup` 打印 `(kubectl apply took 1.234s)`
每次应用、删除、推出等待、信任捆绑等待、`ko` 调用之后，以及
`gcloud` 调用，在 stdout 上以及进度输出的其余部分。
**`|| true` 消失了。** CSI 主机路径捆绑包附带了 `VolumeSnapshotClass`
其 CRD 不存在于库存 Kind 集群中； shell脚本通过以下方式处理了这个问题
忽略整个包的 kubectl 退出代码，这也隐藏了真正的失败。
`ApplyTolerant` 完全跳过 *kind* 不可映射的对象，记录每个对象
跳过，并保持其他一切严格。尽力而为的 `docker exec` 清理
Kind 节点像以前一样保持尽力而为。
## 证书和秘密
**CA 池是在进程中生成的。** `create_*_ca_pool_secret` 被用于
`go run ./cmd/kubectl-ate admin make-ca-pool`，为每次调用支付一次编译费用。
`steps.createCAPool` 调用 `internal/localca` 和 `internal/localjwtauthority`
直接 - `kubectl-ate` 使用相同的库。
**创建现有池不再是错误。** `make-ca-pool` 发出
裸露的 `Create`，所以 `--create-actor-id-ca-pool-secret` 对抗一个集群
已经有一个 `AlreadyExists` 失败了。 `ate-setup create actor-id-ca-pool`
记录 `already exists; keeping it` 并成功。它仍然拒绝覆盖：
重新生成会将根从每个证书下旋转出来
由其发出。 （`--deploy-ate-system` 路径已由
`ensure_apiserver_prerequisites`，因此只有独立的 `create` 子命令
改变。）
**池提取是准确的。** `ca_pool_root_pem` 通过管道传递一个 Secret
`jsonpath | Base64-d| grep -o '"RootCertificateDER":"[^"]*' | grep -o '"RootCertificateDER":"[^"]*' | sed | Base64-d
| openssl x509`。这有两个问题 shell 评论已经担心了
关于：`grep -o` 仅返回**第一个**根，默默地删除其余部分
多 CA 池，管道中的任何故障都会产生一个空字符串
成为一个没有根的信任包。 `kube.CAPoolRootPEM` 解组池
与编写它的库一起发出**每个** CA 的根，并返回错误
对于丢失的密钥、不可解码的池、空池或没有根的 CA
证书。
## 演示
**注册表取代了命名约定。**附加到
`ATE_DEMOS` 阵列并发现 `${name}_deploy`、`${name}_delete`、
`${name}_usage`、`${name}_cmdline` 和 `declare -F`。拼写错误的演示
一个函数默默地失去了这种能力。 `demos.Demo`是一个接口，每个
demo是它自己的包，从`init`注册自己，并且
`internal/demos/all` 是链接内容的单一列表 - 通过测试
断言其中没有缺少演示包。
**模板扩展不是 sed。** 演示模板是通过堆栈扩展的
`sed -e` 表达式执行两件事：替换 `${PLACEHOLDER}` 或删除
占位符未使用时的整行 (`/${NAME}/d`)。
`internal/render` 恰好实现了这两个操作，因此输出为
字节相同，但值不再解释为 sed 替换文本 —
现在包含 `ANTHROPIC_API_KEY` 或包含 `|`、`&` 或反斜杠的存储桶名称
从字面上替换。既没有被替换也没有被删除的占位符是
留在原处，因此意外的模板变量显示为无效的 YAML
而不是消失。
**Actor 清理直接使用 API。** `delete_demo_actors` 需要 `jq`，
使用 `kubectl-ate get actors -A -o json` 列出演员，并使用 jq 进行过滤
表达。 `steps.DeleteSubstrateDemo` 使用 `internal/ateclient` 和页面
通过`ListActors`。保留容差：没有 `ate-api-server`，或 apiserver
无法到达，跳过清理而不是失败，因为 `delete all`
为每个演示运行这个。
**推送的摘要来自 `docker buildx build --metadata-file`**，而不是
从标签的管道 `docker buildx imagetools inspect` 穿过
`jq -r '.manifest.digest'`。构建输出仍然会发送到 stderr，因此
CI 日志捕获下的 stdout/stderr 拆分匹配。
## 错误和诊断
- `set -o errexit` 传播失败，但看不到失败的命令
 参数列表中的替换 - shell 注释标记的情况
 围绕 CA 提取两次。 Go 在每个调用站点返回错误。
- 错误被它们所关注的对象包裹起来：`在应用时
 部署/ate-api-server -n ate-system: ...`。
- 警告以 `Warning:` 前缀发送到 stderr；步骤和进度输出
 和以前一样到标准输出。
- 不带子命令的 `ate-setup` 打印帮助文本并退出 0，不带子命令
 加载配置或触摸集群；脚本打印用法并退出 1.
 无论哪种方式，都不会隐式安装任何内容 - 命名安装程序的子命令
 运行总是明确的。
## 值得标记的已知差异
**非 Kind 集群上的 `--setup-csi`。** `nfs` 在 Kind 之外被接受，因为它是
— 仅主机路径插件针对单节点 Kind 布局进行了修补 — 但是
`hostpath` 和 `both` 是一个硬错误，而不是 shell 的旧错误
警告并继续。
**环境哈希摘要与 shell 的不一致。** 两者都带有标记
`ate-api-server` Pod 模板上的 `ate.dev/env-hash`，以便进行更改
环境滚动部署，但 shell 使用 `openssl 计算它
dgst -sha256` over jsonpath output and `ate-setup` 消化 ConfigMap 并
直接秘密内容。该值是不透明的——只有对其进行更改才重要——所以
唯一的结果是第一次安装 `ate-setup`
shell 安装的集群滚动 `ate-api-server` 一次。
## 测试
shell 安装程序没有进行测试。 `cmd/ate-setup` 有模板的单元测试
渲染、覆盖选择、配置分辨率、身份验证配置、
apiserver环境ConfigMap和Secret、Cloud SQL解析、OTLP
端点覆盖、委托脚本参数、清单删除、每个演示
渲染、图像参考重写、自定义组合、控制平面
固定在每个应用路径上，并且 size10 PostgreSQL 根据实际情况调整大小
体现出来。