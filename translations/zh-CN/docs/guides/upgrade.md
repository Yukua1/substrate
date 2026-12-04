---
title: "Rolling Upgrades"
linkTitle: "Rolling Upgrades"
weight: 14
description: >
  Runbook for a rolling upgrade of Agent Substrate.
---
# 升级运行手册
此 Runbook 将正在运行的 Agent Substrate 安装升级到较新的版本。
|从 → 到 |支持 |
|---|---|
|同一次要版本的后续补丁版本，例如 1.2.1 → 1.2.4 |是的。可以跳过补丁发布 |
|下一个次要版本，例如 1.2.x → 1.3.y |是的 |
|跳过次要版本，例如 1.2.x → 1.4.y |不，先升级到1.3 |
|新的主要版本，例如 1.x → 2.x |否。重新安装 |
| 1.0 之前的次要版本，例如 0.3.x → 0.4.y |不行，重新安装。 1.0之前，小版本依然存在破损 |
如果升级出现问题，您可以回滚到升级前的版本，而无需进一步升级。
这些规则和下面的步骤顺序来自[版本倾斜策略](../reference/version-skew-policy.md)。
|步骤|有什么变化|跑步的演员看到了什么|多久|
|---|---|---|---|
| 1 | pod 证书控制器 |什么都没有|一分钟|
| 2 | atelet，一次一个节点 |什么都没有|每个节点几秒到大约 6 分钟 |
| 3 |工人 | `SIGTERM`，然后在 `SIGKILL` 之前暂停 30 分钟窗口 |每个池需要几秒到几小时 |
| 4 | ate-api-server 和 ate-idp-server、CRD 和 ate-controller、atenet、SandboxConfig，然后是系统捆绑包的其余部分 | API调用、长请求和出站连接可以一次性切断。请参阅步骤 4 |几分钟|
回滚是与旧版本相反的相同列表。一路上崩溃的 Actor 会返回到 `kubectl ate revert actor <name> -a <atespace>` 的最后一个快照。
系统升级不会更改数据库引擎、`--setup-csi` 安装的 CSI 驱动程序、Kubernetes 版本或节点操作系统版本。
## 我在哪里？
休息或交接后回到这里。每次 Deployment 移动到新映像时，它都会获得一个新的 ReplicaSet，并且 atelet DaemonSet 会获得一个新的 ControllerRevision，因此它们的 `AGE` 会告诉您发生了什么移动。当具有 pod 的 ReplicaSet 的 `AGE`（`DESIRED` 大于 0）或具有最高 `REVISION` 的atelet 的 ControllerRevision 的 `AGE` 短于升级开始以来的时间时，组件已移动。两个带有 Pod 的 ReplicaSet 意味着滚动正在进行中。 `podcertificate-controller` 在步骤 1 中移动，`atelet` 在步骤 2 中移动，其余在步骤 4 中移动：
```bash
kubectl -n podcertificate-controller-system get rs
kubectl -n ate-system get rs,controllerrevision
```

工作池在步骤 3 中移动，并且它们的 ReplicaSet 的读取方式相同。当 `UP-TO-DATE` 和 `READY` 等于 `WANTED` 时，池完成滚动：
```bash
kubectl get rs -A -l ate.dev/worker-pool
kubectl get deploy -A -l ate.dev/worker-pool -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,UP-TO-DATE:.status.updatedReplicas,READY:.status.readyReplicas,WANTED:.spec.replicas,PAUSED:.spec.paused'
```

