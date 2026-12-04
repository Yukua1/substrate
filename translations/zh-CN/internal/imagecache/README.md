# imagecache — 节点本地 OCI 图像层缓存
`internal/imagecache` 实现基板的节点本地 OCI 图像缓存：
**解压图像层**的内容寻址池，每个节点存储一次并且
由上面的每个演员共享，加上组成演员的机制
从这些层中将 rootfs 作为 overridefs 挂载，而不是提取
每次运行时的图像。
它取代了之前的设计（扁平化图像的内存中 LRU）
`atelet` 中的 tarball，重新解压到每个演员的每个捆绑包中
开始/恢复），是第一阶段实施
[#463](https://github.com/agent-substrate/substrate/issues/463)，寻址
[#120](https://github.com/agent-substrate/substrate/issues/120),
[#166](https://github.com/agent-substrate/substrate/issues/166),
[#228](https://github.com/agent-substrate/substrate/issues/228) 和
[#437](https://github.com/agent-substrate/substrate/issues/437)。
具体购买什么：
- Actor 启动/恢复使用**一个覆盖挂载组成 rootfs
 （毫秒）**而不是完整的图像提取（数十秒
 GB 级图像）。 `Restore timing breakdown` 日志显示
 `ate.actor.restore.duration.oci_unpack` 从 ~15–20 秒下降到
 热节点上的个位数毫秒。
- 图像之间共享的图层**下载并解压一次
 节点**，每个图像不是一次；共享层的参与者也共享页面缓存。
- 缓存**在磁盘上并且在 atelet 重新启动后仍然存在**（旧的内存中
 缓存在每次重新启动时都会丢失，并且其无限的堆保留可能会导致 OOM
 小剧场—#437）。它的写入不同步，因此atelet在启动时清空它
 节点重新启动后。
- **标签引用是可缓存的**：一个标签需要一个 `HEAD` 请求才能解析为
 清单摘要（可变标签的唯一安全缓存键）；摘要参考文献
 以零网络 I/O 命中缓存。
- 拉取期间的内存使用量为 O（流缓冲区），与图像大小无关
 （旧的 `mutate.Extract` 路径缓冲整个展平图像 — #120）。
## 权限划分
该设计由现有的基板边界塑造：**atelet 运行为
root 的所有 Linux 功能都被删除，但其他用户的文件的一些功能被删除
own**（“atelet 没有坐骑”——参见
[`manifests/ate-install/atelet.yaml`](../../manifests/ate-install/atelet.yaml),
这给出了每个的原因），而 **worker pod** 保持
`CAP_SYS_ADMIN` 并设置 rootfs 挂载（请参阅
[工人安全](../../docs/reference/api-guide.md#worker-security))。的
模块相应地拆分：
|一半|运行于 |文件 |需求|
|---|---|---|---|
|存储：拉取、解析、解包、记录 |作品集 | `imagecache.go`、`unpack.go`、`spec.go`（便携式）|文件输入/输出； `CAP_CHOWN`、`CAP_DAC_OVERRIDE`、`CAP_FOWNER`、`CAP_FSETID` |
|消费者：完成、安装、卸载 | ateworker-gvisor / ateworker-microvm | ateworker-gvisor `bundle_linux.go` (`//go:build linux`) | `CAP_SYS_ADMIN`（自 Linux 5.8 起，0:0 白化不需要 `CAP_MKNOD`）|
这两部分仅通过文件系统进行通信：共享缓存
目录（在 `/var/lib/ate` 主机路径上，因此相同的绝对路径
路径在每个 pod 中解析）和一个小的每包规范文件。
因为消费者将覆盖**安装在其自己的安装命名空间**中 -
正是工作负载解决它的地方（runsc 的 gofer for gVisor、virtiofsd
对于 microVM）——不需要 Kubernetes 挂载传播配置
任何地方。
## 磁盘布局
```
<cache-root>/                        default: /var/lib/ate/image-cache
  version                            layout version marker ("3")
  layers/sha256/<diffid-hex>/
      fs/                            the unpacked layer tree (an overlay lowerdir)
      whiteouts.json                 whiteout state recorded at unpack time
      finalized                      marker written by FinalizeLayer (consumer side)
      size                           byte count recorded at unpack (lazily
                                     backfilled for older layers), so sizing
                                     the pool never walks trees
  layers/sha256/.tmp-*/              in-flight unpack (swept at startup)
  layers/sha256/.rm-*/               retired by eviction, awaiting async
                                     removal (swept at startup)
  manifests/sha256/<digest-hex>.json image config + ordered diffID list; the
                                     file's mtime doubles as the image's
                                     last-use timestamp
```

存在的层目录总是完整的：将流解压到
`.tmp-*` 同级，并通过单个原子重命名将其移动到位。
启动恢复 (`New`) 清除剩余的 `.tmp-*` 和 `.rm-*` 目录，
验证布局版本，并回收孤立层（请参阅垃圾
合集如下）。 “图像”只不过是清单记录列表
按顺序排列的层 diffID — N 个图像共享的层仅存在一次。
##拉路径（atelet：`Store.EnsureImage`）
1. **解决** ref。摘要引用直接解析；标签参考花费一
 `remote.Head`。本地主机/环回注册表被重写
 (`--localhost-registry-replacement`) 并通过纯 HTTP 拉取； gcr.io /
 pkg.dev 注册表获取配置的 GCP 身份验证器。
2. **缓存检查**：manifest记录是否存在且各层目录是否存在
 存在，返回时没有网络 I/O。 （仅）丢失的层被重新拉动。
3. **通过解析摘要拉**：并行下载层（以 4 为界），
 每个流式下载 → 解压缩 → 直接解压到池中。 
同一镜像的并发拉取共享一个单次飞行，也是如此
 同一层 blob 的并发解包。图层的飞行由以下键控
 它的 blob 摘要及其 diffID，因此一张图像的坏 blob 不会失败
 另一个图像的相同 diffID 的拉取。每个完成的层都会落在
 它自己的，因此中断的拉动会在重试中取得进展。
4. **Unpack** (`unpackLayer`) 是存储库的硬化解压：`os.Root`
 限制（路径遍历和符号链接/硬链接转义被拒绝），
 一层内“后进入获胜”，只读目录处理有效
 没有 `CAP_DAC_OVERRIDE`，并创建父目录
 层 tar 省略（它们可能仅存在于较低层中）。每个条目都会保留
 数字所有者及其 tar 标头记录的确切模式、setuid、
 包括 setgid 和粘性位，因为 containerd 和 moby 应用了它们
 （有关如何处理失败的 chown 或 chmod，请参阅 `unpackLayer`）。一根
 用户名称空间内的atelet（无根或用户重新映射的节点）可以
 只将文件提供给命名空间映射的 uids 和 gids，因此具有
 该范围之外的所有者无法解包，就像在无根下一样
 码头工人。字符和块设备节点被跳过（atelet 运行
 没有 `CAP_MKNOD` 并且运行时安装 `/dev`）。白化条目
 (`.wh.*`) **未**写入树中：需要不透明目录
 `trusted.*` xattrs (`CAP_SYS_ADMIN`)，atelet 缺少，所以
 白化状态记录在`whiteouts.json`中，以便消费者
 实现。
5. 在图层进入池之前进行**验证**。图像共享图层的方式
 diffID，但每个图像的作者在其配置中选择 diffID。所以
 未压缩的流在解包时进行哈希处理，并且必须与
 声称的 diffID。该流也被读取到 EOF，因为
 go-containerregistry 仅根据清单摘要检查 blob
 在EOF。如果不匹配，`.tmp-*` 树将被丢弃并且拉取失败。
池中已经存在的层无需重新哈希即可重用，因为它
 写的时候已经检查过。重用图像自己的斑点永远不会
 下载的，所以永远不会被检查。 atelet 拒绝布局版本 1
 池，其层可能尚未检查，以及版本 2 池，
 其层由 root 拥有，没有 setuid、setgid 或粘性位。
6. **记录**：将镜像config+diffID列表写在下面
 请求的摘要（以及多架构引用的每个平台子摘要）。
atelet 中的 `prepareOCIDirectory` 然后写入 `rootfs-overlay.json`
(`OverlaySpec`) 进入捆绑包，列出图层
目录从底部开始加上任何 `ExtraDirs`（在 rootfs 中绑定安装目标，
例如演员身份安装在 `/run/ate`），并创建空
捆绑本地 `rootfs/`、`upper/` 和 `work/` 目录。
## 撰写路径（ateworker：`SetupBundleRootfs`）
在 `runsc create`/`runsc restore` (gVisor) 之前和之前调用
暂存 virtio-fs lower (microVM)：
1. **`FinalizeLayer`** 对于每个参考层 - 实现记录的
 白色作为 0:0 字符设备 (`mknod`) 和不透明目录作为
 `trusted.overlay.opaque=y` x 属性。每层节点范围一次；幂等的
 并且在并发工作单元下是安全的（`EEXIST` 可容忍，标记已写入
 最后）。来自 `whiteouts.json` 的路径被重新验证，因此精心制作的文件
 无法逃脱图层树。
2. **在 `<bundle>/rootfs` 处安装**覆盖层：`lowerdir` 是层链
 反转为overlayfs的从上到下的顺序（重复的层——图像可以
 合法地列出相同的 diffID 两次 - 折叠到最顶部
 发生，overlayfs 否则会拒绝 `ELOOP`)、`upperdir` /
 `workdir` 是捆绑本地目录，保存该演员的私人写入。 
该挂载采用新的挂载 API（`fsopen` + 一个 `fsconfig` `lowerdir+`
 每层附加）而不是 `mount(2)`，其单页选项字符串
 摘要衍生层路径的上限将达到约 34 层。 **最低
 支持的内核：Linux 6.7 或 6.6.23**（`lowerdir+`，向后移植到
 6.6.y)。
3. **ExtraDirs** 再次通过安装（着陆在上部）创建
 在`os.Root`限制下。
4. **隐式父元元数据修复。** 层 tar 通常会省略条目
 对于仅存在于较低层的父目录；拆开制作品的包装
 它们（root：root 0755）并在图层中将它们记录为`implicitDirs`
 元数据。因为overlayfs从以下位置获取合并目录的属性
 包含它的 **最顶层** 层，这样的伪造目录会遮蔽
 1777 第 1777 章
 位，`/root`从0700开到0755）。在消费者撰写时
 从最顶层解析每个阴影目录的真实模式/所有权
 该图像链中的*非隐式*层并通过
 mount——复制品落在演员的私人上层；共享池
 从未被修改。剩余间隙：目录 mtimes 和 xattrs 不是
 已修复，并且链的*每个*层中隐含的目录保留了
 捏造的属性。
没有规范文件的捆绑包保持不变（与捆绑包的兼容性）
由预图像缓存atelet准备）。零层规范组成了一个空的
rootfs 带有 ExtraDirs 并且没有挂载。
Actor 语义与 untar 时代相比没有变化：上部被擦除
atelet 在运行之间的 `resetActorDirs`，因此每次运行仍然从
位精确的、原始的镜像 rootfs — 它只需要一个 mount 而不是一个
提取。 microVM 路径几乎未受影响：它绑定挂载了（现在
覆盖组合）将 rootfs 捆绑到 virtiofsd 的共享目录和 guest 虚拟机中
像以前一样，继续构建自己的 tmpfs 上部。
**拆解**：`UnmountAllUnder(bundleDir)` 懒洋洋地拆卸下面的每个安装座
在 atelet 擦除之前演员的捆绑目录（通过 `/proc/self/mountinfo`）
它 — 从 ateworker-gvisor 中的检查点清理路径调用并且
ateworker-microvm 中的 `teardownActor`。
## 垃圾收集
`gc.go`持有驱逐引擎； atelet 将其作为定期传递驱动
（`--image-cache-gc-period`，默认5m；`0`禁用周期传递，
但启动孤儿恢复仍然在每个 atelet 启动时运行）。每个刻度
使用 `statfs` 测量缓存容量以及池自身的大小
每层 `size` 文件，然后计算字节目标：释放到
当使用量达到`--image-cache-low-percent`
`--image-cache-high-percent`，和/或低至 `--image-cache-max-bytes` —
**上限为池自己的大小**，因为此缓存是一个租户
共享卷和无上限的目标将逐出整个缓存
修复不是由它引起的磁盘压力。 `--image-cache-gc-dry-run`
计算并记录每个决定，同时不改变任何内容：
建议将保单浸泡在实际车队中的方法。
关于这些数字有两个警告。上限是池的*总*大小，而不是
可驱逐子集（根层和新鲜层永远无法被释放），所以
在**持续**的外国压力下，目标仍然无法实现，并且
每一次通过都会驱逐所有无根且早于最小年龄的东西 - 命中率
变为零，直到压力消除。 “无法达到目标”
WARN 是信号；如果这在实践中起作用，保留地板
（永远不会驱逐低于 N 字节）是预期的扩展。用法是
根据卷的原始容量计算 — kubelet 的公式，所以
操作员直觉传输 — 计算 ext4 约 5% 的保留块
使用时：逐出开始时间比配置值低大约五个点
`df` 报告的百分比。
**一次通过** (`Store.EvictUnused(ctx, targetBytes, dryRun)`)：
1. **根集** (`Store.InUse`)：扫描每个包的
 `rootfs-overlay.json` 在演员目录下（`WithActorsDir`）。 
Overlay挂载位于worker pod的挂载命名空间中，因此atelet
 在自己的 `/proc/mounts` 中看不到它们；捆绑规格是
 在任何 ateworker 被要求安装之前由 atelet 自己编写
 仅在卸载后才删除，因此它们是权威的“主动
 安装”设置。规范将其图像摘要作为根，每一层都将其引导
 名称，及其*精确*层集——最后一个也是根
 多拱孪生记录和无摘要记录（`imageDigest` 之前）
 规格。
2. **Refcount**跨*所有*图像记录分层，并列出无根的
 记录早于 min-age 作为驱逐候选者，LRU-ordered by
 最后一次使用（记录的 mtime — 在每次缓存命中和
 飞行中拉力的每个完成层）。
3. **Evict**候选者直到~targetBytes被释放：删除记录
 （在同一锁下重新检查缓存命中路径的新鲜度后
 保持），然后退役未引用的移除的每一层。如果有的话
 必须保留图层 - 仍然被另一个记录引用，以 a 为根
 规格，由飞行中的拉力固定，小于最低年龄，或其
 退休失败 - 记录按字节精确恢复并且图像
 简单地说，这个过程不会被驱逐：如果没有，层永远不会留在磁盘上
 解释它的记录。
通行证**仅通过记录**到达图层：删除图层
确切地说，它的最后一个引用记录的时间，从来没有由独立的
水池扫描。
**一切都无法保留。**如果图像记录或
无法完全枚举捆绑包规格（无法读取的文件或
目录），该过程不执行任何操作，并记录错误并指出罪魁祸首：
引用计数和根据部分数据计算的根将退役那些
未读记录仍然引用或正在运行的演员仍然安装。试运行
根本不会改变任何东西——甚至是懒惰的大小文件回填。
**飞行中拉动。** `EnsureImage` 在**之前写入图像记录
解包（Go 在 GC 期间分配黑色的方式，containerd 创建
它在字节落地之前的摄取记录），因此每一层拉动都会产生
被引用 - 并通过每层进度触摸保持新鲜 - 来自
在它存在于磁盘之前。拉力还固定其每一层，直到它
返回，驱逐永远不会退休固定层，因此拉动层
已拆封或重复使用的，即使其记录也无法从其下面取出
同时老化。中断的拉取记录是可恢复的进度，
不是垃圾：该摘要的下一次拉取仅重新获取丢失的内容
层，并且永远不会恢复的拉动通过普通 LRU 老化。
**启动恢复。** 没有记录引用的层只能crash
碎片（在记录删除和层重命名之间驱逐中断）或
操作员损坏； `New` 在启动时回收此类孤儿一次
(`Store.RecoverOrphans`)，当没有拉力可以进行扫描时 - 并且
如果有记录或捆绑规范，则保守地完全跳过扫描
无法读取。没有在线全池扫描（ext4的分割：有界
挂载时恢复，离线 fsck）。
**删除是两阶段的。** 层自动重命名为 `.rm-*`
在销锁下方，并且永远不会在拉动时将其固定（拉动等待
驱逐最多一项统计数据和一项 `rename(2)`），然后删除
异步；中间的崩溃会留下用于启动扫描的目录。
这很重要，因为内核在这里不提供保护：删除
目录是另一个挂载命名空间中的实时覆盖 lowerdir
默默地成功，使覆盖层的行为未定义，并且不会
甚至释放空间，直到安装座消失。
手动删除缓存根（当节点上没有运行actor时）
保持安全——商店会重新拉回丢失的东西。
这是 [#463](https://github.com/agent-substrate/substrate/issues/463) 的第二阶段；
水印循环、标志和缓存指标完成了它。第三阶段增加
控制平面表面（报告缓存的摘要以进行调度
亲和力，以及带有过期引脚的 `PreloadImage` API）。的
层物化器接缝也被设计成惰性拉动后端
（eStargz/SOCI-style FUSE）可以稍后替换解压后端，而无需
重组。
## 测试
- 便携式单元测试（在任何地方运行，包括 macOS）：解压安全性
 套件（遍历、符号链接/硬链接转义、whiteout 捕获、稍后进入-
 胜利、只读目录、缺少父母）、规范往返、覆盖选项
 程序集（包括重复层去重）、mountinfo 解析、ref
 重写, 选项.针对内存中运行的端到端拉测试
 注册表（`pkg/registry`）。
- Linux 标记的测试 (`bundle_linux_test.go`)：非特权测试覆盖
 逃避拒绝和无规范/零层组合；根门控执行
 真正的 `mknod`/xattr 物化和完全安装 → 写隔离
 → 卸载往返（写隔离断言 — 参与者将土地写入
 捆绑包上部，永远不会在共享池中 - 是关键的安全属性）。 
根门控的通过 `roottest.Require` 自跳； CI（和
 `hack/run-root-tests.sh` 本地）在 `sudo` 下重新运行该包，以便它们
 执行。
- `tools/validate-image-cache` 批量验证任意注册表
 图像可以由存储部分拉取、解析和解包——对于
 在生产中依赖大型图像语料库之前先对其进行扫描。