# benchmark-egress

`benchmark-egress`是出口规模测试的工作负载。它容纳了许多
CONNECT 隧道以固定的速度通过出口网关打开并报告内容
每条隧道都锯开，这样一次运行就可以计算出一条隧道花费网关的费用。
## 1. What the benchmark measures

该基准测试为目标队列确定了一个 `atenet-egress` 副本的大小：A 参与者，
每个到达C个目的地。它报告一条隧道和一个请求的成本
网关，以便队列的副本数量取决于队列大小，
一个副本的 CPU 和内存，以及这些成本。
Three terms:

- **隧道。** 从一名参与者到一个目的地的一个保持活动的 CONNECT
 服务，由参与者的第一个请求打开，并由以后的每个请求重用。 
它是网关成本衡量的单位：A 参与者超过 C 的团队
 服务拥有 A × C 隧道。
- **混合。**从第一个演员开始到最后一个演员的窗口
 已开通最后一条隧道。隧道建设期间，新隧道正在建设中
 已经打开携带重复请求，因此网关的 CPU 将设置与
 普通请求。
- **定居。** 混合窗口之后的时期，每条隧道
 已被重用，并且每个请求都会重用一个。没有任何设置；的
 网关的成本是按请求计算的。
结算周期直接给出了一次请求的费用。混合窗口
给出了一旦其请求定价为以下值时建立一条隧道的成本
结算率。
```mermaid
flowchart LR
  subgraph run ["one cell, in time"]
    t0(["t0<br/>first /start"]) --> B["blended window<br/>A tunnels open per interval,<br/>repeats on tunnels already open"]
    B --> t1(["t1<br/>last tunnel open"])
    t1 --> W["until every tunnel is reused<br/>(rounds ≥ 2, newConns flat)"]
    W --> t2(["t2"])
    t2 --> S["settled window<br/>A requests per interval,<br/>nothing set up"]
    S --> t3(["t3<br/>/stop"])
  end
  subgraph results ["what the cell reports"]
    RB["gateway CPU per tunnel opened"]
    RS["settled req/s per core<br/>p50, p99, p99.9, success rate<br/>Envoy heap"]
  end
  B -. "gateway CPU over t0..t1,<br/>minus its requests at the settled price" .-> RB
  S -. "read over t2..t3" .-> RS
```

一个单元是一种舰队规模和一种协议。它报告：
- **每个核心的已解决请求数。** 每个隧道每个网关核心的吞吐量
 存在。它的倒数是一个请求的 CPU 成本。
- **打开每个隧道的网关 CPU。** 设置一个隧道的 CPU 毫秒数，
 其请求被取消的成本。
- **每个隧道的特使堆。** 一个持有隧道的堆的 KiB 添加。
- **解决了 p50、p99、p99.9 和成功率。** 重复请求的延迟为
 参与者看到它，以及获得 HTTP 200 的份额。跨机队规模持平
 意味着在读取成本时网关未饱和。
The costs price held tunnels, not tunnels that reconnect. Section 6 lists the
checks a cell must pass before its numbers count.

假设网关的
成本在隧道和请求中是线性的；堆斜率和延迟
机队规模是对它的检查。舰队内存是A×C隧道次
每个隧道堆；它的 CPU 是请求率乘以每个请求的 CPU，加上
隧道打开率乘以每个打开隧道的 CPU。每一项除以什么
副本有，是副本计数，并且队列需要两者中较大的一个。
```mermaid
flowchart LR
  subgraph fleet ["fleet to size"]
    T["A × C tunnels"]
    R["request rate,<br/>tunnel open rate"]
  end
  subgraph measured ["measured here, on one replica"]
    H["heap per tunnel"]
    Q["CPU per request,<br/>CPU per tunnel opened"]
  end
  T --> M["memory needed<br/>= A × C × heap per tunnel"]
  H --> M
  R --> P["CPU needed<br/>= rate × CPU per request<br/>+ open rate × CPU per tunnel opened"]
  Q --> P
  M -- "÷ one replica's memory" --> NM["replicas, by memory"]
  P -- "÷ one replica's cores" --> NC["replicas, by CPU"]
  NM --> N["replica count = max of the two"]
  NC --> N
```

