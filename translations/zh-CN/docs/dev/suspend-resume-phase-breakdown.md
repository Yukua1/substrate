# 暂停/恢复阶段细分：操作手册
本指南逐步介绍了 `SuspendActor` 的每相故障和
`ResumeActor` 延迟来自您自己运行的集群、部署
阅读报告的工作量。它将记录的工具串在一起
其他地方；当某个步骤需要的命令超出显示的命令时，请点击链接。
细分来自两个面向开发人员的日志记录，“检查点计时”
Breakdown` and `恢复时序故障`，每次操作写入一次
atelet（外部相：`download`，`persist`，`worker_*`，...）和
ateworker-microvm（`worker_*` 内的阶段：`pause`、`snapshot`、`vm_restore`、
`wakeup_probe`，……）。 `benchmarking/analysis/` 从 pod 收集记录
记录并聚合它们。参见
[文档/指南/observability.md](../guides/observability.md#actor-attributed-component-logs)
对于记录形状和
[基准测试/分析/README.md](../../benchmarking/analysis/README.md)
报告。
## 你需要什么
* 从具有记录的树中安装 Agent Substrate 的集群
 和分析工具：
 [快速入门（开发）](../../README.md#quickstart-development) for kind,
 或 [GKE 快速入门](../../README.md#gke-quickstart)。对于 GKE
 下面的脚本从存储库根读取 `.ate-dev-env.sh`
 （`collect_logs.sh` 自行获取；将 `NO_DEV_ENV` 设置为选择退出）。
* **microVM** 或 **gVisor** 池：两个 ateworker 都写入内部记录，
 因此报告显示了任一类别的两个图层（工人图像
 早于 gVisor 记录显示仅在 gVisor 池上的 atelet 层）。 
对于 microVM，请参阅 [microvm-local.md](microvm-local.md)。
* `kubectl`、`kubectl-ate` (`go install ./cmd/kubectl-ate`) 和 `python3`
 （仅限标准库）。
## 1. 部署基准测试工作负载
```sh
./benchmarking/deploy_locust.sh --deploy \
  --sandbox-class microvm --worker-count 3 --actor-memory 1536Mi
```

这会将基准 `WorkerPool` 和 `ActorTemplate` 部署到
`benchmark-workloads` atespace，构建并推送locust镜像，并部署
蝗虫主人和工人（`benchmarking/README.md`，
[部署基准测试](../../benchmarking/README.md#deploy-benchmarks))。就一种
内存有限的集群使用较小的值，例如`--工人计数 1
--actor-memory 512Mi`，并缩小步骤 2 中的负载标志以匹配。
等到每个模板都有一个黄金快照 - 该列曾经是一个 UUID
黄金构建（完整启动加检查点）已完成：
```sh
kubectl ate get actor-templates -a benchmark-workloads
```

这些黄金构建本身就是检查点，因此工作单元已经
此时携带`Checkpoint timing breakdown`记录：
```sh
kubectl logs -n benchmark-workloads -l ate.dev/worker-pool --since=15m \
  | grep -c "timing breakdown"