## 开始之前
您需要 git、go 和 kubectl，以及 Crane 来构建预构建的映像。与演员所有者商定时间：他们的运行演员在步骤 3 中获得 `SIGTERM`。
每次 `ate-setup deploy` 运行都会记录在记录目录下的 `installs/` 中给出的设置：`ATE_RECORD_DIR`（如果设置），默认情况下 Linux 上为 `~/.cache/ate-setup`，macOS 上默认为 `~/Library/Caches/ate-setup`。它将路径打印为 `recorded this configuration in <path>`。
该记录的 `cluster.substrateVersion` 是已安装的版本。如果该计算机没有集群记录，请从您安装的设置中写入一项（[operator-install.md](operator-install.md) 列出了它们），并在运行下面的块之前将 `OLD_RELEASE` 设置为已安装的版本。
如果早期升级留下了 `~/ate-upgrade`，请先将其删除。填写前三行，然后运行其余的。 `ate-setup` 从新的结账处运行。保留旧的结账以供回滚。
```bash
NEW_RELEASE=v0.4.2                                   # change me
RECORD=~/.cache/ate-setup/installs/my-cluster.yaml   # change me: this cluster's record
kubectl config use-context my-cluster                # change me: keep it until the upgrade is done
# export ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING=...   # external database only

OLD_RELEASE=${OLD_RELEASE:-$(sed -n 's/^ *substrateVersion: //p' $RECORD)}
echo "Upgrading '$OLD_RELEASE' -> '$NEW_RELEASE'"    # stop if either is empty or not a release tag
mkdir ~/ate-upgrade && cd ~/ate-upgrade
cp $RECORD old.yaml && cp $RECORD new.yaml
sed -i.bak "s/^  tag: .*/  tag: $NEW_RELEASE/" new.yaml   # prebuilt images: the new tag
grep 'tag:' old.yaml new.yaml                        # prebuilt images: new.yaml has the new tag
git clone --branch $OLD_RELEASE https://github.com/agent-substrate/substrate.git old
git clone --branch $NEW_RELEASE https://github.com/agent-substrate/substrate.git new
(cd old && go install ./cmd/kubectl-ate)
cd new
```

从此 shell 运行每一步。记录不包含数据库连接字符串：对于外部数据库，请取消注释 `export` 行，并导出 `ATE_API_POSTGRES_OWNER_CONNECTION_STRING`（如果设置）。
保持 `old.yaml` 不变，以便回滚。通过预构建的图像，`new.yaml` 现在命名新标签。从源头来看，您运行的结账决定了发布。
> [!警告]
> 请勿在升级期间运行 `ate-setup setup csi` 或 `ate-setup delete`，或在步骤 4e 之前运行 `ate-setup deploy ate-system`。他们不按升级顺序更改组件。
## 升级
### Step 1. Upgrade podcertificate-controller

```bash
go run ./cmd/ate-setup deploy podcertificate-controller --config ~/ate-upgrade/new.yaml
```