## 2. 拓扑结构
```mermaid
flowchart LR
  D[driver] -- "/start, /stats, /collect, /stop<br/>through the router" --> A["A actors"]
  D -- "gateway CPU" --> P[Prometheus]
  A -- "C CONNECT tunnels,<br/>one GET per period on each" --> G["egress gateway<br/>(proxy, the system under test)"]
  G -. "forwarded" .-> S["Services 0 to C-1"] --> T[target Deployment]
  P -- "scrapes cAdvisor<br/>on the gateway's node" --> G
```

每个虚线箭头都是演员要求的连接：演员拨打
服务名称，网关检查出口策略并转发字节。
- **`benchmark-egress actor`** runs inside each Actor and serves its control
  routes on port 80. Once started, it holds one CONNECT tunnel per endpoint
  through the gateway and sends a `GET` on each at a fixed pace, and it serves
  what it measures as window cuts over `/collect`. The actor's egress policy
  must name every endpoint hostname. Section 3 has the routes and the
  workflow, section 5 the window cuts.
- **Egress gateway.** One `atenet-egress` replica in its sdsmint deployment,
  the system under test. It carries one CONNECT tunnel per actor and
  destination, terminates the actor's TLS on HTTPS runs, and checks the egress
  policy on every request.
- **Endpoints and `benchmark-egress target`.** C ClusterIP Services,
  `egress-target-0` to `egress-target-<C-1>`, in namespace
  `egress-tests-targets`, all in front of one Deployment of
  `benchmark-egress target`. Each Service is a distinct hostname, so each is
  its own tunnel. The target answers every `GET /` with a 200 and a small fixed
  body, over plain HTTP and, given a certificate, HTTPS. Each Service maps to
  its own backend port, from the ranges in `--listen-ports` and
  `--tls-listen-ports`: Services on distinct ClusterIPs that share one backend
  port can hand the target two connections with the same 4-tuple. The driver
  issues the HTTPS certificate for `*.egress-tests-targets.svc.cluster.local`
  from a throwaway CA that is name-constrained to
  `egress-tests-targets.svc.cluster.local`.
- **Prometheus.** Scrapes the gateway node's cAdvisor for the gateway's CPU.
  It belongs to the benchmark's deployment, not to the actor, which does not
  know it exists.
- **Driver.** Sets up the run and starts the A actors. It reaches each actor
  through the atenet router: it posts `/start`, polls `/stats` for the gates,
  posts `/collect` at the instants that bound each window, and posts `/stop`.
  It merges the cuts and reads the gateway's CPU from Prometheus at the same
  instants, section 6.

在 HTTPS 上运行的一个请求会跨越两个 TLS 会话，每个会话信任不同的会话
加利福尼亚州：
```mermaid
sequenceDiagram
  participant A as actor
  participant G as egress gateway
  participant T as target
  A->>G: CONNECT egress-target-i:443
  Note over A,G: egress policy checked
  A->>G: TLS handshake
  Note over A,G: gateway terminates with a MITM cert<br/>actor trusts the MITM CA via SSL_CERT_FILE
  G->>T: TLS handshake
  Note over G,T: target presents *.egress-tests-targets.svc.cluster.local<br/>gateway trusts the driver's throwaway CA
  A->>G: GET /
  G->>T: GET /
  T-->>G: 200
  G-->>A: 200
```

