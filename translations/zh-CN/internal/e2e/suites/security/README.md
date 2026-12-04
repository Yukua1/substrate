# 安全 e2e 套件
Substrate 隔离边界的端到端测试。这是运行手册
用于在本地集群上运行它们并观察它们在运行时所做的事情
他们跑。
Prereqs: Go, kubectl, a running Docker. kind is auto-managed.

## 运行安全测试的步骤
1. Create the cluster (in the repo root):

```
hack/create-kind-cluster.sh
```

2. 安装控制平面（缓慢步骤 — 拉动约 570 MB）：
```
go run ./cmd/ate-setup --kind deploy ate-system --credential-provider='{"name":"k8s.io"}'
```

Stop here — the NFS/CSI and demo steps CI runs are for other suites; this suite needs none of them.

3. Run the cross-atespace isolation test:

```
hack/run-e2e-kind.sh ./internal/e2e/suites/security -v -run TestCrossAtespaceIsolation
```

包装器设置 KO_DOCKER_REPO、BUCKET_NAME、kube 上下文，并通过 ko 构建探针映像。要仅运行持久安装和主机状态子测试并跳过标记范围子测试：
```
hack/run-e2e-kind.sh ./internal/e2e/suites/security -v \
  -run 'TestCrossAtespaceIsolation/(VictimDurableMarkerNotVisibleThroughAttackerMount|VictimHostStateNotReachableFromAttackerSandbox)'
```

请注意，设置（受害者运行/写入/挂起，攻击者重用）无论如何都会运行 - 子测试过滤器仅选择执行哪些断言。
4. 发生故障时，失败的套件会保留其名称空间，以便您可以读取工作日志：

kubectl get ns -l ate.dev/e2e
kubectl -n <ns> 日志 <worker-pod> -c ateworker
KIND_CLUSTER_NAME=kind hack/cleanup-e2e.sh # 完成后回收


## Run the GitHub checks locally

PR 工作流程 (`.github/workflows/pr-workflow.yaml`) 运行三项检查：
`run-tests`、`E2E (<dataplane>)` 和 `e2e-test`，仅聚合
端到端矩阵。他们每个人都编译这个套件，所以这里出现构建错误
这三个都失败了。
速度快，无需集群。这就是 CI 的 `run-tests` 和 `verify` 作业的作用，减去
JUnit 包装，它还对每个 E2E 套件进行类型检查：
```
go vet ./... && go test -race ./... && hack/verify-all.sh && (cd tools/apitool && go test -race ./...)
```

`hack/verify-all.sh` runs gofmt, boilerplate, licenses, go.mod, metrics
registry, and generated-code checks.
Commit or stash first: the generated-code check refuses a dirty tree. The
metrics check needs Docker or a local `weaver` at the version pinned in
`hack/verify/metrics.sh`. The root-gated tests CI runs under sudo need Linux:

```
hack/run-root-tests.sh -race -v
```

完整的端到端，与 CI 的 gVisor 通道相同。执行上面的步骤 1 和 2，然后运行
使用 CI 标志代替步骤 3 中的 `-run` 过滤器的套件：
```
hack/run-e2e-kind.sh -v -args --no-color
```

CI 还部署了 NFS CSI 驱动程序和之前的演示，并重复
使用 `E2E_SANDBOX_CLASS=microvm` 运行。对于这间套房来说，两者都不重要。
## 测试运行时运行的命令以观察
观察生命周期（在测试启动之前/测试启动时首先启动这些）
# 两个 atespace 命名空间出现和消失——这是运行的心跳
kubectl get ns -l ate.dev/e2e -w
# 一个共享的工作 Pod：观察受害者的 Pod 被重用，而不是被替换
kubectl get pods -n ate-e2e-sec-a -w
重用本身（测试点）
Actor 不在 k8s 中，因此请使用该插件。在这里您可以看到受害者 B 运行、暂停，然后攻击者 A 绑定到同一个工作线程：

# Actor 状态 + Worker 分配，先空间 B（受害者），然后空间 A（攻击者）
watch -n1 'kubectl ate get actor -a ate-e2e-sec-b;回声——； kubectl ate get actor -a ate-e2e-sec-a'
# 每个参与者在哪个工作线程上 - 名称应该在两个 atespace 中匹配
kubectl 吃了得到工人
kubectl 吃掉了顶级工人 # 容量：使用的 Actor/总数（您将看到 1/1，然后是 0/1，然后是 1/1）
B 的受害者显示的工作人员名称以及 A 的攻击者在挂起后显示的工作人员名称与 requireReusedWorker 断言的字符串相同。现场观看比赛是该检查的手动版本。
主机上的共享worker pod
# 轮流容纳两个演员的 Pod
kubectl get pods -n ate-e2e-sec-a -o 宽
# 工作日志 — 沙箱生命周期、检查点、恢复
kubectl 日志-n ate-e2e-sec-a -l app=ateworker -c ateworker -f
# 主机状态探测所针对的主机上每个参与者的布局。
# 两个 UID 键控的持久目录（受害者的 + 攻击者的）在这里并排存在：
POD=$(kubectl get pods -n ate-e2e-sec-a -l app=ateworker -o name | head -1)
kubectl exec -n ate-e2e-sec-a "$POD" -c ateworker -- ls -la /var/lib/ateworker-gvisor/actors
控制平面/快照（用于标记范围子测试）
kubectl ate get Tags -a ate-e2e-sec-a # atespace-a-tag 在最后一个子测试中出现
kubectl ate get atespaces # ate-e2e-sec-a / -b 实时列出
kubectl logs -n ate-system -l app=ateapi -f # 创建