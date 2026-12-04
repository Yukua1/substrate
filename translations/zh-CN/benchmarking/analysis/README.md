# 暂停/恢复阶段分析
该目录将节点端面向开发人员的计时日志转换为
基准测试运行所需的百分位数，无需制作阶段指标 API。的
`ate.actor.{restore,checkpoint}.duration` 直方图停止于
`worker_restore` / `worker_checkpoint` / `persist` / `download` 故意：
这些阶段是运行时的实现细节，指标是
一份合同。更精细的细分以结构化日志记录的形式发出，
这就是聚合它们的消费者。
两个可连接的 JSON 日志记录为其提供数据，每个记录都由两层写入：
|记录 (`msg`) |发射极|按键 |
|---|---|---|
| `Restore timing breakdown` | atelet、ateworker-microvm 和 ateworker-gvisor | `ate.actor.restore.duration.<phase>` / `ateworker.actor.restore.duration.<phase>` |
| `Checkpoint timing breakdown` | atelet、ateworker-microvm 和 ateworker-gvisor | `ate.actor.checkpoint.duration.<phase>` / `ateworker.actor.checkpoint.duration.<phase>` |
每条记录都带有完整的演员身份（`ate.actor.uid`、姓名、
atespace、模板）和快照范围，直方图被禁止
from，因此每个参与者和每个操作的记录都会连接。持续时间是浮动的
秒，直方图的单位。从未运行过的阶段是不存在的，而不是零。
失败的atelet操作仍会写入其记录，标记为`error.type`
（gRPC 代码）；该报告将那些排除在百分位数之外。
## 进行测量
1. 运行挂起/恢复重负载（例如 `glutton` 或 `sweperf` 用户
 类；参见 `../README.md`）。
2. 在 Pod 仍然存在时转储运行窗口的节点日志。 
`automation/orchestrator.py` 正确删除工作负载和 ate-system pod
 每次测试后，并且尚未调用此脚本，因此在此之前运行它
 拆卸（或针对您自己管理的集群）：
   
```bash
   ./collect_logs.sh --dest /tmp/run1 --since-time 2026-09-24T18:00:00Z
   
```

该脚本从存储库根（如果存在）获取 `.ate-dev-env.sh`
 （将 `NO_DEV_ENV` 设置为跳过）并尊重 `KUBECTL_CONTEXT`，如 `hack/`
 脚本。 `--since-time`（或相对的 `--since 30m`）应覆盖运行
 之前什么也没有。 `--namespace`（默认 `ate-system`）选择
 atelet pod 和 `--worker-namespace`（默认 `benchmark-workloads`）
 工人吊舱； ateworker 在worker pod 的标准输出中记录土地。 `kubectl logs`
 仅返回容器的当前日志文件，因此在长时间或繁忙的运行中
 kubelet 的轮换可能会删除较早的记录 - 在运行后立即收集。 
在运行中重新启动的容器被转储两次 (`<pod>.previous.log`)。
在 GKE 上，相同的记录位于 Cloud Logging 中，这使它们保持过去
 旋转和拆卸；导出被直接接受为输入，而不是
 kubectl 转储：
   
```bash
   gcloud logging read '(jsonPayload.msg="Checkpoint timing breakdown" OR jsonPayload.msg="Restore timing breakdown") AND resource.labels.cluster_name="<cluster>" AND timestamp>="2026-09-24T18:00:00Z"' \
     --project <project> --format json > /tmp/run1/export.json
   
```

3. 从 kubectl 转储中聚合：
   
```bash
   python3 phase_report.py /tmp/run1/*.log --csv /tmp/run1/report
   
```

或从 Cloud Logging 导出：
   
```bash
   python3 phase_report.py /tmp/run1/export.json --csv /tmp/run1/report
   
```

每次运行使用一个源：相同 pod 的转储和导出保存
 相同的记录，并且通过两项将分别计算两次。