部署脚本和遥测堆栈位于 `benchmarking/egress-tunnels/` 中，
这个目录中的驱动程序是后来的PR。
## 3. 演员做什么
演员在 `/readyz`、`/start`、`/stats`、`/collect` 和 `/stop` 上服务
端口 80，每个应答都携带 `Benchmark-Egress-Protocol: 2`，即
司机要求拒绝另一份合同而不是误读：图像
将他们的测量结果推送到 OTLP 发送 1 并且不服务 `/collect`。它
有两种状态，空闲和运行，驱动程序看到的每个代码都在这个
表：
|路线 |闲置|跑步|
|---|---|---|
| `GET /readyz` | 200 | 200 200 | 200
| `POST /start` | 204，身体不好就400 | 409 | 409
| `GET /stats` | 404 | 404 200 | 200
| `POST /collect?window=N` | 404 | 404 200有窗； 400 表示 `window` 丢失或格式错误，409 表示 ID 顺序不正确 |
| `POST /stop` | 200 带有最后一个循环的最终计数器和尾窗口，如果没有则为 404 |每个 goroutine 退出后，最终计数器为 200 |
从演员的角度来看，跑步：
1. **启动空闲。** actor 在 `/start` 之前不发送任何内容，因为 actor
 从任何出口策略存在之前拍摄的黄金快照进行恢复。 
`/readyz` 从启动时回答 200。
2. **`POST /start`.** 驱动程序发送一个JSON对象；未知字段是
 被忽略。 `endpoints`为必填项，其余默认。
   | Field | Meaning |
   |---|---|
   | `endpoints` | C, 1 to 1024. |
   | `intervalMs` | Pacing. Endpoint *i* opens *i* intervals after `/start`, and each endpoint is then requested once per C × `intervalMs`. Zero sends back to back. |
   | `offsetMs` | This actor's phase: endpoint *i* opens at `offsetMs` + *i* × `intervalMs`. At most C × `intervalMs`; see below for how a driver picks it. |
   | `scheme` | `http` (default) or `https`. |
   | `requestTimeoutMs` | Bound on one request, handshake included; default 5000. |

   
```json
   {"endpoints": 1000, "intervalMs": 100, "scheme": "https"}
   
```

Actor 创建它的工具，为每个端点启动一个 goroutine，并且
 在发送任何请求之前，一旦存在就回答 204。它不
 探测端点。
3. **循环。** Goroutine *i* 等待 `offsetMs` + *i* × `intervalMs`，所以 C
 握手不会立即到达网关，然后发送第一个 `GET`。 
完成后，无论成功与否，端点都被视为已打开；当
 最后一张打开时，演员盖上了`openingDone`的印记。从那时起它发送
 开盘时，每个周期有一个 `GET`，最多有一个
 每个端点正在运行的请求。比延迟时间更持久的请求
 仅其自己的端点，其下一个请求与慢速端点一起开始
 返回。客户端为每个端点保留一个连接并且从不关闭它
 用于空转。
4. **`GET /stats`.** 驱动程序轮询第 6 部分的门。读取
 不消耗任何东西；有效负载位于第 5 节中。
5. **`POST /collect?window=N`.** 司机将其贴在车窗边缘。它
 切割窗口 N：自上一个窗口以来的计数器和四个分布
 剪切，在每个记录都被锁定的情况下，因此没有样本落在两者之间。 
窗口 ID 从 1 开始，第一次剪切涵盖了自 `/start` 以来的所有内容。 
最后一次剪切后的id剪切一个新窗口；最后一个剪辑的 ID 答案
 再次从缓存中删除，因此丢失的答案需要重试而不是
 窗户；任何其他 id 都是 409，正文会命名下一个 id。缺失或
 格式错误的 `window` 为 400。`?endpoints=1` 的工作方式与 `/stats` 相同。有效载荷
 在第 5 节中。
6. **`POST /stop`.** Actor 等待每个 goroutine，释放
 仪器，并像 `/collect` 一样回答自上次以来剩下的内容
 cut，尾部窗口，带有第 5 节的最终计数器。请求 cut
 下车经站不计算在内。
出了什么问题，以及各方对此采取的措施：
- 缺少出口策略或服务不会导致 `/start` 失败；它显示为
 `/stats` 中的错误。
- 重新启动的演员再次闲置，没有保留任何内容，并且在下一个之后
 `/start` 其计数器从零开始。 404 或 drop 告诉司机
 演员重新开始；第 6 节说明了它的作用。
- 答案丢失的 `/collect` 使用相同的 id 再次询问，并且
 从缓存中回答。第二个读者或跳过的 ID 会得到 409。
- 一个丢失答案的`/stop`被再次询问：演员保留最后的
 计数器和尾窗直到下一个`/start`。