这将部署新的 podcertificate-controller 并等待它发布其信任包。重新运行是安全的。
- **Done:** the command exits 0.
- **Stuck:** the command fails. [Roll back step 1](#roll-back-step-1).

### 步骤2.升级atelet
```bash
go run ./cmd/ate-setup deploy atelet --config ~/ate-upgrade/new.yaml --rollout-timeout 1h
```

`ate-setup` prints nothing until the roll is done. To watch it, open a second terminal and run:

```bash
kubectl -n ate-system rollout status ds/atelet
```

- **进度：** `Waiting for daemon set "atelet" rollout to finish: 2 out of 5 new pods have been updated...`，然后 `... 4 of 5 updated pods are available...`。
- **完成：** `daemon set "atelet" successfully rolled out`。
- **卡住：** `N out of M` 计数不动超过约 6 分钟。无法启动的新 atelet pod 会停止滚动，并使其节点不带 atelet；如果无法快速修复，请[回滚步骤 2](#roll-back-step-2)。 pod 卡在 ContainerCreating 中通常意味着 podcertificate-controller 没有运行。如果`deploy atelet`超时，掷骰仍继续；继续观察。
- **演员：**奔跑的演员继续奔跑。节点的atelet 在重新启动时会关闭几秒钟。
### 步骤 3. 将每个 WorkerPool 移动到新的工作映像
> [!重要]
> 在第 2 步完成之前不要开始第 3 步：新工人需要新的 atelet。
Change the WorkerPool, not its Deployment: `ate-controller` overwrites edits to the Deployment. If your WorkerPools live in Git or are applied by CI, change `workerImage` there as well, or the next sync puts the old image back and rolls every worker again.

在修补任何池之前，请列出这些池并保存该列表以供回滚。每个池都需要其沙箱类别的新映像：
```bash
kubectl get workerpools -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,CLASS:.spec.sandboxClasses[0].name,IMAGE:.spec.workerImage' | tee ~/ate-upgrade/before-workerpools.txt
```

如果您从源代码构建，请构建并推送两个工作程序映像一次。这不会触及集群中的任何内容，并以打印 `ateworker-gvisor: <ref>` 和 `ateworker-microvm: <ref>` 结束：
```bash
go run ./cmd/ate-setup publish worker-images --config ~/ate-upgrade/new.yaml | tee ~/ate-upgrade/worker-images.txt
```

然后移动池，从您可以破坏的每个类别的一个小池开始。对于每个池：
1. 设置池：
   
```bash
   NS=my-namespace          # change me
   WORKERPOOL=my-pool       # change me
   CLASS=$(kubectl -n $NS get workerpool $WORKERPOOL -o jsonpath='{.spec.sandboxClasses[0].name}')
   
```

2. 设置新图像。从源代码中，获取 `~/ate-upgrade/worker-images.txt` 中 `ateworker-$CLASS: ` 之后的引用：
   
```bash
   NEW_IMAGE=$(sed -n "s/^ateworker-$CLASS: //p" ~/ate-upgrade/worker-images.txt)
   
```

使用预构建的图像，从图像存储库中的新标签中获取 `ateworker-$CLASS`，并由摘要固定：
   
```bash
   NEW_IMAGE=$(sed -n 's/^  repo: //p' ~/ate-upgrade/new.yaml)/ateworker-$CLASS:$NEW_RELEASE
   NEW_IMAGE=$NEW_IMAGE@$(crane digest $NEW_IMAGE)
   
```

3. 检查 `echo "$NS/$WORKERPOOL $CLASS $NEW_IMAGE"` 是否显示 `ateworker-` 以及池的 CLASS 和完整的 `@sha256:` 摘要。糟糕的形象仍然会删除池中的第一个老工人。
4. 修补工作池并等待 ate-controller 将其 Deployment 移动到新映像：
   
```bash
   kubectl -n $NS patch workerpool $WORKERPOOL --type merge -p "{\"spec\":{\"workerImage\":\"$NEW_IMAGE\"}}"
   kubectl -n $NS wait deployment/$WORKERPOOL --for=jsonpath='{.spec.template.spec.containers[0].image}'="$NEW_IMAGE" --timeout=2m
   
```

5. 一旦 CLASS 的第一个池有一个新工作线程运行，请修补该 CLASS 的其他池，而无需等待滚动完成。当池中最新的 ReplicaSet 显示 READY 1 或更多时，新工作线程正在运行：
   
```bash
   kubectl -n $NS get rs -l ate.dev/worker-pool=$WORKERPOOL
   
```

然后在其他班级重复。
期待什么：
- **进度：** `kubectl -n $NS rollout status deployment/$WORKERPOOL` 打印有多少新工作人员已更新且可用。 Ctrl-C 仅停止手表。
- **完成：** 当每个池都完成 `kubectl get deploy -A -l ate.dev/worker-pool` 滚动时，步骤 3 就完成了。完成后转到步骤 4。
- **Pace：** WorkerPool 每批次替换 10% 的工作人员，向下舍入，至少一个。有了闲置产能，每批次几分钟之内就有了`SIGTERM`，老工人并行流失。如果没有它，每个批次最多需要等待 30 分钟才能让老工人退出。
- **卡住：** 推出状态失败并显示 `exceeded its progress deadline`（滚动继续），或者工作单元 Pod 处于终止状态超过 60 分钟，其宽限期（工作单元通常在大约 30 分钟内退出）。检查 `kubectl -n $NS get pods -l ate.dev/worker-pool=$WORKERPOOL`。坏图像在第一批之后停止滚动：[回滚该池](#roll-back-step-3)。
- **演员：** 每位演员将获得 `SIGTERM` 和 30 分钟的停赛时间。 Substrate 不会暂停它们。此时尚未暂停的 Actor 会变为 `CRASHED`，并丢失自上次快照以来的工作。 API 指南中的 [Eviction](../reference/api-guide.md#eviction) 说明了 Actor 需要什么来保持其状态。
### 步骤 4. 升级 Substrate 控制平面
#### 4a。 ate-api-服务器和 ate-idp-服务器
第一个新的 API 服务器 Pod 会迁移数据库架构，并且回滚不会撤消该操作。首先备份数据库：对于捆绑数据库使用 `pg_dump`，或者对于 Cloud SQL 进行按需备份。对于外部数据库，请检查此 shell 中是否设置了 `ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING`：如果没有它，`deploy apiserver` 会将 API 服务器指向捆绑的数据库。
```bash
go run ./cmd/ate-setup deploy apiserver --config ~/ate-upgrade/new.yaml
kubectl -n ate-system rollout status deploy/ate-api-server
kubectl -n ate-system rollout status deploy/ate-idp-server
kubectl ate get actors -A
```

- **完成：** 打印 `successfully rolled out` 和 `kubectl ate get actors -A` 都会列出您的演员。
- **卡住：** 部署状态未完成，或者新的 Pod 不断重新启动。 [回滚步骤 4](#roll-back-step-4)。
- **API 客户端：** 当 API 服务器 Pod 重新启动时，API 调用可能会因可重试错误而失败一次。重试一下。
#### 4b。 CRD 和 ate-controller
```bash
go run ./cmd/ate-setup deploy ate-controller --config ~/ate-upgrade/new.yaml
```

这将应用新的 CRD 和 ate-controller 的 RBAC，然后部署新的 `ate-controller`。重新运行是安全的。在一个专业中，worker pod 模板保持不变，因此没有池滚动。
- **完成：** 命令退出 0，`kubectl -n ate-system get pods -l app=ate-controller` 显示一个 Pod，正在运行，并重新启动 0，一分钟后 `kubectl get pods -A -l ate.dev/worker-pool` 显示没有比此步骤更年轻的工作 Pod。
- **卡住：**新的 ate-controller pod 不断重新启动。 [回滚步骤 4](#roll-back-step-4)。
#### 4c。阿特网
```bash
go run ./cmd/ate-setup deploy atenet --config ~/ate-upgrade/new.yaml
kubectl -n ate-system rollout status deploy/atenet-router
kubectl -n ate-system rollout status deploy/atenet-egress
```

- **完成：** 都打印 `successfully rolled out`。
- **卡住：** 部署状态未完成，或者新的 Pod 不断重新启动。 [回滚步骤 4](#roll-back-step-4)。
- **Actors：** 对 Actor 的请求或出站连接，在其 `atenet` pod 开始耗尽后约 15 秒仍然打开，可以被切断一次。
#### 4d。沙盒配置
```bash
go run ./cmd/ate-setup deploy sandboxconfig --config ~/ate-upgrade/new.yaml
```

这将应用 SandboxConfig 准入策略和默认 SandboxConfig。它不滚动工人。如果版本更改了沙盒版本，新的 Actor 将在新版本上开始，并且在前一个版本上暂停的 Actor 仍会在该版本上恢复。
- **完成：** 命令退出 0。
- **卡住：**命令失败。 [回滚步骤 4](#roll-back-step-4)。
- **Actors：** 一个被暂停的 Actor，其沙盒版本被释放后会在没有内存的情况下恢复，并保留其文件。
#### 4e。系统捆绑包的其余部分
```bash
go run ./cmd/ate-setup deploy ate-system --config ~/ate-upgrade/new.yaml --setup-csi=none
```

这适用于上述步骤所不适用的内容，例如 ate 系统 NetworkPolicies 和捆绑的 PostgreSQL。上述组件已经在新版本中，不会再次滚动。 `--setup-csi=none` 保留 CSI 驱动程序原样。重新运行是安全的。
- **完成：** 命令退出 0。
- **卡住：**命令失败。 [回滚步骤 4](#roll-back-step-4)。
- **API 客户端：** 如果版本更改了捆绑的 PostgreSQL，它会重新启动一次，并且 API 调用会失败，直到它恢复为止。
然后安装新的 `kubectl ate` 和 `go install ./cmd/kubectl-ate`。 Actor 所有者现在可以使用此版本中新增的 API 字段和命令，并且您可以设置此版本中新增的 WorkerPool、SandboxConfig 和 CSIDriverConfig 字段。
当步骤 4 完成时，升级完成，[我在哪里？](#where-am-i) 显示移动的每个组件和池，每个池完成滚动并且没有暂停。保留 `~/ate-upgrade`，同时您还可以回滚，然后将其删除。
## 出了点问题，或者我需要回滚
在步骤之间停止是安全的，在步骤 3 中途停止也是安全的。除非您暂停，否则已修补的池会持续滚动。
### 暂停泳池滚动
如果池的新工作人员看起来有问题，但您还没有准备好将其回滚，或者您想暂时停止中断参与者，请暂停其部署。 ate-controller 保留了这一部署更改。
```bash
kubectl -n $NS rollout pause deployment/$WORKERPOOL
kubectl -n $NS rollout resume deployment/$WORKERPOOL
```

已被撤职的工人仍可获得 30 分钟的休息时间。不要让池处于暂停状态，也不要在出现以下情况时启动步骤 4：暂停的池会忽略其工作线程的所有后续更改。
### 回滚
要返回到旧版本，请回滚您开始的每一步（无论是否完成），从最后一个开始。要修复一个池，请仅回滚该池。回滚从旧的结帐运行，使用 `old.yaml`：
```bash
cd ~/ate-upgrade/old
```

#### 回滚步骤 4
告诉参与者所有者停止使用此版本中的新 API 字段，因为旧的 API 服务器拒绝它们。然后：
```bash
go run ./cmd/ate-setup deploy sandboxconfig --config ~/ate-upgrade/old.yaml
go run ./cmd/ate-setup deploy atenet --config ~/ate-upgrade/old.yaml
go run ./cmd/ate-setup deploy ate-controller --config ~/ate-upgrade/old.yaml
go run ./cmd/ate-setup deploy apiserver --config ~/ate-upgrade/old.yaml
go install ./cmd/kubectl-ate
```

`deploy sandboxconfig` 删除了此版本中的新沙盒版本，因此暂停在其中的演员可以在没有记忆的情况下恢复。 `deploy ate-controller` 恢复旧的 CRD、RBAC 和 `ate-controller`。没有泳池卷。
新版本添加到 WorkerPools、SandboxConfigs 或 CSIDriverConfigs 的字段将从这些对象中删除。也将它们从 YAML 文件中删除，否则 `kubectl apply` 会拒绝这些文件。
数据库模式保持新状态；旧的 API 服务器在重写记录时会删除它不知道的字段。步骤 4e 也没有撤消：NetworkPolicies 和捆绑的 PostgreSQL 保留在新版本中。
#### 回滚步骤 3
将每个修补池设置回 `~/ate-upgrade/before-workerpools.txt` 中的映像：
```bash
NS=my-namespace          # change me
WORKERPOOL=my-pool       # change me
OLD_IMAGE=$(awk -v ns=$NS -v name=$WORKERPOOL '$1 == ns && $2 == name {print $4}' ~/ate-upgrade/before-workerpools.txt)
kubectl -n $NS patch workerpool $WORKERPOOL --type merge -p "{\"spec\":{\"workerImage\":\"$OLD_IMAGE\"}}"
```

如果您暂停了 WorkerPool，请立即使用 `kubectl -n $NS rollout resume deployment/$WORKERPOOL` 恢复它。然后观看：
```bash
kubectl -n $NS rollout status deployment/$WORKERPOOL
```

只有已经在新图像上的工作人员才会被替换，并且他们的演员再次获得 `SIGTERM`。如[步骤 3](#step-3-move-each-workerpool-to-the-new-worker-image) 中所示等待。
#### 回滚步骤 2
> [!警告]
> 在每个池恢复到其旧映像且 `kubectl get pods -A -l ate.dev/worker-pool` 显示没有终止 Pod 之前，请勿回滚步骤 2。不支持使用旧atelet 的新worker。
```bash
go run ./cmd/ate-setup deploy atelet --config ~/ate-upgrade/old.yaml --rollout-timeout 1h
```

#### 回滚步骤 1
```bash
go run ./cmd/ate-setup deploy podcertificate-controller --config ~/ate-upgrade/old.yaml
```