```

这里的零意味着运行图像早于记录；重新部署 ate 系统
在继续之前从当前树开始。
## 2. 运行挂起/恢复加载
`glutton` 用户类为每个用户创建一个参与者并循环它
暂停和恢复。给它一个实际大小的工作集，以便内存
阶段有一些需要衡量的东西：
```sh
kubectl port-forward svc/locust -n benchmarking 8089:8089
```

打开<http://localhost:8089>，选择`GluttonUser`，并设置：
|领域 |价值|为什么|
|---|---|---|
|用户/生成率| 2 / 1 | 2 / 1两个并发周期；保持较小，这样传输就不会争用一个 NIC |
| `--mem-target` | `1Gi` |第一次挂起之前的常驻工作集（`--actor-memory` 以下）|
| `--mem-churn` | `64Mi` |每个周期都会重新脏部分，因此连续的快照会有所不同
| `--mem-read` | `all` |每次恢复后都会遍历整个集合，因此按需分页恢复为其页面付费 |
| `--min-wait-time` / `--max-wait-time` | `1.0` / `1.0` |每个用户每秒一个周期 |
表单字段是记录在中的标志
`benchmarking/locust/common/memload_config.py`；婴儿潮一代的工人去拿
每次生成时来自主机的值。让它运行约 90 秒（约 10
每个用户的周期），然后停止测试。对于没有蝗虫的单次操作，
`kubectl ate suspend actor <name> -a benchmark-workloads --mode=sync` 和
`kubectl ate resume actor <name> -a benchmark-workloads` 中的任何演员
atespace 每个生成一对记录。
## 3.收集节点日志
（无头 `runner.py` 运行会自行执行这一步和下一步，并且
将百分位数写入其 `stats.jsonl`；看到
[基准测试/分析/README.md](../../benchmarking/analysis/README.md#automated-runs)。
本节的其余部分是从网络驱动运行的手动路径
用户界面，如上所述。）
**趁豆荚仍然存在**时收集。 `基准测试/自动化/
Orchestrator.py` 在每个之后立即删除工作负载和 ate-system pod
测试并且尚未运行此步骤，因此在您自己管理的集群上
是时候做这件事了：
```sh
./benchmarking/analysis/collect_logs.sh --dest /tmp/run1 --since-time 2026-09-24T18:00:00Z
```

`--since-time`（或相对的 `--since 30m`）应该覆盖运行并且没有任何内容
在它之前。该脚本为每个 atelet pod (`ate-system`) 和每个
`--dest` 下的工作单元 (`benchmark-workloads`)；它无法读取的 pod 是
跳过并带有警告。使用这些转储或 Cloud Logging 导出
下面是跑步，而不是两者。 `kubectl logs` 仅返回容器的当前日志
文件，因此在运行后立即收集，然后在 kubelet 轮换它之前。
在 GKE 上，相同的记录也存在于 Cloud Logging 中，它们的寿命比两者都长
旋转和拆卸；报告按原样接受导出：
```sh
gcloud logging read '(jsonPayload.msg="Checkpoint timing breakdown" OR jsonPayload.msg="Restore timing breakdown") AND resource.labels.cluster_name="<cluster>" AND timestamp>="2026-09-24T18:00:00Z"' \
  --project <project> --format json > /tmp/run1/export.json
```

## 4. 生成报告
```sh
python3 benchmarking/analysis/phase_report.py /tmp/run1/*.log --csv /tmp/run1/report
```

第一行表示找到了多少条记录；预计每次暂停有两个，并且有两个
每份简历（每层一份）。如果为零，则步骤 3 中的窗口错过了运行
或者图像早于记录。
## 5. 阅读
* **阶段百分位** 对阶段进行排名。对于暂停，比较 atelet 的
 `persist` 与 `worker_checkpoint` 相对，然后是 ateworker 行（`snapshot`，
 `teardown`、`pause`，……）相互对抗；对于简历，`download` 反对
 `worker_restore`，然后是 `vm_restore` 和 `wakeup_probe`。 `unattributed`
 行是检查点的一部分，没有记录阶段名称。
* **瀑布**显示嵌套了 ateworker 记录的最慢操作
 在atelet阶段它分解；始终处于同一相位的尾部
 是系统性的，在阶段之间移动的是环境性的。
* 对健康运行进行两项健全性检查：其中一项是atelet 和ateworker 行
 操作上和`n`一样，而atelet的`worker_checkpoint` p50就几个
 比ateworker的`total` p50（`(gap)`线在一个
 瀑布是 RPC 开销）。
`/tmp/run1/report/phase_percentiles.csv` 持有同一张表进行比较
运行，例如 `--mem-target 1Gi` 的一个与 `2Gi` 的一个运行，看看哪个
阶段与脏内存成比例。
## 6. 拆解
```sh
./benchmarking/deploy_locust.sh --delete
```

## 故障排除
* **只有 atelet 行，没有 ateworker 行。** 工作人员映像早于 ateworker
 记录（检查步骤 1 的 grep 与工作容器），或 ateworker 记录
 落在收集窗口之外。
* **层之间的计数不同。** 收集窗口穿过
 循环，或者工作 Pod 重新启动并带走其日志（脚本转储
 重新启动的容器的先前日志为 `<pod>.previous.log`）。在 GKE 上
 云日志导出拥有一切。
* **一条记录有`error.type`。** 该操作失败；报告留下了它
 从百分位数和瀑布中。要查看它死在哪里，请 grep
 记录自身：一个 `DeadlineExceeded`，其时间位于 `download` 或
 `persist` 与看起来正常的 `worker_*` 相位指向对象存储，
 不是运行时。