- 重拨，在 `newConns` 中再拨一次，意味着网关切断隧道或
 对其的请求超时。网关重置一条保持安静的隧道
 它的流空闲超时，默认为 5 分钟，因此请保留每个端点
 期间，C × `intervalMs`，在其下方。
只有参与者的相位模数 `intervalMs` 对舰队很重要：一旦开始
它以 `/start` + `offsetMs` + k × `intervalMs` 发送。司机给演员 k
A `offsetMs` = ⌊k × `intervalMs` / A⌋，均匀分布相位；一个
从 [0, `intervalMs`) 均匀抽取也差不多，但需要它的种子
记录了。四位使用 `intervalMs` 100 的演员：
| Offsets | Fleet sends in each interval |
|---|---|
| 0, 0, 0, 0 | 4 at 0 ms |
| 0, 25, 50, 75 | 1 at 0, 25, 50, 75 ms |

The offset lives on the actor because the router's fan-out of `/start` sets
each actor's real phase, and the driver does not control it.

根据这些规则，参与者在整个运行过程中每个时间间隔发送一个请求，
并持有C 隧道。
## 4. 跑步过程中的交通状况
网关上的车队负载应该在每个阶段内保持平稳，并且
仅在相位边缘发生变化，因此一个窗口的成本就是一个窗口的成本
一种工作。运行有四个阶段：
|相|结束时间 |各演员发|机队按间隔发送 |网关设置 |
|---|---|---|---|---|
|开始|每个演员都回答了`/start`。 |还什么都没有。 |没有什么。 |没有什么。路由器将 `/start` 扇出，每个参与者的真实相位是其 `/start` 到达的时刻加上其偏移量。 |
|开幕|最后一个参与者打开它的最后一个端点：混合窗口的末端。 |它在每个时间间隔内向多个端点发出第一个请求，并在已打开的端点上重复请求。 | A 打开加上重复。 |每个区间有 A 个隧道，C 个区间。 |
|已入驻 |司机发布`/stop`。 |每个时间间隔一个请求；每个端点每 C 间隔一次。 | A 请求，按偏移量分布在整个区间内。 |没有什么。每条隧道都被保留并重复使用。 |
|停止|每个演员都回答了`/stop`。 |没有什么;飞行中的请求完成。 |没有什么。 |没有什么。当演员的客户退出时，A × C 隧道关闭。 |
在一个 Actor 中，C 端点相距一间隔，并且每个端点都保持其
从开放开始的那一刻起就有自己的时期，所以演员的比率是一
每个时间间隔的请求，无论请求花费多长时间。整个舰队
偏移量将 A 参与者放置在一个间隔的不同点上，因此网关
看到 A 请求分散在每个间隔中，而不是一次请求 A。
运行中的一些事情是在演员之间协调的，如果不去管的话，
在统一费率之上添加周期性突发：
|活动 |期间 |加载|该设计如何降低窗户成本？
|---|---|---|---|
|司机的`/stats`民意调查|民意调查期间。 | A 请求通过入口路由器，没有通过网关。 |司机在投票期间分散投票；读取不消耗任何内容。 |
|隧道空闲时重置 | C×`intervalMs`。 |每个端点每个周期重拨一次：每个周期第二次打开波。 |小区在网关的流空闲超时时间内保持C×`intervalMs`，默认5分钟； `longestGap` 和 `newConns` 在没有显示时显示。 |
|网关的DNS刷新|每个主机名 60 秒。 |每个主机名一次查找。 |每个时间间隔首先解析一个主机名，因此它们的刷新以相同的方式传播。 |
| `/stop` |一次。 | A × C 隧道在扇出窗口内关闭。 |停止边缘位于两个窗口之外；上面什么也没有读到。 |
|收集轮|每个窗口边缘一次：`t1` 处的 `/collect` 和 `t2`、`t3` 处的 `/stop`。 | A 请求通过入口路由器，没有通过网关。 |边缘是唯一被读取的时刻；超时的 Actor 会通过 id 重试，并且是同一个窗口，并且在已确定的窗口中不会定期运行。 |
## 5. 演员报告的内容
演员报道了两条道路。 `GET /stats` 回答一个小的 JSON 对象，
自 `/start` 以来累计的计数器，用于驾驶员的门和进度：
轮询它，它不消耗任何东西。结果的所有内容都是计算出来的，相同
计数器和四个延迟分布，参与者充当窗口切割
在 `POST /collect?window=N` 上，每个车窗边缘进行一次切割，然后驾驶员合并
他们。演员保留一个窗口状态，最后一个剪辑由其 id 键入，
因此，丢失的答案会被再次询问，并且需要重试，而不需要其他任何费用。
### 5.1 `GET /stats` and `POST /stop`

