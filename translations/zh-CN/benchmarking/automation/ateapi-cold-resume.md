# Running the ate-api-server cold resume test locally

The `ateapi_cold_resume_pause_fake_*` tests in [tests.yaml](tests.yaml)
measure how many cold resumes per second ate-api-server and Postgres sustain.
They run the [ResumePaused benchmark](../README.md#resumepaused-benchmark) on
the [fake data plane](../README.md#isolate-mode) as a rate ladder.

Both tests run through `benchmarking/automation/orchestrator.py`. The
[automation README](README.md#how-it-works) covers what it does for each test
and how to run it from the CronJob. This doc covers a one-off run from your
workstation. Run the commands from the repository root.

## 1. Cluster

创建测试集群，如下所示
[测试集群先决条件](README.md#test-cluster-prerequisites)。
两次测试都通过`--cordon-system-infra-components`，需要两个节点
[系统基础设施隔离](../../docs/architecture.md#system-infra-isolation) 中的池：
`ate-system-infra` 和 `ate-postgres`。如果 `ate-postgres` 池丢失，
安装在应用 Postgres 之前失败。如果是`ate-system-infra`池
丢失或太小，其 Pod 保持待处理状态并且安装失败
推出等待超时。调整 ate-api-server 池的大小
`replicas × cpu` 加上其他系统基础设施吊舱。两个测试都运行一个
ate-api-server 在 2 个 CPU 上。
```bash
gcloud container node-pools create ate-system-infra \
  --cluster=$CLUSTER_NAME --location=$CLUSTER_LOCATION \
  --machine-type=<type> --num-nodes=1 \
  --node-labels=ate.dev/workloadType=ate-system-infra \
  --node-taints=ate.dev/workloadType=ate-system-infra:NoSchedule

gcloud container node-pools create ate-postgres \
  --cluster=$CLUSTER_NAME --location=$CLUSTER_LOCATION \
  --machine-type=<type> --num-nodes=1 \
  --node-labels=ate.dev/workloadType=ate-postgres \
  --node-taints=ate.dev/workloadType=ate-postgres:NoSchedule
```

默认池运行 locust runner（`_2cpu` 中的 8 个 CPU）和 fake-atelet。
## 2.普罗米修斯
Orchestrator 不部署 Prometheus。跑步者需要它
`server_summary.json` 和 `stats.jsonl` 中的每步行，因此安装它
一次如[普罗米修斯+格拉法纳](../README.md#optional-prometheus--grafana)。
## 3. 工作站
您需要列出的工具
[从工作站运行](README.md#running-from-a-workstation)。
```bash
python3 -m venv benchmarking/automation/venv
benchmarking/automation/venv/bin/pip install -r benchmarking/automation/requirements.txt
gcloud auth login
gcloud auth configure-docker gcr.io
```

您的帐户需要协调者的角色，以及运行者的 KSA 需求
对结果存储桶的写访问权限。参见
[IAM 先决条件](README.md#iam-prerequisites)。
## 4. 选择测试
编排器运行您传递给 `--tests` 的文件中的每个测试。运行
只有其中的一些，每个条目传递一次 `--test-name NAME`，如步骤 6 所示。
|测试|加载|持续时间 |
|---|---|---|
| `ateapi_cold_resume_pause_fake_smoke` | 50 个用户，每秒 20 个然后 50 个冷恢复 | 6m |
| `ateapi_cold_resume_pause_fake_2cpu` | 1000 个用户，7 个步骤，每秒 100 到 1500 个冷恢复 | 23m |
首先运行 `_smoke` 以检查 23 分钟天梯之前的设置。的
`tests.yaml` 中的标头注释描述了字段，例如
`controlPlane`、`isolate` 和 `--ladder`。如果您更改 `replicas` 或
`poolMaxConns`，保留在 Postgres 的连接槽内，如中所述
[大规模运行](../README.md#running-at-scale)。
## 5.环境文件
`--env-file` 将编排器指向您的 `.ate-dev-env.sh`
测试。创建它从
基底 gke 中的 GKE [ate-dev-env.sh.example](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/ate-dev-env.sh.example)
如果你没有的话。安装需要`PROJECT_ID`、`CLUSTER_NAME`、
`CLUSTER_LOCATION`、`KO_DOCKER_REPO`、`SNAPSHOT_LOCATION`、
`SNAPSHOT_TRANSFER_GSA_NAME` 和 `ATE_CREDENTIAL_PROVIDER`。
## 6. 运行
`--substrate-dir` 按原样构建此结帐，未提交的更改
包括在内。请参阅[从工作站运行](README.md#running-from-a-workstation)
了解这两个标志的作用以及运行在集群上删除的内容。
```bash
D=$HOME/bench-runs/cold-$(date +%Y%m%d-%H%M)
mkdir -p $D

benchmarking/automation/venv/bin/python -u benchmarking/automation/orchestrator.py \
  --substrate-dir . --env-file .ate-dev-env.sh \
  --dest gs://<results-bucket>/<prefix> \
  --tests benchmarking/automation/tests.yaml \
  --test-name ateapi_cold_resume_pause_fake_smoke \
  --junit-output $D/junit.xml 2>&1 | tee $D/orchestrator.log
```

在整个跑步过程中保持工作站处于唤醒状态。如果暂停，则
Orchestrator 也会暂停，然后拆解和下一个测试等待它。对于
长梯子，请在 `setsid nohup` 下或虚拟机中运行命令。
## 7. 结果
[分析恢复暂停的梯形图运行](../README.md#analyzing-a-resumepaused-ladder-run)
解释每个步骤的行以及运行路径在日志中的位置。
[基准输出文件](../README.md#benchmark-output-files)
列出文件。要将它们全部复制下来：
```bash
st=$(grep -o 'gs://[^ ]*/status.json' $D/orchestrator.log | head -1)
mkdir -p $D/results && gcloud storage cp "${st%/status.json}/*" $D/results/
```

容量是`resume_rps`跟上的最高台阶
`target_rps`并且没有故障。