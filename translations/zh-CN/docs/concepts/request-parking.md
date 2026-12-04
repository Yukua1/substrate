---
title: "Request Parking"
linkTitle: "Request Parking"
weight: 2
description: >
  How the atenet router holds requests for suspended actors while they resume.
---
# 请求停车（atenet 路由器）
## 概括
**请求停放** 让 `atenet` 路由器保留（“停放”）入站请求
由于临时工作池，其目标参与者*尚未*无法得到服务
饱和，重试恢复，直到参与者变得可路由或有界
等待过去 - 而不是立即将 `503` 返回给客户端。
## 动机
当请求到达暂停的 Actor 时，路由器会在之前恢复它
路由：
```
Envoy --(ext_proc RequestHeaders)--> router.handleRequestHeaders
    --> ActorResumer.ResumeActor --> ateapi ResumeActor (gRPC)
```

`ateapi` 的 `AssignWorkerStep` 声称演员的 `WorkerPool` 中有一名工人。
在超额认购的系统中——Substrate 的核心前提，其中许多参与者
多路复用到少数工作人员上——突发的流量可能会暂时耗尽
池。 `AssignWorkerStep` 然后返回`ResourceExhausted：“没有工作人员有空间
对于演员来说”`。
以前，路由器将其直接映射到 HTTP `503`，但失败了
请求。但这种饱和通常是短暂的：另一个演员暂停在其中
毫秒并释放它的工作者。快速失败会将亚秒级的昙花一现变成
用户可见的错误。
## 行为
启用停车（默认）后，路由器将处理 `ResourceExhausted`
和 `ResumeActor` 中的 `Unavailable` 作为**可重试**
条件（以及现有的 `Aborted` 并发恢复冲突） — a
停放的请求可以克服瞬时池饱和和控制平面信号
（例如 ateapi 滚动重启）类似。请求被*停放*：恢复者
继续以指数退避重试，直到
- 恢复成功（参与者是 `RUNNING` 并且有工作 IP） - 请求
 然后正常路由；或