Durations are Go `time.Duration` values, nanoseconds. `/collect` and `/stop`
answer the same object with `distributions` added, section 5.2. The
per-endpoint list comes only with `?endpoints=1`, on any of the three, a
repeated `/collect` or `/stop` included.

|领域|它包含什么 |用于 |
|---|---|---|
| `scheme` | `http` 或 `https`。 |正在使用的方案。 |
| `elapsed` |自 `/start` 以来的时间。 |两次民意调查之间的比率。 |
| `requests`、`successes` |请求已完成；没有错误的 HTTP 200 表示成功。 |进步; `requests` 宕机意味着重新启动。 |
| `newConns` |在新拨打的连接上发送的请求。 |每个端点一个是隧道。更多的是网关切断隧道或请求超时后重新连接。 |
| `opened` |第一个请求已完成的端点。 |该演员的开场进度； | C 上的大门。
| `openingDone` |最后一个端点打开时已过去；直到那时为零。 |添加到该演员的 `/start` 时间中，最新的跨演员结束了混合窗口。 |
| `requestsAtOpeningDone` | `requests` 在同一时刻；直到那时为零。 |该演员的请求计入其自己的开场白，第 6 节。
| `rounds` |由最少访问的端点完成的请求。 |两个意味着每条隧道都被重新利用；已定的门。 |
| `longestGap` |一个端点上两个连续请求之间的最长时间。 |是否有任何隧道安静了足够长的时间以进行重置。 |
| `errors` |按类别划分的故障，例如`timeout`、`connection reset`、`HTTP 403`；每类看到一个条目。 |每种故障模式一类。 |
| `endpoints` |每个端点，按编号：`requests`、`errors`、`longestGap`。仅限 `?endpoints=1`。 |命名失败或安静的隧道。 |
在 C = 1024 时，`/stats` 约为 250 字节，端点列表约为 60 KB
更多。
```json
{
  "scheme": "https", "elapsed": 612000000000,
  "requests": 61440, "successes": 61437, "newConns": 1024, "opened": 1024,
  "openingDone": 102400000000, "requestsAtOpeningDone": 1536,
  "rounds": 60, "longestGap": 102600000000,
  "errors": {"timeout": 3}
}
```

### 5.2 窗口切割
A cut，`/collect` 和 `/stop` 的答案，持有计数器 5.1 和
`distributions` 下的四个分布，每个分布自上一个分布以来记录
剪切，或者从 `/start` 开始：
|分销|它包含什么 |
|---|---|
| `opening` |成功的第一个请求：隧道设置延迟。 |
| `latency` |成功的重复请求：已确定的分位数，其中没有握手。 |
| `dns`、`tls` |请求执行时的查找和握手时间。两者都没有出现在固定的窗户切口中。 |
每个分布都是其窗口的 OTel 直方图数据点：
|领域|它包含什么 |
|---|---|
| `bounds` |有限桶的上限，以秒为单位。 |
| `bucketCounts` |每个桶计数一次，最后加上溢出桶。每个桶，不累积。 |
| `count`、`sum` |窗口中的样本及其总数（秒）。 |
| `min`、`max` |窗口中最小和最大的样本。 |
窗口中没有样本的分布不存在。 `max` 是准确的。
The histograms share one set of bounds, 20 per decade from 1 µs to 63.1 s,
157 values, the same in every actor and every image, and the bounds travel in
the payload, so a merge across actors with differing bounds is refused and
names the differing index. Neighboring bounds differ by about 12%, which sets
the resolution: a quantile is within one bucket step of the true value, and
two runs whose quantiles fall within one step are indistinguishable.

