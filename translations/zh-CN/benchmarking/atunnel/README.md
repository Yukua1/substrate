# 隧道基准测试
测量隧道（每个工作人员的入口和出口隧道）的 CPU 成本
和内存随着负载的增加。隧道启动并托管其参与者
工人自己的代码，在自己的过程中，所以这些数字是隧道独有的。
```mermaid
flowchart LR
    A["A: load generator"] -- traffic --> B["B: atunnel"]
    B -- traffic --> C["C: ingress actors<br/>and fake gateway"]
    A -. "reads B's CPU and memory" .-> B
```

生成器 (A) 通过隧道 (B) 将流量发送到伪造的隧道
在集群中进行对话 (C)。 A读取B的CPU和内存并打印a
每个场景的表。
## 跑步
仅限 Linux 容器：atunnel 创建真实的网络命名空间和 nftable
规则，所以它的容器是有特权的。在 macOS 上，Docker Desktop 提供了
Linux。
```sh
benchmarking/atunnel/run-docker.sh                                 # atunnel at 1 CPU, 1 GiB
benchmarking/atunnel/run-docker.sh --tunnel-cpus 2 --tunnel-memory 2g -- --rungs 2000,4000,8000
benchmarking/atunnel/run-docker.sh --cpuset-worker 0-3 --cpuset-rig 4-9 -- --scenarios Connect
```

`--` 之前的选项塑造容器（`--tunnel-cpus`、`--tunnel-memory`、
`--actors`、`--cpuset-worker`、`--cpuset-rig`)；之后的一切都去
`atunnel-bench load`（`--scenarios`、`--rungs`、`--step`、`--warmup`、`--workers`）。
每次运行都会写入 `benchmarking/atunnel/runs/<timestamp>/`：
`results.txt`、`results.json`、`profiles/`（CPU 和隧道的堆配置文件
每个梯级）和 `logs/`。只有 `results.txt` 和 `report.md`（如果你写）
一，保存在git中。打开个人资料
`go tool pprof -http=: runs/.../profiles/IngressH1-4000.cpu.pb.gz`。
## 它是如何工作的
基准测试是一个程序 `atunnel-bench`，每个进程都有一个子命令。
`run-docker.sh` 在一个 Docker 网络上的三个容器中运行它：
```mermaid
flowchart LR
    subgraph L["atunnel-load"]
        A["A: generator"]
    end
    subgraph W["atunnel-worker (privileged)"]
        B["B: atunnel<br/>own cgroup"]
        S["actor sandboxes:<br/>ingress actors,<br/>egress actor"]
    end
    subgraph K["atunnel-sink"]
        G["fake egress gateway"]
    end
    A -- "ingress: HTTPS :443, CONNECT :8443" --> B
    B -- "into each sandbox" --> S
    S -- "egress, redirected by nftables" --> B
    B -- "egress CONNECT" --> G
```

哪个子命令运行在哪里：
|子命令 |集装箱|运行 |
|---|---|---|
| `worker` | `atunnel-worker` |工人 Pod 的其余部分：假 atelet、自己的 cgroup 中的 `tunnel` 以及沙箱中的演员 |
| `tunnel` | `atunnel-worker`，由 `worker` 发起 | atunnel，用工人自己的代码托管参与者：测量的过程 |
| `ingress-actor`、`egress-actor` | `atunnel-worker`，沙箱内 |演员替身，由 `worker` 发起 |
| `sink` | `atunnel-sink` |假出口网关|
| `load` | `atunnel-load` |负载生成器|
| `pki` |在容器之前运行一次 |其他人共享的一次性证书|
### 什么是真实的
`atunnel-bench tunnel` 进行 `cmd/ateworker-gvisor` 的调用，在
相同的顺序：
- 启动时：`tunnel.Start` 带有工人自己的标志，通过
 `tunnel.RegisterFlags`；
- 每个演员：`tunnel.PrepareEgress`、`actornet.ServeSandbox`、
 `tunnel.ActivateEgress` 和 `tunnel.ActivateIngress`；
