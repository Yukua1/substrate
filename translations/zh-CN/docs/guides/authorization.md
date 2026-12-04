---
title: "Authorization"
linkTitle: "Authorization"
weight: 4
description: >
  How ate-api-server checks every call against an OpenFGA model, and how to manage roles and access.
---
# ate-api 授权
> [!警告]
> **不要将 `ate-client` 作为开发之外的引导程序所有者。**
> `ate-setup` 将共享 `ate-client` ServiceAccount 设为默认
> bootstrap 所有者，以便演示、基准测试和 e2e 测试有效。任何有能力的人
> 为其铸造一个代币，包括每个未通过的 `kubectl ate` 用户
> `--token-file`，则为全球所有者。对于共享或生产安装，
> 将 [引导程序所有者](#bootstrap-owners) 设置为您的运营商自己的主体。
`ate-api-server` 检查每个 API 调用
运行之前的 [OpenFGA](https://openfga.dev) 模型。 OpenFGA 嵌入
`ate-api-server` 并将其数据存储在同一个 PostgreSQL 数据库中。对于如何
调用者进行身份验证，请参阅[authentication.md](authentication.md)。
## How a call is checked

1. **身份验证** 将凭证转换为主体 ID，或拒绝它
 与`Unauthenticated`。
2.如果主体是引导程序所有者，则**授权**允许调用，
 拥有允许其访问策略的角色，或者是 Substrate
 组件及其所需的系统角色。否则，或者如果 RPC 没有
 规则，它返回 `PermissionDenied`。
## 设置
授权始终是强制执行的。 `ate-setup` 读取以下设置并
将其作为其上的 `--authz-bootstrap-owners` 标志传递给 `ate-api-server`
容器；不使用 `ate-setup` 的安装会在其
明显。如果没有引导程序所有者，`ate-api-server` 将无法启动。一个改变
卷`ate-api-server`。
|设置|环境变量|示例|
|---|---|---|
| `ateapi.authz.bootstrapOwners` | `ATE_API_AUTHZ_BOOTSTRAP_OWNERS` | `alice@example.com,bob@example.com` |
如果不设置`ateapi.authz.bootstrapOwners`，则`ate-setup`使用共享
`ate-client` 服务帐户 (`system:serviceaccount:<namespace>:ate-client`),
所以演示、基准测试和端到端测试都有效。请参阅顶部的警告
此页。
## 校长
主体是身份认证产生的。访问策略将其命名为
`user:<id>`； bootstrap 所有者列出了裸露的 `<id>`。
|来电者 | `<id>` |
|---|---|
| Kubernetes ServiceAccount 令牌 | `system:serviceaccount:<namespace>:<name>` |
|其他 JWT 提供商，例如 Google |令牌的 `sub`（对于 Google，是数字帐户 ID，而不是电子邮件）|
| Pod 证书 (mTLS) |它的 SPIFFE ID，例如`spiffe://cluster.local/ns/benchmarking/sa/default` |
被拒绝的调用使用 `:` 百分比编码来命名错误中的主体
(`user:system%3Aserviceaccount%3A...`);使用前对其进行解码。
## Bootstrap 所有者
Bootstrap 所有者始终在全局范围内持有 `owner`，无论访问方式如何
政策说。他们编写安装的首次访问策略并恢复访问
如果那些坏了。
- 它们来自配置，而不是 API。 `ate-api-server` 读取它们
 如果列表为空则启动并退出。正在重启
 新列表立即生效。
- 任何可以验证的主体 `ate-api-server` 都可以是其中之一。
- 只要 `ate-client` 为 1，`ate-setup` 就会发出警告。
- 保持清单简短。授予日常管理员 `owner` 全局访问权限
 相反，可以通过 API 撤销它。
例如，对于 JWT 提供商，其令牌携带用户的电子邮件为 `sub`：
```sh
ATE_API_AUTHZ_BOOTSTRAP_OWNERS=alice@example.com,bob@example.com go run ./cmd/ate-setup deploy ate-system
```

要使您的 Google 帐户成为引导程序所有者，请使用其数字 `sub`：
```sh
gcloud auth print-identity-token | cut -d. -f2 | base64 -d 2>/dev/null | jq -r .sub   # your sub
ATE_API_AUTHZ_BOOTSTRAP_OWNERS=<sub>,system:serviceaccount:ate-system:ate-client \
  go run ./cmd/ate-setup deploy ate-system   # keep ate-client for demos and benchmarks
```

然后将 Google 提供程序添加到 `ate-api-authentication` ConfigMap 中并
重启`ate-api-server`
([authentication.md](authentication.md#configuring-jwt-providers))，并充当
你自己：
```sh
gcloud auth print-identity-token > me.token
kubectl ate --token-file me.token get atespaces
```

## `kubectl ate` 和 `ate-setup` 身份
`kubectl ate` 从 `--token-file` 发送令牌。如果没有一个，它就会铸造一个
`ate-client`（或 `ATE_CLIENT_SERVICE_ACCOUNT`）的代币；看到
[身份验证.md](authentication.md#people-running-kubectl-ate)。
`ate-setup` 调用 API 仅用于部署和删除演示和基准测试，如下所示
`ate-client`。如果您将 `ate-client` 排除在引导程序所有者之外，请授予它
策略中的访问或这些步骤被拒绝。
## 角色
角色是在**全局**范围内授予的，该范围涵盖每个atespace，或者在
一个**atespace**。
|许可 |全球拥有者|全球观众| Atespace 所有者 | Atespace编辑| Atespace 查看器 |
|---|:-:|:-:|:-:|:-:|:-:|
|创建空间；列出所有空间 | ✅ |仅列出 | | | |
|获取 atespace | ✅ | ✅ | ✅ | ✅ | ✅ |
|删除atespace | ✅ | | ✅ | | |
|获取访问策略 | ✅ | ✅ | ✅（自己的）| ✅（自己的）| ✅（自己的）|
|创建、更新、删除访问策略 | ✅ | | ✅（自己的）| | |
|获取并列出参与者、参与者模板、标签、出口策略 | ✅ | ✅ | ✅ | ✅ | ✅ |
|创建、更新、删除参与者和参与者模板 | ✅ | | ✅ | ✅ | |
|恢复、暂停、恢复参与者 | ✅ | | ✅ | ✅ | |
|创建、更新、删除出口策略 | ✅ | | ✅ | ✅ | |
|创建、发布、删除标签 | ✅ | | ✅ | ✅ | |
|从标签创建演员 (`sourceTag`) | ✅ | | ✅ | ✅ | |
|工人：获取、列出、列出分配| ✅ | ✅ | | | |
| Workers：创建、更新、删除、耗尽 | ✅ | | | | |
### 系统角色
Substrate's components hold roles that access policies cannot grant, and only
through their pod certificates. `ate-api-server`'s `--controller-spiffe-id`,
`--egress-gateway-spiffe-id`, `--ingress-router-spiffe-id` and
`--api-server-sidecar-spiffe-id` flags bind them, defaulting to the install's;
`atelet`'s comes from `--atelet-service-account`.

| Role | Held by | Allows |
|---|---|---|
| `controller` | `ate-controller` | Create, get, list, update, delete and drain workers |
| `egress_gateway` | `atenet-egress`, and any other SPIFFE IDs passed with `--egress-gateway-spiffe-id`, which ate-setup sets from `ATE_EGRESS_GATEWAY_EXTRA_SPIFFE_IDS` | Get actors and their egress policies; list actors across all atespaces; mint actor JWTs |
| `ingress_router` | `atenet-router` | Resume actors; list actors across all atespaces |
| `atelet` | `atelet` | Get actors' egress policies, for the worker that enforces them |
| `api_server_sidecar` | the `ate-api-server` pod identity, which its sidecars share, today the objectstore control plugin | Get actors, to derive the snapshot prefixes a per-actor storage credential may cover |

只有 `egress_gateway` 可以铸造演员凭证：即使是全局所有者也不能，
因为凭证可以让其持有者充当参与者。
## 每个 RPC 的检查
gRPC 拦截器在处理程序运行之前进行每项检查
([`registry.go`](../../cmd/ateapi/internal/authz/registry.go),
[`model.fga`](../../cmd/ateapi/internal/authz/model.fga))。当 RPC 列出时
几项检查，都必须通过。
Roles inherit: an owner is also an editor and a viewer, an editor is also a
viewer, and a global role holds the same role in every atespace. So
"atespace editor" below also means atespace owner, global owner, and so on.

### Atespaces and access policies

|远程过程调用 |许可，开启 |允许|
|---|---|---|
| `CreateAtespace` | `can_create_atespace`，全球 |全球拥有者|
| `ListAtespaces` | `can_list_atespaces`，全球 |全球观众|
| `GetAtespace` | `can_get`，atespace | Atespace 查看器 |
| `DeleteAtespace` | `can_delete`，atespace | Atespace 所有者 |
| `GetGlobalAccessPolicy` | `can_get_access_policy`，全球 |全球观众|
| `CreateGlobalAccessPolicy`、`UpdateGlobalAccessPolicy` | `can_create_access_policy` / `can_update_access_policy`，全球 |全球拥有者|
| `GetAtespaceAccessPolicy` | `can_get_access_policy`，atespace | Atespace 查看器 |
| `CreateAtespaceAccessPolicy`、`UpdateAtespaceAccessPolicy`、`DeleteAtespaceAccessPolicy` | `can_create_access_policy` / `can_update_access_policy` / `can_delete_access_policy`，atespace | Atespace 所有者 |
### 演员模板和演员
|远程过程调用 |许可，开启 |允许|
|---|---|---|
| `CreateActorTemplate` | `can_create_actor_template`、`metadata.atespace` | Atespace编辑|
| `GetActorTemplate` | `can_get`，模板|其atespace 的查看者|
| `DeleteActorTemplate` | `can_delete`，模板| atespace 编辑 |
| `ListActorTemplates` | `can_list_actor_templates`，atespace，如果没有给出，则为全局 | Atespace 查看器；所有空间的全局查看器|
| `CreateActor` | 1. `can_create_actor`，演员的atespace<br>2。 `can_use_template`，演员模板<br>3。 `can_use_tag`、`sourceTag`（如果有）| 1. Atespace编辑器<br>2。模板atespace的查看器，可能是另一个<br>3。标签atespace的编辑器。当省略 `sourceTag` 时，处理程序将解析模板的黄金标记，而不检查 `can_use_tag`。 |
| `UpdateActor` | 1. `can_update`，演员<br>2。 `can_use_template`，请求中的模板| 1. 其atespace<br>2的编辑。模板atespace的查看器，因此演员无法切换到其编辑器无法使用的模板 |
| `GetActor` | `can_get`，演员 |其空间的查看者； `atenet-egress`；对象库控制插件|
| `DeleteActor` | `can_delete`，演员 | atespace 编辑 |
| `ListActors` | `can_list_actors`，atespace，或全局（如果没有给出）| Atespace 查看器；适用于所有 atespace、全局查看器、`atenet-router` 或 `atenet-egress` |
| `SuspendActor`、`RevertActor` | `can_suspend` / `can_revert`，演员 | atespace 编辑 |
| `ResumeActor` | `can_resume`，演员 | atespace 编辑； `atenet-router` |
| `GetActorEgressPolicy` | `can_get_egress_policy`，演员 |其空间的查看者； `atenet-egress`； `atelet` |
| `CreateActorEgressPolicy`、`UpdateActorEgressPolicy`、`DeleteActorEgressPolicy` | `can_create_egress_policy` / `can_update_egress_policy` / `can_delete_egress_policy`，演员 | atespace 编辑 |
| `MintActorJwt` | `can_mint_actor_jwt`，演员 |仅限 `atenet-egress` |
### 标签
| RPC | Permission, on | Allowed for |
|---|---|---|
| `CreateTag` | `can_create_tag`, the source actor's atespace, where the tag is stored | Atespace editor |
| `GetTag` | `can_get`, the tag | Viewer of its atespace |
| `UpdateTag` (including publishing) | `can_update`, the tag | Editor of its atespace |
| `DeleteTag` | `can_delete`, the tag | Editor of its atespace |
| `ListTags` | `can_list_tags`, the atespace, or global if none is given | Atespace viewer; global viewer for all atespaces |

### 工人
工人没有办公空间；他们的权限来自全局范围。
| RPC | Permission, on | Allowed for |
|---|---|---|
| `CreateWorker` | `can_create_worker`, global | Global owner; `ate-controller` |
| `ListWorkers` | `can_list_workers`, global | Global viewer; `ate-controller` |
| `GetWorker` | `can_get`, the worker | Global viewer; `ate-controller` |
| `UpdateWorker`, `MarkWorkerAvailable`, `MarkWorkerUnavailable` | `can_update`, the worker | Global owner; `ate-controller` |
| `DeleteWorker` | `can_delete`, the worker | Global owner; `ate-controller` |
| `DrainWorker` | `can_drain`, the worker | Global owner; `ate-controller` |
| `ListWorkerActorAssignments` | `can_list_actor_assignments`, the worker | Global viewer |

### 工人服务
拦截器会跳过这些；每个处理程序都需要 `atelet` 的 pod
证书。
|远程过程调用 |呼叫者必须是 |
|---|---|
| `AcquireWorkerEpoch` |工作节点上的 `atelet` |
| `RegisterWorker` |工作节点上的 `atelet` |
| `SetWorkerSandboxRuntimes` |工作节点上的 `atelet` |
| `ReportActorCrashed` |托管 actor 的工作节点上的 `atelet` |
| `RequestActorSuspend` |托管 actor 的工作节点上的 `atelet` |
| `MintWorkerActorJwt` |托管参与者的节点上的 `atelet` |
| `MintWorkerActorCertificate` | `atelet` 在参与者分配给的工作节点上 |
| `ReportActorSnapshotState` |演员所在的节点上的 `atelet` |
### 每个 RPC
- An RPC with no rule is denied, and a test fails the build if a served RPC
  has none.
- gRPC reflection is open to any authenticated caller, like Kubernetes API
  discovery, since it returns only the API schema, which is public in
  `api/ateapi/v1/ateapi.proto`. Any other streaming RPC is denied.
- An unauthenticated caller gets `Unauthenticated` before its request is read.
- A missing or invalid resource name returns `InvalidArgument`; no check is
  skipped.

## Managing access

每个作用域都有一个名为 `default` 的访问策略，由 `kubectl ate` 管理
使用 `--global` 或 `-a <atespace>`：
```yaml
# policy.yaml
metadata:
  name: default
bindings:
- role: editor
  members:
  - user:system:serviceaccount:ate-users:alice
- role: viewer
  members:
  - user:system:serviceaccount:ate-users:bob
```

```sh
kubectl ate --token-file me.token create access-policy -a team-a -f policy.yaml
kubectl ate --token-file me.token get access-policy -a team-a -o yaml > current.yaml
kubectl ate --token-file me.token update access-policy -a team-a -f current.yaml
kubectl ate --token-file me.token delete access-policy -a team-a
```

- 全球保单接受`owner`和`viewer`； atespace政策也接受
 `editor`。
- `update` 取代了整个保单，需要 `uid` 和 `version`
 `get -o yaml`。如果策略发生更改或被删除并重新创建，则会失败，
 自从。
- 全局策略不可删除；而是在没有绑定的情况下更新它。
- 删除 atespace 会删除其策略，因此会启动重新创建的 atespace
 没有。已针对旧 atespace 授权且仍在中的请求
 跨越删除和重新创建的飞行可以应用于新的。参见
 [已知限制](#known-limitations)。
- 更改将在下次调用时生效。
## 恢复访问
如果没有主体，任何人都可以验证持有 `owner`（例如，
通过电子邮件而不是数字 `sub` 列出的 Google 帐户），任何人都可以
重新部署 `ate-api-server` 可以恢复：与引导程序所有者重新部署他们
可以使用、修复策略，然后与目标所有者一起重新部署。
```sh
ATE_API_AUTHZ_BOOTSTRAP_OWNERS=alice@example.com go run ./cmd/ate-setup deploy ate-system
```

## 生产准备
对于共享集群，除了替换默认引导程序所有者之外：
- **在访问策略中赋予人们自己的身份**，并让他们通过
 `--token-file` 带有来自受信任的 JWT 提供商或他们自己的令牌
 ServiceAccount ([authentication.md](authentication.md#people-running-kubectl-ate))。
- **限制谁可以充当 ServiceAccount 引导程序所有者。** 任何可以的人
 在其命名空间中创建 `serviceaccounts/token` 或 pod，或更改 RBAC
 在那里，可以获得它的令牌。检查谁可以，并对审核事件发出警报：
  
```sh
  kubectl auth can-i create serviceaccounts/ate-client --subresource=token -n ate-system --as alice@example.com
  
```

### 尚不支持
- **组。** 策略成员是个人委托人。
- **登录。** 请参阅 [authentication.md](authentication.md#not-yet-supported)。
## 已知限制
- **Atespace 名称不得重复使用。** 拨款由 atespace 名称作为密钥，
 并且调用在写入运行之前被授权。如果删除了atespace
 并以相同的名称重新创建，授权针对旧的请求
 atespace 仍在飞行中，删除并重新创建可以降落在
 新的，包括授予访问权限或删除它。什么都没有
 强制使用唯一的名称。一旦删除了atespace，就不要创建另一个atespace
 一个在这个名字下的人；请改用新名称。
- **标签可以复制演员的数据。** 标签是演员数据的持久副本
 内存和磁盘，包括秘密，并且比演员的寿命更长。任何空间
 编辑器可以标记、发布和克隆空间中的任何演员。
- **委托人不符合发行人资格。** 如果 `ate-api-server` 更信任
 比一个 JWT 提供商，任何一个可以发行 `sub` 的令牌
 另一个主体的 ID（包括引导程序所有者的 ID）充当该主体。 
系统角色不受影响：它们需要组件的 pod 证书。
- **atespace是唯一的边界。**没有每个演员或
 每个模板补助金。
- **任何atelet都可以读取任何actor的出口策略。** 每个节点的atelet
 共享一个身份，因此 `atelet` 角色不仅限于其上的演员
 节点（[#1564](https://github.com/agent-substrate/substrate/issues/1564)）。