每个端点的行不在剪切中，除非 `?endpoints=1` 要求它们：
C = 1024 跨越 1000 个参与者，每轮将有 100 万行。
它们是为一个调试一个演员的人留下的。
当 C = 1024 时，`/collect` 约为 7 KB，`?endpoints=1` 约为 63 KB。
```json
{
  "scheme": "https", "elapsed": 612000000000,
  "requests": 61440, "successes": 61437, "newConns": 1024, "opened": 1024,
  "openingDone": 102400000000, "requestsAtOpeningDone": 1536,
  "rounds": 60, "longestGap": 102600000000,
  "errors": {"timeout": 3},
  "distributions": {
    "latency": {
      "bounds": [0.000001, 0.000001122, "... 157 values ...", 63.1],
      "bucketCounts": [0, 0, "... 158 values ...", 0],
      "count": 60413, "sum": 181.2, "min": 0.00091, "max": 2.31
    }
  }
}
```

## 6. 运行计算什么
司机是下一个公关。这部分就是它执行的契约。
司机轮询每个演员的 `/stats` 是否有门，并记录了 4 个
瞬间：`t0`，第一个`/start`； `t1`，当每个演员的`opened`都是C时，
混合窗口的末尾； `t2`，当每个演员的 `rounds` 至少为
两次和 `newConns` 在两次民意调查之间持平，即结算窗口的开始；
`t3`、`t2` 加上单元格发布 `/stop` 时的持续时间。在 `t1` 和 `t2`
它向具有相同窗口 id 的每个 actor 发布一个 `/collect`，因此一个窗口是
一艘在整个舰队中收集一轮；失败或超时的一轮
对于那些具有相同 id 且在同一窗口的 actor 会重试。
第一次剪辑涵盖了自 `/start` 以来的所有内容，`t3` 的 `/stop` 是
最后一次切割，固定的窗口。网关的CPU是
同时从 Prometheus 读取数据，因此网关的 CPU 和
演员的计数在驾驶员选择的瞬间读取，没有滞后
需要修正。
参与者之间的合并发生在驱动程序中的每个字段中：
|规则|领域 |
|---|---|
|总和|每级 `requests`、`successes`、`newConns`、`opened`、`errors` |
|最大| `openingDone`、`longestGap` |
|分钟 | `rounds` |
| `Merge`，一桶一桶 | `distributions`：每个边界必须相等；新增`bucketCounts`、`count`、`sum`； `min` 和 `max` 拍摄 |
|每个演员都回答了|存在：只有当每个演员都回答完后，一轮才会合并 |
|结果 |从回合开始|
|---|---|
|窗口中的请求 | `requests` 总结窗户的切口 |
|成功率| `successes` 优于 `requests`，两者相加 |
|已解决 p50、p99、p99.9 |合并后的 `latency` 上的 `Quantile`：保存排名的桶的上限，上限为 `max`；溢出桶中的排名读取为 `max` |
|已结算最高限额 |合并后的`latency`的`max` |
|混合端|每个演员，其 `/start` 时间加上 `openingDone`；最新的是`t1` |
|窗口中的网关CPU | `sum(container_cpu_usage_seconds_total{pod=~"atenet-egress.*", container=~"envoy|ext-proc|sdsmint"})` 作为每个边缘的即时查询，来自网关节点的 cAdvisor 抓取；窗户就是区别|
|存在 |每个演员都回答了这一轮|
`rate` 和 `increase` 不用于网关的 CPU：它们推断
超出范围并丢失第一个样本。
单元格的结果来自两个窗口。混合窗口从
从最初的`/start`到最新的`openingDone`，每个演员都有自己的移动
`/start`时间。演员的 `openingDone` 从其 `/start` 开始计数，因此每个
演员的窗户也覆盖了它的`offsetMs`。固定窗口启动一次
每个演员都开过了，每个演员的`rounds`都达到了两个，查了一下
演员之前的总和，和 `newConns` 在两次民意调查之间持平。两位演员和
两个端点，相隔 100 毫秒，同时启动，参与者 2 具有
50 毫秒偏移和缓慢的第二次打开：
```mermaid
sequenceDiagram
  autonumber
  participant A1 as Actor 1
  participant A2 as Actor 2
  participant S0 as Service 0
  participant S1 as Service 1
  rect rgb(240, 248, 255)
    A1->>+S0: open (t=0ms)
    S0-->>-A1: done (t=20ms)
    A2->>+S0: open (t=50ms, offset)
    S0-->>-A2: done (t=70ms)
    A1->>+S1: open (t=100ms)
    S1-->>-A1: done (t=120ms)
    A2->>+S1: open, SLOW (t=150ms)
    Note over A1,S1: Repeat requests begin while the slow open is still pending
    A1->>S0: repeat (t=200ms)
    A2->>S0: repeat (t=250ms)
    A1->>S1: repeat (t=300ms)
    S1-->>-A2: latest openingDone (t=320ms)
  end
  Note over A1,S1: Settled, after the blended window
  A2->>S1: repeat (t=350ms)
  A1->>S0: repeat (t=400ms)
  A2->>S0: repeat (t=450ms)
  A1->>S1: repeat (t=500ms)
```

