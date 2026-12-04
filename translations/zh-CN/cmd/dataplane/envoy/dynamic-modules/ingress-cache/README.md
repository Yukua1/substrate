# Envoy Substrate 入口缓存 - Rust 动态模块
一个用 Rust 编写的 Envoy 动态模块，在之前作为 HTTP 过滤器运行
入口路由器上的 `ext_proc` 并将 `<atespace>/<actor>` 缓存到工作 IP
绑定。通过上游 CONNECT（默认），同一库还提供
路由器 `actor_connect` 上的 `tunnel_watcher` 网络过滤器
内部侦听器，标记隧道中发生的情况的缓存条目
他们路由到。
缓存是针对每个 Envoy 工作线程的。每个线程都自己学习绑定，
与共享缓存相比，它的未命中次数更多，但保留了网络过滤器的
在线程和缓存中标记请求的路由来源。
缓存是预览功能，**默认情况下处于禁用状态**。阅读
启用之前请注意以下注意事项。
## 启用
缓存由 `atenet-router` 上的 `IngressCache` 预览门控制
并且仅由 Envoy 数据平面（`--atenet-dataplane=envoy`，
默认）。在安装时启用它：
```bash
ATE_PREVIEW=IngressCache go run ./cmd/ate-setup deploy ate-system
```

或者直接将 `--preview=IngressCache` 传递到 `atenet-router` 容器。
当门关闭时，路由器既不会安装这些过滤器，也不会安装缓存的
跳过 `ext_proc` 的路由，因此每个请求都通过 `ext_proc` 解析。
`atenet-router` 从 `--ingress-cache-ttl` 设置过滤器配置（默认 5 秒）
和 `--ingress-cache-max-cached-actors`（每个 Envoy 工作线程默认 10,000
线程）。
## 注意事项
- **直至 TTL 的陈旧路由。** 缓存命中会跳过 `ext_proc`，因此也会跳过
 不观察最近进行的暂停、迁移或重新分配
 `cache_ttl_seconds`（默认 5 秒）。向老工人提出驱逐请求
 条目，并且在安全时通过 `ext_proc` 重播，如所述
 下面。
- **只有无主体请求才使用缓存。** 有主体的请求，包括
 每个 gRPC 调用总是经过 `ext_proc`：如果它遇到了陈旧的条目，
 路由器无法重播。它的响应仍然刷新缓存。
- **客户端必须重试一些失败。**仅失败的无实体请求
 在到达 actor 之前由路由器重播。一位被打断
 中途驱逐条目后将错误返回给客户端；的
 客户端的重试通过`ext_proc`解决。
- **当条目被破坏时不会重播。** 如果演员在
 请求正在已建立的隧道上进行，在响应之前，其条目
 被标记为已损坏，并且不会重播任何请求，包括在以下位置拒绝的请求
 同一个时刻。空闲信号之后挂起，因此这种情况很少见，并且那些
 客户端获得 `503`，而不是冒险运行请求两次。
- **部分响应标头。** 如果参与者仅写入其响应的一部分
 headers 然后死亡或挂起，网络过滤器处理请求
 正如所回答的那样，不会破坏条目。路由器返回`503 UC`，即
 尽管参与者运行了该请求，但如果另一个请求的
 拒绝标志着条目的陈旧。 1xx 后面跟着一个 drop 不会重放：
 路由器将其报告为 `upstream_reset_after_response_started`。
- **每个线程最多缓存 `max_cached_actors` 参与者**（10,000
 默认）。完整的线程缓存在缓存另一个之前会删除过期的绑定
 演员。如果没有过期，则不会缓存新参与者并且其请求将保留
 正在经历`ext_proc`。
## 它是如何工作的
- **缓存命中 (`on_request_headers`)**：当存在未过期的绑定时
 目标参与者，过滤器写入 `ORIGINAL_DST` 动态元数据
 (`envoy.filters.listener.original_dst`)，设置 `x-ate-target-port` 和
 `ate-target-actor` 请求标头，`ext_proc` 会以其他方式设置，设置
 用于选择路线的 `ate.ingress_cache` `hit` 动态元数据
 `ext_proc`禁用，并清除路由缓存。客户端无法设置动态
 元数据，因此他们无法选择该路线。这两个标头被发送到
 工人上有 `atunnel`，所以他们的名字是 `atunnel`
 （`internal/atunnel/ingress`、`internal/atenet`）。
- **缓存未命中 (`on_request_headers` / `on_response_headers`)**：请求
 通过 `ext_proc` 进行，解析或恢复参与者并填充
 `ORIGINAL_DST` 动态元数据。在响应头中，过滤器记录
 `cache_ttl_seconds` 缓存中的工作 IP。
- **带有正文的请求 (`on_request_headers`)**：过滤器跳过缓存
 查找和请求通过 `ext_proc` 进行，然后像
 小姐。请求被视为具有正文，除非它以标头结尾或具有正文
 `content-length: 0`。 Envoy 提供无实体 HTTP/1 请求的标头
 方式，所以这会发送分块或 HTTP/2 GET 和升级，例如 WebSocket
 通过`ext_proc`。