## 阅读报告
**阶段百分位数。** 每层、操作、沙箱类、快照类型，
范围和阶段：计数、p50、p90、p95 和最大值。 `local` 恢复读取
节点本地快照和 `latest` 是来自对象的持久快照
存储，因此它们是单独的行，gVisor 和 microVM 操作也是如此。
从模板的黄金快照恢复会报告 `latest`，如
演员自己的持久快照。 atelet 行分成
`sandbox_assets`、`worker_checkpoint`、`persist` 之间的检查点
`cleanup`，和一个
`volume_mount`、`manifest_fetch`、`sandbox_assets` 之间恢复，
`download`、`oci_unpack` 和 `worker_restore`。 ateworker 行将
`worker_*` 阶段进一步与运行时自己的阶段：针对 microVM
`prep` / `pause` / `snapshot` / `durable_dir` / `rootfs_upper` / `teardown`
在检查点上和 `prep` / … / `vm_restore` / `wakeup_probe` 在恢复上；
适用于 gVisor `pause` / `checkpoint` / `fs_checkpoint` / `resume` / `teardown` 和
`prep` / `net_setup` / … / `sandbox_restore` / `app_restore` /
`wakeup_probe` / `activate`（完整列表位于
`cmd/ateworker-*/phaselog.go`）。吃饭的人
记录不携带沙箱类或它们自己的类型；配对的两个都可以
来自其 atelet 记录，因此两个层都分为相同的行。
读取它们时并发很重要：atelet 恢复阶段重叠
（下载与资产获取和 OCI 解压一起运行），这三个
ateworker 检查点捕获在暂停的来宾上同时运行（暂停的来宾）
窗口花费其最大值），并且 ateworker 恢复阶段是连续的。对于
报告派生 `unattributed` 行的两个检查点层：总计
减去记录的阶段所占的部分，计算并发捕获
一次。现在是仪器尚未命名的时间。吃饭的人
记录不带有自己的快照类型；配对者取其同类
atelet 记录，因此两个层都分成相同的行。
**瀑布。** 最慢的操作，与 ateworker 的记录相同
演员嵌套在 atelet `worker_*` 阶段以及该阶段与
ateworker 总数（RPC 和层之间的排队）。 ateworker 记录是
写在该阶段窗口内的一个（对于检查点，在 `persist` 之前）
开始），并且每个 ateworker 记录最多与一个操作配对，因此
自己的记录丢失的操作打印 without one 而不是 with
另一个周期的。失败的操作（`error.type` 设置）均被排除在外
百分位数和瀑布。在一个阶段中爆炸的尾部异常值
每一次都是系统的；每次的不同阶段都是环境的。
`--csv` 还写入 `phase_percentiles.csv` 以进行逐次比较。
解析器是故意容忍的：它扫描任何行以查找 JSON 对象并
匹配 `msg`，因此原始 `kubectl logs` 转储（即使带有前缀）可以工作。
## 自动运行
蝗虫奔跑者（`benchmarking/locust/runner.py`）进行收集
无头运行结束时自身：`phase_breakdown.py` 读取 atelet
当 pod 仍然存在时，worker pod 通过 Kubernetes API 记录日志
（一旦运行器退出，编排器就会删除它们）并附加
运行的 `stats.jsonl` 的百分位数，每层一行/操作/
类/种类/范围/阶段（`metric: phase_<layer>_<op>_<class>_<kind>_<scope>_<phase>`；
测量图将这些尺寸作为 `count` 旁边的字段，
`p50_ms`、`p90_ms`、`p95_ms`、`max_ms`，全部都是像跑步者一样的字符串
其他行）。始终写入 `phase_breakdown_summary` 行：Pod 读取
并且失败了，记录计数，和atelet记录计数在locust的旁边
`SuspendActor` / `ResumeActor` 请求和失败计数。记录数多于
请求正常（婴儿潮一代在关闭时暂停其参与者）；记录较少
比成功的请求意味着记录丢失，无法发送到 pod
读取或写入运行期间轮换的节点日志，并且运行程序的日志显示
其中。 `--no-phase-breakdown`
跳过它。运行者的服务帐户在 `pods` 上需要 `list`，在 `pods` 上需要 `get`
`ate-system` 和 `benchmark-workloads` 中的 `pods/log`
（`automation/manifests/runner-job.yaml.tmpl`）。
## 测试
```bash
python3 -m unittest discover -s benchmarking/analysis
```
