---
title: "kubectl-ate CLI Reference"
linkTitle: "CLI Reference"
weight: 3
card_icon: "fa-solid fa-terminal"
description: >
  Manage atespaces, actor templates, actors, snapshots, egress policies, and logs with the kubectl-ate plugin.
---
#`kubectl-ate`
用于管理 Substrate Actor 和 Worker 生命周期的 Kubernetes 原生 CLI 插件。
## 运行 CLI
有两种运行该工具的方法，具体取决于您是在本地开发还是永​​久安装。
### 1. 作为本机 `kubectl` 插件安装
您可以使用 `go install` 编译该工具并将二进制文件直接放入 Go bin 目录中（该目录应该位于您的 `$PATH` 中）。因为源文件夹名为 `kubectl-ate`，所以 Kubernetes 将自动识别生成的二进制文件！
```bash
go install ./cmd/kubectl-ate
```
现在，您可以在任何地方作为本机 Kubernetes 命令无缝运行它：`kubectl ate <command>`。
### 2. 直接从源代码运行（开发）
如果您正在测试对代码库的更改，则可以绕过编译并直接从源代码树运行 CLI：
```bash
go run ./cmd/kubectl-ate <command>
```

## 连接和自动端口转发
默认情况下，`kubectl-ate` 将自动读取您的 `~/.kube/config`，发现集群中的 `ate-api-server` Pod，并建立临时后台端口转发隧道以安全地执行 gRPC 调用。
如果您更喜欢直接路由流量（例如，从标记为 `ate.dev/api-access=true` 的命名空间中的 pod），只需提供 `--endpoint` 标志即可绕过隧道。无论哪种方式，`kubectl-ate` 都会从集群中读取验证 `ate-api-server` 的 CA，因此它需要 kubeconfig 或集群内配置。
对于使用 `--token-file` 传递哪些凭证，请参阅[身份验证指南](../guides/authentication.md#people-running-kubectl-ate)。
## 追踪
CLI 支持使用 `--trace` 标志的按需跟踪。启用后，CLI 将生成跟踪 ID 并向服务器发出信号，表明它希望跟踪请求。
**本地（种类）：**
`ate-setup --kind deploy ate-system` 安装的类型覆盖已经在 `otel-system` 命名空间中配置了集群内 OpenTelemetry Collector 和 Jaeger。无需额外设置。
端口转发 Jaeger UI 并使用 `--trace` 调用任何命令：
```bash
kubectl port-forward -n otel-system svc/jaeger 16686:16686 &
kubectl ate get actor my-counter-1 --trace
# open http://localhost:16686 and search for the most recent trace
```

## 全局标志
这些标志可以附加到任何命令：
|旗帜|短|描述 |默认|
|---|---|---|---|
| `--kubeconfig` | | kubeconfig 文件的路径 | `~/.kube/config` |
| `--context` | |要使用的 kubeconfig 上下文的名称 |当前背景 |
| `--endpoint` | |手动 gRPC 端点覆盖（例如 `localhost:8080`）| |
| `--token-file` | |用于 ate-api 身份验证的不记名令牌的路径，或用于 stdin 的 `-` |共享 `ate-client` ServiceAccount 的令牌 |
| `--output` | `-o` |输出格式（`table`、`json`、`yaml`）| `table` |
| `--preview` | |允许使用服务器上启用的预览功能 | `false` |
| `--trace` | |启用请求的按需跟踪 | `false` |
| `--verbose` | `-v` |增加输出的详细程度；可以重复或堆叠（例如，`-v`、`-vv`、`-vvvvv`）| `0` |
通过 `--version` (`kubectl ate --version`) 打印 CLI 版本并退出。
---
## 命令参考和示例
### 获取资源
列出并检查集群中参与者和工作人员的状态。
```bash
# List actors in one atespace; -a is shorthand for --atespace
kubectl ate get actors --atespace <atespace>
kubectl ate get actors -a <atespace>

# List actors across all atespaces
kubectl ate get actors -A

# Get a specific actor by name and output as raw YAML
kubectl ate get actor <actor-name> --atespace <atespace> -o yaml

# List all physical workers or get specific workers by name
kubectl ate get workers
kubectl ate get worker <worker-name>

# Filter workers by Kubernetes namespace, assigned-actor atespace,
# worker pool labels, or sandbox class (same flags as `top workers`)
kubectl ate get workers -n <namespace>
kubectl ate get workers -a <atespace>
kubectl ate get workers -l <label-selector>
kubectl ate get workers --sandbox-class <gvisor|microvm>

# Show live CPU and memory usage of worker pods
kubectl ate top workers
```

> **注意：** `get actors` 需要 `--atespace <name>` / `-a <name>`（一个 atespace）或 `-A`/`--all-atespaces`（所有 atespace）——没有默认的 atespace。获取单个 actor 始终需要 `--atespace`/`-a`，因为 actor 由 `(atespace, name)` 寻址。 `-a`（小写）作用域为一个atespace； `-A`（大写）涵盖所有。
> **注意：** Actor、worker 和 Actor 模板不是 Kubernetes CRD——它们位于 Substrate 控制平面的 PostgreSQL 数据库中，而不是 `etcd` 中。 `kubectl get actor`、`kubectl get worker` 和 `kubectl get actortemplate` 不会返回任何内容；仅 `kubectl ate get …` 查询控制平面（请参阅 [Actor 模板](#actor-templates)）。 `kubectl get workerpool` *确实*有效，因为池是 CRD。
#### `kubectl ate get actor` 输出列
|专栏 |意义|
|---|---|
| `ATESPACE` |演员所属的空间。演员身份的一部分；折叠成 `actor:<atespace>:<name>` 的存储钥匙。 |
| `NAME` |演员的名字。用户为应用程序参与者提供的；每个模板在构建其黄金标签时具体化的黄金演员的 UUID。 |
| `TEMPLATE` |演员引用的 `ActorTemplate`，显示为 `<atespace>/<name>`。 |
| `STATE` |当前生命周期状态（`ACTOR_STATE_RESUMING`、`ACTOR_STATE_RUNNING`、`ACTOR_STATE_SUSPENDING`、`ACTOR_STATE_SUSPENDED`、`ACTOR_STATE_CRASHED`、`ACTOR_STATE_DELETING`、`ACTOR_STATE_REVERTING`）。 |
| `WORKER POD` |当前托管 actor 的工作容器 (`<namespace>/<name>`)，或暂停时的 `<none>`。 |
| `WORKER IPS` |该工作线程的以逗号分隔的 pod IP。暂停时为空。 |
| `VERSION` |在每个状态转换（恢复/挂起/检查点）时递增的单调整数。对于区分快照很有用。 |
| `AGE` |自演员被创建以来已经过去了一段时间。 |
#### `kubectl ate get worker` 输出列
|专栏 |意义|
|---|---|
| `NAME` |工人的名字。控制平面分配它。将其视为不透明。 |
| `POOL` | `WorkerPool` 名称。 |
| `STATE` |当前工人状态。可调度时为 `WORKER_STATE_ACTIVE`。 `WORKER_STATE_UNAVAILABLE`，当工作线程未准备好或正在重新启动时。一旦 pod 终止，`WORKER_STATE_DRAINING`。 |
| `ACTORS` |分配给工作人员的参与者与工作人员的参与者限制 (`<allocated>/<capacity>`)。 |
| `CPU(MILLICORES)` |已分配 CPU 与容量 CPU（以毫核为单位）(`<allocated>/<capacity>`)。分配包括每个运行时的每个参与者的开销。如果工作线程报告没有 CPU 容量，则 `-`。 |
| `MEMORY` |带有二进制后缀的已分配内存与容量内存，例如 `0/960Mi`。分配包括每个运行时的每个参与者的开销。如果工作人员报告没有内存容量，则 `-`。 |
| `POD` |工作单元 (`<namespace>/<name>`)。 |
| `AGE` |自 `ate-controller` 为其 pod 创建 Worker 以来所经过的时间。 |
### 空间
**atespace** 是参与者所属的隔离边界。在您可以在其中创建参与者之前，它必须存在。
```bash
# Create an atespace
kubectl ate create atespace <atespace>

# List all atespaces
kubectl ate get atespaces

# Get an atespace
kubectl ate get atespace <atespace>

# Delete an atespace (must be empty: fails if any actors, templates, or tags remain)
kubectl ate delete atespace <atespace>
```

> **注意：** `create actor … -a <atespace>` 要求 atespace 已存在，否则会失败并显示 `FailedPrecondition`。 `delete atespace` 仅删除**空** atespace。先删除其actor、actor模板和标签（尚不支持级联删除）。
#### `kubectl ate get atespace` 输出列
|专栏 |意义|
|---|---|
| `NAME` | atespace 名称。全球独一无二——空间是全球范围的。 |
| `AGE` |自创建 atespace 以来已过去的时间。 |
### 演员模板
**参与者模板**描述了参与者运行的内容：容器、卷、
快照策略和工作人员选择。模板存在于
atespace 和 是不可变的——没有更新；删除并重新创建以进行更改
一个（或者创建一个新模板并将暂停的演员重新指向它
`kubectl ate update actor --template`）。
```bash
# Create a template from a manifest (protojson-shaped ateapi.ActorTemplate,
# a single YAML/JSON document; use -f - for stdin). The metadata's atespace
# must already exist.
kubectl ate create actor-template -f template.yaml

# List templates, or get one (also: -o yaml prints the re-applyable manifest).
kubectl ate get actor-templates -a <atespace>
kubectl ate get actor-template <name> -a <atespace> -o yaml

# Delete a template. This also deletes its golden actor and golden snapshot.
kubectl ate delete actor-template <name> -a <atespace>
```

参见
[`demos/counter/counter-template.yaml.tmpl`](../../demos/counter/counter-template.yaml.tmpl)
完整的清单示例。
#### `kubectl ate get actor-templates` 输出列
|专栏 |意义|
|---|---|
| `ATESPACE` |模板所属的atespace。 |
| `NAME` |模板的名称。 |
| `GOLDEN TAG` |金色标签一旦存在的名称； `DISABLED` 当模板选择退出黄金快照创建时；当黄金构建仍在运行时为空。 |
| `ERROR` |黄金构建失败时的`ERROR`； `-o yaml` 显示完整消息。 |
| `AGE` |自创建模板以来已过去的时间。 |
### 演员生命周期
管理工作负载的执行状态。
*（注意：参与者通过用户提供的名称进行标识，该名称必须是有效的 DNS-1123 标签）*
```bash
# Create a new actor from an ActorTemplate.
kubectl ate create actor my-actor --template=<template-name> -a <atespace>

# Update an actor's template (requires the actor to be SUSPENDED) or worker selector.
kubectl ate update actor my-actor --template=<new-template-name> -a <atespace>
kubectl ate update actor my-actor --worker-selector=tier=paid,env=prod -a <atespace>
kubectl ate update actor my-actor --worker-selector="" -a <atespace>

# Resume an actor (assigns it to a free worker and restores its state)
kubectl ate resume actor my-actor -a <atespace>

# Suspend an actor (snapshots its state and frees the worker). By default the
# snapshot stays on the worker's node and is uploaded to storage in the background.
kubectl ate suspend actor my-actor -a <atespace>

# Suspend an actor and wait for its snapshot to reach storage.
kubectl ate suspend actor my-actor -a <atespace> --mode=sync

# Revert an actor to its last external snapshot (discards live or crashed state, or suspended state with a node-local snapshot, and returns to SUSPENDED)
# A suspended actor without a node-local snapshot is already at its external snapshot, so it cannot be reverted
kubectl ate revert actor my-actor -a <atespace>

# Delete an actor, terminating workloads and detaching volumes.
kubectl ate delete actor my-actor -a <atespace>
```

### 向 Actor 发送请求
`proxy actor` 将一个或多个本地 TCP 端口转发给参与者。它呈现
`spiffe://cluster.local/ns/ate-system/sa/atenet-client` 的客户端证书，因此安装必须在中列出该 ID
`--ingress-allowed-spiffe-ids`。
```bash
# Forward 127.0.0.1:8000 to actor port 80 (default when no ports are given).
kubectl ate proxy actor my-actor -a <atespace>
curl http://127.0.0.1:8000/

# Forward specific [local-port:]remote-port mappings.
kubectl ate proxy actor my-actor 8000:80 9090:9090 -a <atespace>
```

### 演员快照
暂停一个 actor 会创建一个持久的快照。标签使快照稳定，
Atespace 拥有的名称；已发布的标签可从其他 Atespace 使用。一个标签是
从暂停的演员创建并获取该演员快照的自己的副本，
所以事后暂停或删除演员无法收集它。
```bash
# List an Atespace's tags, all Atespaces' tags, or resolve tags by name.
kubectl ate get tags -a <atespace>
kubectl ate get tags -A
kubectl ate get tag <tag-name> [<tag-name> ...] -a <atespace>

# Tag the snapshot a suspended actor holds, then publish or unpublish the tag.
# After an asynchronous suspend, create tag uploads the local snapshot first if needed.
kubectl ate create tag <tag-name> -a <atespace> --actor <actor-name> [--scope published]
kubectl ate update tag <tag-name> -a <atespace> --scope published
kubectl ate update tag <tag-name> -a <atespace> --scope atespace

# Create an actor from a tag.
kubectl ate create actor <actor-name> -a <atespace> --template <template-name> --tag <tag-name>
kubectl ate delete tag <tag-name> -a <atespace>
```

### 出口政策
一个参与者至多有一个出口策略。请参阅[出口流量](../guides/egress-traffic.md)、[网络出口](../guides/network-egress.md)、[MITM 信任捆绑](../guides/egress-trust-bundle.md) 和[出口凭据注入](../guides/egress-credential-injection.md)，了解如何调解出站流量以及如何评估规则。
示例 `policy.yaml`：
```yaml
rules:
  - https:
      hostnames: ["api.anthropic.com", "api.openai.com"]
      ports:
        numbers: [443]
```

```bash
# Get an actor's egress policy.
kubectl ate get egress-policy <actor-name> -a <atespace>
kubectl ate get egress-policy <actor-name> -a <atespace> -o yaml

# Create an egress policy.
kubectl ate create egress-policy <actor-name> -a <atespace> -f policy.yaml

# Copy the egress policy of another actor.
kubectl ate get egress-policy <src-actor> -a <atespace> -o yaml | \
  kubectl ate create egress-policy <actor-name> -a <atespace> -f -

# Replace an actor's egress policy: dump it, edit the rules, send it back.
kubectl ate get egress-policy <actor-name> -a <atespace> -o yaml > policy.yaml
$EDITOR policy.yaml
kubectl ate update egress-policy <actor-name> -a <atespace> -f policy.yaml

# Delete an actor's egress policy; the actor keeps running with all egress denied.
kubectl ate delete egress-policy <actor-name> -a <atespace>

# Delete it only if it is still the policy you read.
kubectl ate delete egress-policy <actor-name> -a <atespace> --uid <uid> --version <n>
```

#### 细节
* `create` 可以获取没有 `metadata` 的清单，从命令行获取 `name` 和 `atespace`。
* `update` 替换整个策略并且清单元数据必须匹配 `uid`
 以及 `version` 表示正在更新的 `EgressPolicy`。
* 具有可选 `--uid` 和 `--version` 标志的 `delete` 仅在以下情况下删除该策略
 给定值仍然与 `get -o yaml` 报告的值匹配；否则服务器回答 `Aborted`。
#### `kubectl ate get egress-policy` 输出列
|专栏 |意义|
|---|---|
| `ATESPACE` |参与者及其策略所属的空间。 |
| `ACTOR` |策略适用的参与者。 |
| `RULES` |规则数量； `-o yaml` 按评估顺序显示它们。 |
| `VERSION` |该政策的版本在每次更新时都会发生变化。 |
| `AGE` |自策略创建以来已过去的时间。 |
### 日志
`kubectl ate logs` 需要资源类型子命令。唯一支持的资源类型是 `actor`：
```bash
# Print the logs an actor has produced on its current worker.
# -a/--atespace is required, since an actor is addressed by (atespace, name).
kubectl ate logs actor my-actor -a <atespace>

# Follow the logs with -f. The stream is aggregated across worker
# reassignments, so the same actor stays queryable as it teleports between pods.
kubectl ate logs actor my-actor -a <atespace> -f

# Show only one container's logs with -c/--container.
kubectl ate logs actor my-actor -a <atespace> -c my-container

# Pick a class of lines with --source: containers (every container's output,
# no lifecycle events) or lifecycle (only the actor's lifecycle events).
kubectl ate logs actor my-actor -a <atespace> --source=lifecycle
```

仅当参与者绑定到工作人员（即 `ACTOR_STATE_RUNNING`）时日志才可流式传输。对于跨工作人员迁移的历史记录，通过集中式日志后端（Loki、Elasticsearch 等）进行路由；请参阅[可观测性指南](../guides/observability.md)。
### 管理和设置
用于引导 Substrate 控制平面的命令。
```bash
# Generate a new Actor ID CA pool and push it directly to a Kubernetes Secret
kubectl ate admin make-ca-pool \
  --name actor-id-ca-pool \
  --secret-namespace ate-system \
  --ca-id "1"

# Generate a new JWT authority pool and push it to a Kubernetes Secret. The
# key is ES256 (--alg RS256, a 4096-bit RSA key, for relying parties that don't
# support ES256) and its ID defaults to the base64url SHA-256 of the public
# key's PKIX encoding (--key-id to override). The Secret holds the pool under
# "pool".
kubectl ate admin make-jwt-pool \
  --name actor-id-jwt-pool \
  --secret-namespace ate-system

# Rotate the JWT signing key. The new key is published but signs nothing until
# activated; activate it once relying parties have refetched the key set, and
# remove the old key once every token it signed has expired. list-jwt-keys
# shows each key's ID and algorithm and marks the active one.
kubectl ate admin list-jwt-keys --name actor-id-jwt-pool --secret-namespace ate-system
kubectl ate admin add-jwt-key --name actor-id-jwt-pool --secret-namespace ate-system
kubectl ate admin activate-jwt-key --name actor-id-jwt-pool --secret-namespace ate-system --key-id <new key ID>
kubectl ate admin remove-jwt-key --name actor-id-jwt-pool --secret-namespace ate-system --key-id <old key ID>
```