两个演员的第一次重复都落在混合窗口内，因为它结束了
当最慢的演员完成最后一次开放时。偏移量将 actor 2 的发送
位于 actor 1 的中间，因此两者每 50 毫秒一起发送一个请求
而不是每 100 毫秒两次；没有它，演员 2 的每次发送都会重合
与演员 1 之一。该窗口中网关的 CPU 支付了四个隧道的费用
设置以及其中的每个请求；结算费率对每个请求进行定价，
首先对每个隧道进行设置，剩下的就是设置。 `t1` 是
驱动程序读取网关的 CPU 的边缘，并且第一个切割的
`requests`，跨参与者的总和，是窗口的请求计数
`t0..t1`； `requestsAtOpeningDone` 由 `/stats` 求和，是每个位置的计数
演员自己的开场结束，仅用于开场。
|结果 |来源 |如何计算 |
|---|---|---|
|每个网关核心的已解决请求数 |演员+网关|在已解决的窗口中完成的请求除以同一窗口中网关 Pod 的 CPU 秒数，两者都通过 `t2..t3`：已解决的切割的 `requests` 求和，以及网关的 CPU 在两个边缘读取。 |
|每个隧道打开的网关 CPU |演员+网关|混合窗口的网关 CPU 减去其中按已结算的每个请求成本定价的每个请求，再除以打开的隧道。剩下的就是单独设置，与步调无关，假设开放隧道上的请求在任一窗口中的成本相同。在结算窗口之后计算，因为它需要结算利率。 |
|使者堆|网关|小区内`server.memory_allocated`的最大值；每隧道成本是车队规模之间的斜率。 |
|已解决 p50、p99、p99.9 |演员 | `Quantile` 在固定切割的合并 `latency` 上，报告为铲斗上边缘，铲斗分辨率为 12%。 |
|已结算最高限额 |演员 |已解决的`max`合并为`latency`。 |
|成功率|演员 |在窗口切口中，`successes` 优于 `requests`。 |
|运行有效性|演员+网关| `opened` 之和等于 A × C，并且 `newConns` 不会移过 `t2..t3`（第一个失败的请求将其端点计为打开状态，并在一个周期后拨打其隧道，因此两者不必相等）； `max(longestGap)` 处于流空闲超时状态； `dns` 和 `tls` 不在固定窗口的剪切中；每个演员都回答了这一轮； `cluster.mitm_internal.upstream_cx_active` 等于 A × C，`upstream_cx_total` 与 `t2..t3` 持平； `http.egress_connect.downstream_rq_idle_timeout`、`downstream_cx_idle_timeout` 和 `downstream_cx_protocol_error` 不动。 |
该设计的两个限制已被接受并在此说明，而不是起作用
周围。窗口边缘是精确切割的，并且 `max` 是精确的，所以都没有读取
其中包括滞后或丢失的最大值。
- **一轮收集是 A 次往返。** 一轮是通过
 入口路由器，每个内部路由器的客户端超时。缓慢的舰队使得
 一轮需要几秒，超时的actor通过id重试；的
 重试是同一个窗口。