- **公园预算**（`--parked-request-budget`，默认 `5s`）过去了 -
 返回底层容量错误，显示为“503”actor <id>
 不可用：没有工人有演员的空间”`。
**预算范围重试，而不是承诺的简历。**当预算到期时
路由器停止启动新的恢复尝试，但尝试已在
航班**从未取消**：那时控制飞机已致力于
它，取消将放弃正在进行的恢复。相反，请求会保留
等待该尝试，直到 Envoy 的 ext_proc 消息超时前 1 秒
(`budget + 5s`)。超出预算的恢复（节点下的例程）
争用）如果到那时完成，则**延迟**，并且可以延迟重试
错误仍然显示为容量 `503`。如果尝试仍在运行，
路由器结束等待并回答“503”演员 <id> 仍在恢复，
重试”`。
**最坏情况的占用率。** 停放请求的空位将一直保留到其调用者为止
停止等待，最多`budget + 4s`。恢复尝试本身可以
比每个调用者都长寿：它没有客户端截止日期，并且运行直到
ateapi 的服务器端最大 RPC 截止时间，保存该参与者的航班条目。
在该窗口期间对同一参与者的新请求不会启动另一个窗口
控制平面调用。他们加入飞行中的尝试，等待相同的时间
`budget + 4s`从自己到达，并得到相同的“仍在恢复”`503`
如果还没有完成。
为了限制资源使用并提供背压，允许停放请求
固定容量的**停车场**（`--parked-request-max`，默认`1024`）。一个
请求仅从实际停放的那一刻起就占用一个槽位 - 它的简历
飞行的第一次可重试失败。请求在航班首个航班上得到解决
尝试（演员已经在运行）永远不会占用一个位置。当批次是
已满，达到公园过渡的请求由“503”演员 <id> 发出
不可用：路由器已满负荷”`，而不是无限制地排队 — 在
正是一次恢复尝试的成本表明它必须等待。
每个停放的请求都保存一个 ext_proc 流 — 针对一个活动请求
Envoy 的 ext_proc 集群 — 整个等待过程，而普通请求则保留
一个仅用于毫秒级的标头交换。集群的断路器
因此是并发停放请求的硬性上限。默认情况下
路由器**推导**它作为 `--parked-request-max` 的两倍（最小 `1024`），因此
很多总是合适的，并且保留了平等份额的**快速路径净空** -
饱和的批次不能减少对已经运行的演员的请求，在任何批次
尺寸。该地段也坚持同样的保证：入场发生在
公园过渡，因此快速路径请求永远不会竞争插槽（#1081）。
`--extproc-max-requests` 覆盖推导；显式值是
在启动时验证了 `>= --parked-request-max`，因为该地段下方有一个断路器
会默默地截断它 - Envoy 会拒绝溢出本身，并返回 503
永远不会到达地段，也永远不会计入 `parking.rejected`。
对“同一”参与者的并发请求由恢复者的重复数据删除
每个演员的飞行登记：他们共享一个飞行中的 `ResumeActor` 呼叫，并且
所有停车位均取决于其结果，因此一位热门演员消耗了 N 个停车位，但只占用了一个
控制平面 RPC。
**公园预算是按航班计算，而不是按请求计算。** 预算时钟开始
当航班的第一个呼叫者开始恢复时；以后的每个请求
同一演员加入该航班并分享其剩余预算和结果。一个
因此，迟加入的请求可能会在等待很长时间后看到 `budget_exhausted`
低于全部预算本身——摧毁热门演员的可接受成本
请求进入一个控制平面调用。 （`parking.wait.duration` 记录每个
请求的*自己的*停车时间，因此子预算 `budget_exhausted` 样本是
预期持续饱和。）
### 什么是*未*停放的
仅瞬态条件 — 容量 (`ResourceExhausted`)，
并发性（`Aborted`）和控制平面
不可用 (`Unavailable`) — 已停车。无法解决的错误
等待立即返回（快速失败）：
|恢复结果 |行为 |
| -------------------------------------------------- | --------------------------------- |
| `OK` |通往工人的路线|
| `Aborted`（并发简历）|重试（总是）|
| `ResourceExhausted`（无房间）| **停放并重试**（启用后）|
| `FailedPrecondition`（例如崩溃）|快速失败 → `503` |
| `Unavailable`（控制平面信号）| **停放并重试**（启用后）|
| `NotFound` |快速失败 → `404` |
| `DeadlineExceeded` |快速失败 → `504` |
| `PermissionDenied` / `Unauthenticated` |快速失败 → `403` / `401` |
当停车被**禁用**（`--parked-request-max=0`）时，路由器很快就会失败：
`ResourceExhausted`和`Unavailable`立即返回，没有
准入上限，并且仅重试 `Aborted`（并发恢复）冲突，
在 `15s` 预算内。
### 停放的请求在路由器关闭后仍然存在
当路由器 Pod 收到 SIGTERM 时暂停的请求**不会**重置：
关闭序列保持 ext_proc 服务器（并且通过 preStop 握手，
Envoy sidecar）一直处于活动状态，直到运行中的流完成，并且 ext_proc 耗尽
截止日期 (`--drain-timeout`) 默认为派生的值
`--parked-request-budget` 并在启动时验证为 `>=` 预算 —
因此，停放的请求始终会获得完整的预算和正常的判决（路由
`200` 或路由器的 `503`）甚至中间终止。查看优雅关闭
旋钮（`--drain-delay`、`--drain-timeout`）
`manifests/ate-install/atenet-router.yaml`。
## 配置
|旗帜|默认|意义|
| -------------------------------- | -------- | ------------------------------------------------------------------ |
| `--parked-request-budget` | `5s` |每个简历*航班*的公园预算；删除重复数据到正在运行的简历上的请求共享其剩余预算（请参阅行为）。 |
| `--parked-request-max` | `1024` |最大并发 **parked** 请求（在 Park 转换时占用一个槽位，绝不用于首次尝试查找）；请求在棚屋外停车（503）。 `0` 禁用停车。 |
| `--parked-request-retry-interval` | `100ms` |驻留请求首次恢复重试之前的延迟。 |
| `--parked-request-retry-factor` | `1.1` |每次尝试后应用于重试延迟的乘数 (>= 1)。 |
| `--parked-request-retry-jitter` | `0.1` |每次重试时添加 `[0, 1)` 中的随机分数，以取消同步停放的请求。 |
| `--extproc-max-requests` | `0`（汽车）|用于 ext_proc 集群的 Envoy 断路器 `max_requests`。 `0` 派生两倍 `--parked-request-max`（最小 `1024`）；显式值必须是 `>= --parked-request-max`（在启动时强制执行）。多余的部分是快速路径余量（请参阅行为）。 |
重试退避故意没有上限和尝试限制：仅预算
限制了等待。
## Observability

**Metrics** (OpenTelemetry, meter `atenet-router`):

- `atenet.router.parking.active` — 加/减计数器：当前停放的请求。
- `atenet.router.parking.wait.duration` — 所用时间的直方图（秒）
 停了。 **每个停放请求恰好记录一次**，目前正在等待
 结束；从未记录其航班首次尝试送达的请求
 （那些从不停车），对于棚屋请求（那些只增加
 `parking.rejected`），也不能在禁止停车时使用。 `outcome` 标签上写着
 公园是如何结束的：
  | `outcome`          | When it is set                                                              |
  | ------------------ | --------------------------------------------------------------------------- |
  | `served`           | The resume succeeded and the request was routed to its worker.              |
  | `budget_exhausted` | The park budget elapsed while the resume was still blocked on a retryable condition (pool saturated, a concurrent operation holding the actor, or the control plane unavailable) — the signal that capacity, not a fault, is the bottleneck. |
  | `canceled`         | The client disconnected while parked (request context canceled).            |
  | `timeout`          | The request's own deadline expired while parked, or the router stopped waiting because the resume was still running (the "still resuming" `503`). |
  | `error`            | The resume failed with a non-retryable error (`NotFound`, `PermissionDenied`, ...). |

- `atenet.router.parking.rejected` — 计数器：请求因批次被取消而减少
 满。在 `atenet.router.route.duration` 上，棚屋请求报告 `no_capacity`
 当恢复失败时，显示 `ResourceExhausted`，否则显示 `unavailable`。 
该计数器的 `ate.router.outcome` 标签具有相同的值。因为
 `no_capacity` 将快速脱落请求与等待结束的请求结合起来
 停车预算，使用`atenet.router.parking.rejected{ate_router_outcome="no_capacity"}`
 计算其中的棚屋请求。
**状态页** (`/statusz`)：“请求停车”卡显示是否可以停车
启用、当前与最大停放计数以及最大等待时间。