- 拆卸时：`tunnel.Deactivate`，然后关闭沙箱网络。
每个参与者都获得真实的网络命名空间、nftables 重定向、出口
沙箱中的侦听器和 DNS 中继，以及通过创建的证书
atunnel 自己的atelet 客户端。
### 什么是伪造的
|在工人|替身|
|---|---|
|作品集 | `worker` 服务于隧道进行的两个 atelet 呼叫、证书铸造和出口策略 |
|演员的程序接收请求|入口参与者：每个沙箱中的一个小型 HTTP 服务器 |
|演员的程序建立传出连接|每个沙箱中都有一个出口参与者； EgressIdleConns 将其连接分开，其他出口场景使用 actor-0 的 |
|路由器|生成器，呈现路由器的身份|
|出口网关| `sink`，具有真实网关的 Envoy HTTP/2 设置；它永远不会拨出|
| Pod 证书 |来自一次性 CA 的文件 |
### 如何测量隧道
- atunnel 在其自己的 cgroup 中运行，具有 CPU 和内存限制，并且没有交换，
 因此，超过限制就会导致 OOM 终止，就像在 pod 中一样。演员们跑到外面
 它。如果隧道死亡，`worker` 会记录它并启动一个新的隧道。
- 发电机是开环的：工作以固定速率安排，无论如何
 较早的请求会被接受，延迟时间是从每个单元到期的时间开始测量的。
- 对于每个梯级，生成器读取隧道的 `/stats`（CPU、内存、
 goroutine）当预热结束时、之后每 500 毫秒以及梯级结束时。
- atunnel 的进程还保存其他子命令的代码，但它从未保存过
 运行。这花费了大约 3 MB：托管 10 个参与者的隧道空闲时大约有 29 MB，
 与自行构建的 26 MB 相比。
## 场景
每个场景以 `--rungs` 中的每个速率运行（默认 `1000,2000,4000,8000`
每秒），每个 `--step`（10 秒），保留第一个 `--warmup`（2 秒）。
路由器通过其 `--upstream-connect` 设置的两种方式之一到达隧道
标志：通过 CONNECT 隧道（默认）或通过 HTTPS (`false`)。
|场景|路由器模式 |发送什么 |告诉你|
|---|---|---|---|
| IngressH1 | `--upstream-connect=false` |通过 HTTP/1.1 的 HTTPS GET 与 `:443` 保持活动状态，`ate-target-actor` 标头在参与者之间循环 |通过隧道反向代理的每个请求的 CPU |
| IngressH2 | `--upstream-connect=false` |与 HTTP/2 相同 |相同，复用|
|连接 |默认 |每单元：与 `:8443`、`CONNECT actor:80` 的新 TLS 连接，内部有一个 GET |建立隧道的成本，主要是 TLS 握手 |
|出口HTTP |要么 |沙箱内的普通 HTTP 保持活动状态 |重用连接上每个出口请求的 CPU |
|出口新连接 |要么 |与每个请求一个新连接相同|新出口连接的成本|
|出口空闲连接 |要么 |梯级是连接计数：以 200/s 打开，每个请求一个，保持 |每个开放隧道的内存，GC 后读取 |
|出口 TCP |要么 | 4 个连接尽可能快地写入 64 KiB 块；仅第一级| | 吞吐量和每字节CPU |
## 注意事项
- **未涵盖：** gVisor 本身、真正的路由器和网关以及参与者
 加载期间激活和停用。
- **共享机器。** 容器共享 Docker 主机的 CPU。固定它们
 除了 `--cpuset-worker` 和 `--cpuset-rig` 的清洁容量数字外。
- **临时端口。** Connect 和 EgressNewConnection 留下数以万计的端口
 TIME_WAIT 中的套接字数量。 `run-docker.sh` 拓宽了端口范围并使得
 `tcp_tw_reuse` 在其容器中，并且出口参与者在其容器中执行相同的操作
 沙箱。
- **堆数字**是 Go 的 `HeapInuse`；有关实时内容，请参阅
 EgressIdleConns 线，首先收集垃圾。