- **在窗口内重新启动会使单元格无效。** `requests` 发生了
 两次读取之间的 down 或 404 意味着 actor 重新启动。它的窗户
 因为最后一次切割已经消失，并且驱动程序将单元格标记为无效而不是
 而不是推理差距。
## 7. 决定和替代方案
|决定|选择|而不是 |因为|
|---|---|---|---|
|节目 |一个二进制文件 `benchmark-egress`，每个程序有一个子命令。 |每个程序一张图像。 |构建、发布和固定一张图像。 |
|合同| HTTP 上的纯 JSON； Go 类型位于 actor 包中。 | Protobuf 或 OpenTelemetry 数据类型。 |驱动程序仅使用标准库来解码报告。 |
| `/stats` 有效负载 |仅累积计数器，C = 1024 时约 250 字节。计数器加上四个延迟分布。 |足够便宜，可以对一千名演员进行投票；发行版不在有效负载中，包为它们命名并保留它们的边界。 |
|合约版|每个答案都`Benchmark-Egress-Protocol: 2`。 |路径或正文中的版本。 |司机拒绝了讲另一份合同而不是误读其报告的演员；发送的 OTLP 图像 1。
|目标证书|一次性 CA 名称限制为 `egress-tests-targets.svc.cluster.local`。 |集群 CA，或自签名叶。 |驾驶员颁发的证书只能保证测试本身的服务。 |
|循环开始 |在`POST /start`上。 |启动时。 |每个参与者都会从任何出口策略存在之前拍摄的黄金快照进行恢复。 |
|相位偏移|论演员，`offsetMs`。 |司机发出交错的 `/start` 帖子。 |路由器的扇出设置每个参与者的真正开始，因此参与者是唯一可以设置阶段的地方。 |
|踱步|每个端点一个代码，永不重置。 |共享代码，或每次请求后的睡眠。 |慢速请求会跳过其时隙而不是移动相位；演员的速率保持为每个间隔一个请求。 |
|测量路径|演员在 `/collect?window=N` 上提供的窗口剪切，合并到驱动程序中。 |累计 OTLP 推送到从 Prometheus 读取的收集器，并且 Prometheus 抓取参与者。 |精确的窗口边缘和精确的最大值；没有测量流量通过被测系统；除了参与者图像和策略之外，无需在集群上部署或证明任何内容；丢失的答案是通过 id 重试。该推送是在 GKE 上构建和测量的：它在网关上的成本低于运行间的噪音，并且 PromQL 与参与者自己的计数器一致在 1% 以内，但最大值丢失了，并且管道添加了 5 个移动部件。路由器仅通过标头到达参与者，因此没有抓取工具可以瞄准参与者。 |
|窗口状态 |最后的剪辑，已缓存，由其 id 键入。 |演员或每一个剪辑都没有保留。 |丢失的答案会被 id 再次询问，且无需任何费用；跳过的或更旧的 ID 是 409，因此会看到第二个读者。 ||暂时性 | Delta，每次切割。 |累计。 |剪切就是窗口：无需减去任何内容，并且边缘是精确的，因为剪切发生在每个记录所采用的锁定下。 |
|阅读结果 |在司机选择的时刻切入。 |针对商店的即时查询，延迟后读取。 |参与者的计数和网关的 CPU 在同一时刻被读取，并且不需要滞后校正。 |
|跨参与者合并 |驱动程序中的 `Merge`。 |在 PromQL 中。 |每个参与者共享一个边界集，并且边界在有效负载中传播，因此合并是精确的，并且拒绝而不是混合不同的边界集。 |
|每个端点行|仅落后于`?endpoints=1`。 |在每次剪切或导出时都带有 `endpoint` 属性。 |在 C = 1024 的情况下，每轮有 100 万次排行，涉及 1000 名演员。 |