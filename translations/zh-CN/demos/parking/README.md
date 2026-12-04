---
title: "Request Parking"
linkTitle: "Request Parking"
weight: 5
estimated_time: "10 mins"
card_icon: "fa-solid fa-traffic-light"
description: >
  Hold and retry inbound requests during momentary WorkerPool saturation instead of failing with 503.
---
# 请求停车演示
该演示展示了 `atenet` 路由器的**请求停车**功能：当
`WorkerPool` 暂时饱和，路由器*保留*（停放）入站
请求并重试简历，直到工作人员有空为止——而不是快速失败
与 `503`。
该设置是故意**超额订阅的**：一个由 2 个工作线程组成的池，其中包含多个工作线程
参与者运行计数器演示中的 `counter` 二进制文件。运行
`kubectl ate get actors -a ate-demo-parking` 查看每个 actor 属于哪个工作单元
被分配给.
请参阅 [docs/concepts/request-parking.md](../../docs/concepts/request-parking.md) 了解设计。
## 先决条件
- 安装了 Agent Substrate 的 k8s 集群，如 [快速入门](../../README.md#quickstart-development) 中所示
 （在 shell 中导出 `ATE_INSTALL_KIND=true`）或 [GKE 快速入门](../../README.md#gke-quickstart)。
- 安装时设置的快照位置 (`SNAPSHOT_LOCATION`)。该演示将其快照存储在那里。
## 如何在 Agent Substrate 上运行
### 1. 构建和部署
```bash
go run ./cmd/ate-setup deploy demo parking
```

该命令将：
- 使用 `ko` 构建 `counter` 工作负载映像。
- 创建 `ate-demo-parking` 命名空间和 **2 副本** `WorkerPool`
 （`parking`，来自 `parking.yaml.tmpl`）。
- 在其中创建 `ate-demo-parking` atespace 和 `parking` actor 模板
 （`parking-template.yaml.tmpl`，与`kubectl ate create actor-template`一起应用）。
- 等待池推出并构建模板的黄金快照。
### 2. 创建比工人更多的演员
演员住在演示的 **atespace** (`ate-demo-parking`) 中。 `--template`
命名模板，在 actor 的 atespace 中解析：
```bash
# Install the CLI as a kubectl plugin if not already installed
go install ./cmd/kubectl-ate

# 4 actors share a 2-worker pool -> oversubscribed.
for id in p1 p2 p3 p4; do
  kubectl ate create actor "$id" --atespace ate-demo-parking --template parking
done
```

### 3. 演员代理
```bash
kubectl ate proxy actor p1 8001:80 -a ate-demo-parking &
kubectl ate proxy actor p2 8002:80 -a ate-demo-parking &
kubectl ate proxy actor p3 8003:80 -a ate-demo-parking &
```

## 如何使用
停车功能**默认开启**（`--parked-request-budget=5s`，
`--parked-request-max=1024`)，因此您刚刚部署的集群已经停放。
### A. 观察 503 成为已服务的请求
通过请求两个演员来填充两个工人，留下他们 `RUNNING`：
```bash
curl -s http://localhost:8001
curl -s http://localhost:8002

kubectl ate get workers   # both workers are now bound to p1 and p2
kubectl ate get actors -a ate-demo-parking   # p1,p2 RUNNING; p3,p4 SUSPENDED
```

现在请求 **p3** 并计时。泳池已满，因此此请求**停车** —
当路由器重试恢复时，`curl` 挂起：
```bash
curl -s -w '\n-> HTTP %{http_code} in %{time_total}s\n' http://localhost:8003
```

当它挂起时，在 **第二个终端** 通过挂起 p1 来释放工人
（5s公园预算内）：
```bash
kubectl ate suspend actor p1 --atespace ate-demo-parking
```

回到第一个终端，停放的请求现在以 **`HTTP 200`** 完成，
`time_total` 显示等待工人的时间。禁止停车的情况下，
相同的请求将立即返回 **`503`**（参见 D 部分）。
### B. 在负载下查看它
`load.sh` 为每个参与者驱动一个并发请求→挂起循环。因为有
演员多于工人，池保持饱和；每个结束时的暂停
循环为竞争对手释放了一个工人（代替一个闲置的演员）。的
统计显示停车位吸收了争用：
```bash
./demos/parking/load.sh                 # 30s, actors p1 p2 p3 p4
# ==> results
#     total requests : 142
#     200 OK         : 142
#     503 unavailable: 0
#     200 latency    : avg 0.43s, slowest 6.12s  <- parked requests sit here
#     => 0 failures under saturation: parking absorbed the contention.
```

### C.观察停车状态
路由器的 `/statusz` 页面有一张**请求停车**卡。端口转发
状态端口并读取它（在 `load.sh` 生成负载时运行此命令以查看
非零 `active`):
```bash
kubectl -n ate-system port-forward deployment/atenet-router 4040:4040
curl -s 'http://localhost:4040/statusz?format=json' | jq .parking
# { "enabled": true, "active": 3, "max_parked": 1024, "max_wait": "5s" }
```

停车指标也会在路由器的指标端点上导出
（`--metrics-listen-addr`，集装箱港`9090`）：`atenet.router.parking.active`，
`atenet.router.parking.wait.duration`（标记为 `outcome`），以及
`atenet.router.parking.rejected`。
### D. 与禁止停车比较
关闭停车功能以查看旧的快速失败行为。将标志添加到路由器
容器的参数：
```bash
kubectl -n ate-system patch deployment atenet-router --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--parked-request-max=0"}]'
kubectl -n ate-system rollout status deployment/atenet-router
```

重新运行负载测试 — 现在瞬态饱和表面为 `503`s：
```bash
./demos/parking/load.sh
#     503 unavailable: 37
#     => 37 requests were shed with 503 (parking off, ...).
```

通过再次删除该标志来重新启用停车：
```bash
kubectl -n ate-system rollout undo deployment/atenet-router
```

> [!提示]
> 您可以调整停车而不是禁用它：添加 `--parked-request-budget=10s` 或
> `--parked-request-max=512` 到相同的参数列表。
## 如何卸载
删除演示 - 这会删除演示的参与者（暂停正在运行的参与者
首先）然后是模板、atespace、池和命名空间：
```bash
go run ./cmd/ate-setup delete demo parking
```