- **gRPC `UNAVAILABLE` (`on_response_headers` / `on_response_trailers`)**：A
 未获知 gRPC 状态 `14` 的响应。如果状态到达
 预告片，从标题得知后，演员的绑定是
 已删除。
- **陈旧绑定驱逐 (`on_response_headers`)**：如果快速路径请求
 `421 Misdirected Request` 失败（使用 `x-ate-assignment-stale: true`，
 响应标头 `atunnel` 添加到其自己的拒绝），或“503 服务”
 不可用` with upstream transport failure response flags (`UF`, `UH`,
 `UC`、`UR`），过滤器立即逐出缓存的绑定，因此后续
 请求通过 `ext_proc` 解决。
- **隧道标记 (`tunnel_watcher`)**：在每个 `actor_connect` 上
 连接时，网络过滤器从隧道中读取参与者和工作人员
 滤波器状态（`dev.ate.tunnel.actor`、`dev.ate.tunnel.worker`）和注释
 请求字节是否上行而没有返回响应字节；它
 从不解析它们。当连接关闭时：
 - 对于 `UF`，隧道从未建立（拒绝 CONNECT、拨号失败、
 或连接超时），因此它标记该演员和工作人员的每个实时条目
 **陈旧**并删除当前绑定；- 建立一个未完成的请求后，它会标记它们
 **被宠坏了**，因为该请求可能已到达演员处。 
标记在路由器报告 `503` 之前就位：关闭
 回调在 `tcp_proxy` 的 close 内部运行，并且路由器在
 下一个事件循环迭代。从缓存路由的请求保存其条目
 直到它结束，所以即使在新的绑定取代它之后，标记也会到达它。
- **流重播 (`recreate_stream`)**：防止重复执行请求
 有副作用，仅在失败时才执行自动重放
 保证在请求到达上游参与者之前发生
 （缓存仅提供无实体请求）：
 - `421 Misdirected Request` 与 `x-ate-assignment-stale: true`（被拒绝）
 转发前的工作人员 `atunnel`）。 
- `503 Service Unavailable` 具有零字节上游故障响应标志：
 `UF`（上行连接失败/连接之前连接被拒绝
 建立）或 `UH`（集群中没有健康的上游主机）。 
- `503 Service Unavailable` 与 `UC`（上行连接终止）时
 请求路由的条目已过时且未损坏，并且
 响应代码详细信息以 `upstream_reset_before_response_started` 开头。 
在 CONNECT 路径上，被拒绝的隧道以 `503 UC` 的形式到达路由器，并且
 stale-but-not-spoiled 意味着条目上的请求在之后没有被切断
 到达演员。详细信息排除了 1xx，而路由器则没有
 转发，网络过滤器算作答案。 
其他 `503 UC` 和 `503 UR` 响应驱逐该条目但不会重播，
 将重试留给客户端。仅当绑定有效时，驱逐才会删除绑定
 仍然是请求使用的绑定，因此另一个请求了解了较新的绑定
 留下来。
## 过滤器配置
过滤器接受 `filter_config` 中的可选 JSON 配置对象
（空配置默认为 `{}`）：
|领域|类型 |默认|描述 |
|---|---|---|---|
| `cache_ttl_seconds` | `u64` | `5` |缓存的 Actor -> Worker 绑定的生存时间（以秒为单位）
| `atunnel_port` | `u16` | `443` |端口`atunnel`在worker上监听|
| `target_port_header` | `String` | `"x-ate-target-port"` |携带参与者目标端口到 `atunnel` 的请求标头 |
| `max_cached_actors` | `usize` | `10000` |每个 Envoy 工作线程缓存的大多数 actor |
## 指标
|专柜名称 |描述 |
|---|---|
| `ate_ingress_cache.hit` |当从缓存提供未过期的 Actor -> Worker 绑定时增加 |
| `ate_ingress_cache.miss` |当无实体请求在缓存中找不到未过期的绑定时增加 |
| `ate_ingress_cache.bypass` |当带有正文的请求跳过缓存查找并通过 `ext_proc` 路由时增加 |
| `ate_ingress_cache.eviction` |当过期或陈旧的缓存条目被逐出时增加 |
| `ate_ingress_cache.replay` |当通过 `recreate_stream` 重放过时的快速路径请求时增加 |
| `ate_ingress_cache.marked_stale` |当隧道以 `UF` 关闭并标记至少一个实时入口过时 (`tunnel_watcher`) 时增加 |
| `ate_ingress_cache.marked_spoiled` |当已建立的隧道由于未完成的请求而关闭并标记至少一个实时条目已损坏时增加 (`tunnel_watcher`) |
`hit`、`miss` 和 `bypass` 对过滤器解析参与者的请求进行分区
，所以可缓存请求的命中率为`hit / (hit + miss)`。特使的
Prometheus 端点导出计数器，其中 `.` 替换为 `_`，例如
`ate_ingress_cache_bypass`。
## 构建和测试
```bash
hack/test-dynamic-modules.sh
```

