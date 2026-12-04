# Envoy Substrate 出口政策实施
这个 Envoy 动态模块实现了两个扩展，它们一起工作以最小化
Substrate 出口策略的内存使用情况。
为了最大限度地减少内存使用，出口策略使用 [Rapidhash](https://docs.rs/rapidhash/latest/rapidhash/) 进行哈希处理
它产生冲突概率较低的 64 位哈希值。然后策略存储在工作人员本地
使用计算出的哈希值进行存储，并且哈希值在外部 CONNECT 请求和内部连接之间交换
终止封装在 CONNECT 请求中的 TCP 连接的侦听器。
## 细节
在外部 CONNECT 过滤器链中，策略存储 HTTP 过滤器在之后实例化
ext_proc 过滤器。在 ext_proc 成功查找给定参与者的出口策略并
目标端口，后续策略存储过滤器：
1. 通过解析 ext_proc 服务器发送的元数据中的 JSON 来创建 EgressPolicy 对象并计算其哈希值。
1. 检查具有此哈希的策略是否已存在于工作线程本地策略存储中。
1. 如果是，则会添加对现有策略的引用。
1. 否则，它将新策略存储在存储中。
1. 策略哈希被写入过滤器状态，链的 set_filter_state 过滤器将其复制到与上游共享的过滤器状态中。
在内部侦听器过滤器链中，策略执行侦听器过滤器：
1. 从过滤器状态读取策略哈希，由外部 CONNECT 过滤器链共享。
1. 在工作线程本地策略存储中通过哈希查找策略对象。
1. 评估和执行出口政策。
通过这种方法，出口策略对象由许多 CONNECT 请求共享。每个请求状态是
64 位哈希值。例如，如果所有参与者都有相同的策略，Envoy 将只在内存中保留一个策略对象
并且所有请求将共享同一个对象。
## 保单有效期
EgressPolicy 对象的所有权由策略存储 HTTP 过滤器和工作线程本地策略存储共享。因此
确保策略对象比共享相同策略的所有 CONNECT 请求的寿命更长。 CONNECT 请求的生命周期
至少与内部请求的生命周期一样长，因此保证内部请求总是
查找具有从外部 CONNECT 请求收到的哈希值的策略。
为了避免泄漏本地策略存储中的策略对象，策略存储 HTTP 过滤器在清理期间会检查
EgressPolicy 的引用计数值。如果此计数值为 2，则只有此过滤器和策略存储有未完成的
引用，此时可以安全地从存储中删除策略对象。这保证了政策被破坏，
当不再有 CONNECT 请求引用它时。
## 策略哈希
[Rapidhash](https://docs.rs/rapidhash/latest/rapidhash/) 被认为是最好的非加密哈希函数之一
接近[理想碰撞概率](https://chromium.googlesource.com/chromium/src/+/HEAD/third_party/rapidhash/README.md)。
其他选项包括 xxhash，它可以生成 128 位哈希值或加密哈希值，例如 SHA-256。 64 位 Rapidhash 提供
质量和性能之间的最佳平衡，碰撞概率约为 10^19 之一。
## 特使统计数据
HTTP 过滤器 (`envoy_substrate_egress_policy_store`) 定义以下内容
指标：
|公制|类型 |描述 |
|---|---|---|
| `ate_egress.policy_store_size` |仪表|当前存储在工作线程本地存储中的唯一 `EgressPolicy` 条目数（由 Envoy 在各个工作线程之间求和）。 |
| `ate_egress.parse_errors` |专柜|由于策略元数据丢失或格式错误，`EgressPolicy::new_from_metadata` 返回 `None` 的次数。 |
| `ate_egress.policy_shared` |专柜| `CONNECT` 请求重用工作线程本地存储中已存在的 `EgressPolicy` 的次数。 |