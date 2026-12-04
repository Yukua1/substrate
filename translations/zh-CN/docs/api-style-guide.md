---
docsite: false
---
# Substrate gRPC API 风格指南
This document is the authoritative style guide for Substrate public APIs. Today this only includes `ate-apiserver` API.

本指南源自 [Google 的 AIP（API 改进提案）](https://google.aip.dev/)，并采用了其大部分约定。明确指出分歧并给出理由。
---
## 1. 面向资源的设计
*遵循 [AIP-121](https://google.aip.dev/121)。*
API 围绕**资源**（名词）和一小组标准**方法**（动词）构建。标准方法有获取、列出、创建、更新和删除。 **自定义方法** 处理不适合这些模式的操作（例如，Actor 的暂停、恢复、恢复）。
规则：
- API 公开的每个主要名词都是一种资源。
- 强烈推荐标准方法。自定义方法是例外，而不是常态。
- 资源模式在引用它的所有标准方法中必须相同（即，获取、创建、更新和删除都返回相同的 `Actor` 消息）。
---
## 2. 资源命名和标识
**与 [AIP-122](https://google.aip.dev/122) 不同。**
AIP-122 通过单个不透明路径字符串（例如 `publishers/123/books/les-miserables`）来标识资源。 Substrate 使用 **双字段标识**：`atespace`（命名空间）和 `name`。这类似于 Kubernetes 如何识别对象并避免解析分层路径字符串的歧义。
资源要么是**atespace范围**，要么是**global范围**。范围是资源类型的固定属性，而不是单个实例的固定属性。例如，`Actor` 资源
是 **atespace 范围的**，而 `Atespace` 资源自然是 **全局范围的**。
### 2.1 身份和范围
* Atespace 范围内的资源属于atespace。它们的标识是 `(atespace, name)`，在资源类型中是唯一的。
* 全局范围的资源在整个 Substrate 安装中是全局的，不属于任何 atespace。对于这些，身份仅是 `name`。
在这两种情况下，`metadata` 字段都包含 `atespace` 和 `name`。对于全局资源，`atespace` 必须始终为空。
```proto
message Actor {
  // Common resource metadata: atespace, name, and other standard fields (see section #6).
  ResourceMetadata metadata = 1;

  // ... other fields
}


message ResourceMetadata {
  // The atespace this resource belongs to. Empty if the resource has global-scope.
  string atespace = 1;
  // The name of this resource, unique within its atespace (or globally, for global-scoped resources).
  string name = 2;

  // ... other common resource fields
}
```

- Substrate 中的所有资源必须有一个 `ResourceMetadata metadata = 1` 字段来保存公共字段，其中包括 `atespace` 和 `name`。
- 如果资源类型具有全局范围，则 `atespace` 字段必须始终为空。
### 2.2 字符限制
`atespace` 和 `name` 都必须是有效的资源名称。
有效的资源名称必须符合以下规则：
- 仅小写字母数字字符和连字符。
- 必须以小写字母数字字符开头。
- 必须以小写字母数字字符结尾。
- 最多 63 个字符。
- 正则表达式：`^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`
Resource names are valid RFC-1123 DNS labels.

### 2.3 `ObjectRef` — 引用类型
`ObjectRef` 消息表示指向 Substrate 资源的“指针”。
```proto
message ObjectRef {
  string atespace = 1;
  string name     = 2;
}
```

在需要引用资源的地方使用 `ObjectRef`。例如：
**1.请求消息** — 识别要操作的特定资源：
```proto
message GetActorRequest {
  ObjectRef actor = 1;
}

message DeleteActorRequest {
  ObjectRef actor   = 1;

  // ... other fields
}
```

**2.跨资源引用** - 当一个资源的字段引用另一个 atespace 范围的资源时：
```proto
message Actor {
  ResourceMetadata metadata = 1;

  // The ActorTemplate this actor was derived from.
  ObjectRef actor_template = 2;

  // ... other fields
}
```

字段名称是引用的逻辑名称（例如 `actor_template`），而不是 `actor_template_name` 或 `actor_template_ref`。
请注意，这假设 ActorTemplate 也是底层 gRPC API 中的资源（而不是 KRM 中的资源）。
- 不要嵌入完整的资源消息作为参考字段。
- 不要使用单个组合字符串，例如 `"atespace/name"`。调用者必须解析它。
- 不要将普通的 `string {resource}_name` 字段用于全局范围的引用 - 使用 `ObjectRef` 来实现一致性和类型安全。
TODO：确定指向与引用者*相同* atespace 中的资源的交叉引用的约定：调用者是否必须显式填写 `atespace`，或者将其留空，然后服务器根据引用者的 atespace 解析/验证它。目前的倾向是要求填写。
### 2.4 子资源
**子资源**是嵌套在父资源下的资源。它仅存在于该父级的上下文中，通过父级到达并与其一起删除。例如 `Actor` 下的 `EgressPolicy`、`Atespace` 下的 `AccessPolicy` 以及 `Worker` 下的 `ActorAssignment`。
子资源的父资源也可以是 **Global**，即代表整个 Substrate 安装的隐式根。全局 `AccessPolicy` 是 Global 的子资源。
仅“存在于”atespace 中的资源不是 `Atespace` 的子资源。 `Actor` 是 atespace 范围的但是顶级的，有它自己的标准方法和它自己的 `ObjectRef`。仅“引用”另一个资源的资源也不是其子资源。 `Tag` 通过 `source_actor` 引用其源 `Actor`，但寿命比它长。
规则：
- 每个实例只有一个父实例，并且永远不会改变。子资源类型可以允许多个父类型，包括全局。
- 删除父资源**必须**删除其子资源。
- 子资源与其父资源具有相同的范围。 `metadata.atespace` **必须**等于父级的atespace。对于 `EgressPolicy`，它是演员的空间。对于 `Atespace` 下的 `AccessPolicy` 来说，它是空的，因为 `Atespace` 是全局范围的，并且对于 Global 的每个子资源来说它都是空的。
- `metadata.name` **必须**在该类型的父级子资源中是唯一的。单例被命名为 `default`（参见#2.5 节）。
- 消息**必须**为子资源本身命名，没有父类型。使用 `EgressPolicy`，而不是 `ActorEgressPolicy`。允许多个父类型的子资源在每个子资源下使用相同的消息，并且 RPC 名称可以区分父类型（全局下的 `AccessPolicy` 和 `Atespace` 下的 `AccessPolicy`）。
- RPC 名称**必须**是标准动词，然后是父类型，然后是子资源类型，如 `GetActorEgressPolicy`、`CreateAtespaceAccessPolicy` 和 `ListWorkerActorAssignments` 中。对于 Global 子资源，父类型为 `Global`，如 `GetGlobalAccessPolicy`。
- 请求**必须**使用以父类型（`actor`、`atespace`、`worker`）命名的 `ObjectRef` 字段来标识父节点。获取和删除请求**必须**还携带一个保存子资源名称的 `name` 字段，并且对于单例 `name` **必须**是 `default`。对 Global 子资源的请求不携带父引用，因为 Global 没有标识。
- 在创建和更新时，子资源嵌入到以其 Snake_case 类型（`egress_policy`、`access_policy`）命名的字段中。它的 `metadata` **必须** 与父级一致，不匹配将返回 `INVALID_ARGUMENT`。
- 子资源可以由系统管理，例如`ActorAssignment`。系统将其创建和删除作为其他操作的一部分，并且 API 仅公开 List 和（可选）Get。
- 子资源的方法遵循第 #3 节。 Update 使用 `uid` 和 `version` 前提条件替换整个对象，Delete 采用 `DeleteOptions`，List 进行分页。
### 2.5 单例
**单例**是一种资源类型，每个父级最多允许一个实例。例如，每个 `Actor` 最多有一个 `EgressPolicy`，每个 `Atespace` 最多有一个 `AccessPolicy`，Global 也是如此。
规则：
- 客户端**必须**始终将 `metadata.name` 设置为 `default`。任何其他值（包括空值）都会失败并显示 `INVALID_ARGUMENT`。
- 单例**不得**具有 List 方法。
- Get **必须**返回`NOT_FOUND`，直到创建单例。
- 如果单例存在，则创建**必须**返回`ALREADY_EXISTS`。它从来都不是更新插入。
---
## 3. 标准方法
以下部分介绍了每种标准方法。 AIP-13x 的主要修改是如何在请求中标识资源：`ObjectRef` 字段而不是 `name` 路径字符串。
### 3.1 获取
*遵循 [AIP-131](https://google.aip.dev/131)。*
```proto
rpc GetActor(GetActorRequest) returns (Actor) {}

message GetActorRequest {
  ObjectRef actor = 1;
}
```

规则：
- RPC 名称**必须**以 `Get` 开头，后跟单数资源名称。
- 请求消息名称**必须**与带有 `Request` 后缀的 RPC 名称匹配。
- 响应**必须**是资源本身 - 而不是 `GetActorResponse` 包装器。
- 请求**必须**使用单个 `ObjectRef` 字段标识资源（对于 atespace 范围和全局范围的资源）。
- 该字段**必须**以资源自己的snake_case类型名称命名（例如，`actor`代表`Actor`，`tag`代表`Tag`），而不是像`name`或`ref`这样的通用名称。
- 请求**必须**没有其他字段。子资源的 Get 请求携带其父资源的 `ObjectRef` 和 `name`（请参阅第 #2.4 节）。
- 如果资源不存在：返回`NOT_FOUND`。
### 3.2 列表
*改编自[AIP-132](https://google.aip.dev/132)。*
```proto
rpc ListActors(ListActorsRequest) returns (ListActorsResponse) {}

message ListActorsRequest {
  // The atespace to list actors from.
  string atespace = 1;

  // Pagination controls. Reused across every List<Type>Request.
  ListOptions options = 2;
}

message ListOptions {
  // Maximum number of resources to return. The server may return fewer.
  // If unspecified, defaults to a server-chosen value.
  // The maximum value is 1000; values above 1000 are coerced to 1000.
  int32 page_size = 1;

  // Pagination token from a previous response of the same List method.
  // Omit or leave empty for the first request.
  string page_token = 2;
}

message ListActorsResponse {
  repeated Actor actors = 1;

  // Pagination token for the next page.
  // Empty if this is the last page.
  string next_page_token = 2;
}
```

规则：
- RPC 名称**必须**以 `List` 开头，后跟**复数**资源名称，如其 `(resource)` 选项声明的那样（请参阅#11.1 节）。
- 请求和响应消息名称**必须**与带有 `Request`/`Response` 后缀的 RPC 名称匹配。 （与获取/创建/更新不同，列表响应不是资源本身。）
- `page_size` 和 `page_token` **必须** 在名为 `options` 的 `ListOptions` 字段中携带。其他非资源“控制”字段属于 `ListOptions`，而不是请求中的松散顶级字段。
- `next_page_token` **必须**出现在每个列表响应消息中。当没有更多页面时，它**必须**为空。
- 重复资源字段**必须**使用资源名称的复数形式（例如，`actors`，而不是 `actor`）。
- 如果用户提供的 `page_size` 高于最大值，则静默强制它。如果用户提供负值，则返回 `INVALID_ARGUMENT`。
- 不支持 AIP-132 中指定的排序和过滤。
- 客户端必须迭代所有页面，直到返回空的 `next_page_token`。客户端不应假设空结果（即 len(actors) == 0）意味着流的结束。
**与 AIP-132 的分歧：** AIP-132 将 `page_size` 和 `page_token` 置于请求的顶层。 Substrate 将它们分组在共享的 `ListOptions` 消息中，遵循 `DeleteOptions` 模式（第 #3.5 节），因此每个 List 方法都带有相同的控件和相同的验证。
### 3.3 创建
*改编自[AIP-133](https://google.aip.dev/133)。*
```proto
rpc CreateActor(CreateActorRequest) returns (Actor) {}

message CreateActorRequest {
  // The actor to create.
  // actor.metadata.atespace and actor.metadata.name together specify the resource's identity
  // and must both be set by the caller.
  Actor actor = 1;
}
```

规则：
- RPC 名称**必须**以 `Create` 开头，后跟单数资源名称。
- 响应**必须**是资源本身 - 而不是 `CreateActorResponse` 包装器。
- 嵌入资源字段**必须**以资源自己的snake_case类型名称命名（例如`actor`代表`Actor`），而不是像`resource`或`body`这样的通用名称。
- `actor.metadata.atespace` 和 `actor.metadata.name` 是 **必需** 且由调用者指定。服务器不会生成它们。
- 其他元字段（例如 `uid`、时间戳、`version` 等）是服务器端生成的，指定时会被忽略。
- 如果具有相同 `(atespace, name)` 的资源已存在：返回 `ALREADY_EXISTS`。
- 如果资源类型是 atespace 范围的，则必须指定 `actor.metadata.atespace`，否则服务必须返回 `INVALID_ARGUMENT`。
- 非资源“控制”字段（例如，空运行、幂等令牌）属于作为 `options` 字段嵌入的共享 `CreateOptions` 消息中，遵循 `DeleteOptions` 模式（第 #3.5 节）——而不是请求中松散的顶级字段。
**Divergence from AIP-133:** AIP-133 separates `parent` + `{resource}_id` from the resource body because AIP-122 makes the resource `name` field output-only (constructed by the server from the parent path). In Substrate's model, `atespace` and `name` are directly caller-specified identity fields on the resource, so duplicating them at the top level of the request adds no information and creates ambiguity about which one wins. The embedded resource is the single source of truth for identity on create.

### 3.4 更新
*遵循 [AIP-134](https://google.aip.dev/134)。不同之处在于替换资源而不是修补它。*
更新使用**完全替换模型**（相当于 HTTP PUT）。请求中携带的资源*是*客户端想要存在的资源。服务器管理
字段被忽略。
```proto
rpc UpdateActor(UpdateActorRequest) returns (Actor) {}

message UpdateActorRequest {
  // The actor to update.
  // actor.metadata.atespace and actor.metadata.name identify which resource to update.
  // actor.metadata.uid and actor.metadata.version are the preconditions the
  // update is written against, and are required.
  //
  // Every other field of the actor is replaced with what the request carries.
  // A field the request leaves unset is cleared, so a field that is immutable
  // and unset is rejected rather than silently dropped.
  Actor actor = 1;
}
```

客户端通过读取-修改-写入：`Get` 资源进行更新，更改他们想要更改的字段，然后将整个内容发回。它们回显的 `uid` 和 `version` 保护使往返能够安全地防止并发写入。
规则：
- RPC 名称**必须**以 `Update` 开头，后跟单数资源名称。
- 响应**必须**是资源本身 - 而不是 `UpdateActorResponse` 包装器。 
- **仅输出**字段 — 服务器管理，从不由客户端设置（`uid`、`version`、`create_time`、`update_time`、`delete_time` 和整个 `status` 子消息）。请求中携带的任何内容都将被忽略，并保留服务器自己的值。 
- **不可变**字段（`atespace`、`name` 和特定于资源的字段，例如演员的 `source_tag`）在创建时由调用者设置，并在之后固定。更改字段（包括省略字段）的请求**必须**返回命名该字段的 `INVALID_ARGUMENT`。
- 嵌入资源字段**必须**以资源自己的snake_case类型名称命名（例如`actor`代表`Actor`），而不是像`resource`或`body`这样的通用名称。
- 除了子资源的父级 `ObjectRef` 之外，请求**必须**没有其他字段（请参阅#2.4 节）。
- 携带服务器不知道的字段的请求，在任何嵌套级别，**必须**返回命名该字段的 `INVALID_ARGUMENT`，就像每个 RPC 一样。只有客户端不知道的字段是一种不同的情况：修改其读取的资源的客户端将它们原封不动地发回，因此来自较旧客户端的更新不会清除较新服务器集的字段。
- 资源的`atespace`和`name`标识要更新的资源；它们本身不可更新。
- 如果资源不存在：返回`NOT_FOUND`。
- 嵌入资源的 `metadata` 中的 `version` 和 `uid` 字段是**必需**先决条件（请参阅第 #7 节）。未设置任何一个的请求都是盲写，**必须**返回 `INVALID_ARGUMENT`。它们是客户端作为守卫回显的控制字段，而不是它编辑的字段。
### 3.5 删除
*遵循 [AIP-135](https://google.aip.dev/135)。返回类型有所不同。*
```proto
rpc DeleteActor(DeleteActorRequest) returns (Actor) {}

message DeleteActorRequest {
  ObjectRef actor = 1;

  // Optional per-delete options. Reused across every Delete<Type>Request.
  DeleteOptions options = 2;
}

// DeleteOptions carries per-delete controls. Today it holds optional
// preconditions that guard against acting on a resource that is not in the
// state the caller expects (see section #7).
message DeleteOptions {
  // If non-zero, delete only if the server's current version matches.
  int64 version = 1;
  // If non-empty, delete only if the server's current uid matches. Guards
  // against name reuse across lifecycles (see section #7).
  string uid = 2;
}
```

Rules:
- RPC name **must** begin with `Delete` followed by the singular resource name.
- Response **must** be the deleted resource.
- Request **must** identify the resource with an `ObjectRef` field (for both atespace-scoped and global-scoped resources).
- That field **must** be named after the resource's own snake_case type name (e.g. `actor` for `Actor`, `tag` for `Tag`), not a generic name like `name` or `ref`.
- If the resource does not exist: return `NOT_FOUND`.
- `version` and `uid` preconditions are honored via a `DeleteOptions` field (see section #7). Both are optional; the zero value skips the check.
- Further non-resource "control" fields (e.g. dry-run) belong in `DeleteOptions`, not as loose top-level fields on the request.
- `DeleteOptions` **must** have only the fields defined above. This list may be extended in the future with options such as `dry_run` or `force`.


TODO：删除操作是同步的，但可能会重新审视这一点并引入软删除的概念
允许外部控制器和上游系统/自动化对资源删除做出反应（例如通过 k8s 终结器等机制）。
---
## 4. 自定义方法
*遵循 [AIP-136](https://google.aip.dev/136)。*
自定义方法适用于未完全映射到 CRUD 的操作：生命周期转换（挂起、恢复、恢复）、长时间运行的操作或具有标准更新语义会歪曲的副作用的命令。
```proto
rpc SuspendActor(SuspendActorRequest) returns (SuspendActorResponse) {}

message SuspendActorRequest {
  ObjectRef actor = 1;
}

message SuspendActorResponse {
  Actor actor = 1;
}
```

规则：
- RPC 名称**必须**是动词短语：`{Verb}{Resource}`（例如，`SuspendActor`、`ResumeActor`）。
- RPC 名称**不得** 以标准动词开头（`Get`、`List`、`Create`、`Update`、`Delete`）。以 1 命名的方法是标准方法，遵循第 #3 节。
- 请求消息名称**必须**与带有 `Request` 后缀的 RPC 名称匹配。
- 请求**必须**使用 `ObjectRef` 字段标识目标资源（对于 atespace 范围和全局范围的资源）。
- 响应消息名称**必须**与带有 `Response` 后缀的 RPC 名称匹配。自定义方法**不能**直接返回资源；将其放在响应的字段中，以便稍后可以添加特定于方法的输出（例如，`ResumeActorResponse.resumed`）。
---
## 5. 字段命名
*遵循 [AIP-140](https://google.aip.dev/140) 和 [AIP-149](https://google.aip.dev/149)。*
- Field definitions in proto files **must** use `lower_snake_case`.
- Boolean fields **must** omit the `is_` prefix: use `disabled`, not `is_disabled`. Exception: use `is_` when the bare word would be a reserved keyword in common languages.
- Repeated fields **must** use the plural noun form: `containers`, not `container`.
- Non-repeated fields **must** use the singular form: `container`, not `containers`.
- Field names **must** be nouns, not verbs: `worker_selector`, not `select_workers`.
- Use standard abbreviations where well-established: `config`, `spec`, `id`, `info`, `stats`.
- Adjectives come before the noun: `suspended_actors`, not `actors_suspended`.
- Avoid prepositions in field names: `error_reason`, not `reason_for_error`.
- `google.protobuf.Timestamp` fields **must** end in `_time`, following [AIP-142](https://google.aip.dev/142): use `create_time`, `expire_time`, or `crash_time`, not `created_at` or `expires_at`.

### 5.1 枚举命名
*遵循 [AIP-126](https://google.aip.dev/126)。因需要 AIP-126 的两项建议而有所不同。*
- 枚举类型名称**必须**使用 `PascalCase`，如消息名称：`ActorState`。
- 枚举值**必须**使用`UPPER_SNAKE_CASE`。
- 对于顶级枚举和嵌套枚举，枚举值**必须**以枚举名称为前缀。某些语言（包括 C++）将枚举值提升到父命名空间中，这可能会导致同一原始包或消息中的枚举之间发生冲突。
- 零值**必须**为`{ENUM_NAME}_UNSPECIFIED`，意思是“未设置”。
```proto
enum ActorState {
  ACTOR_STATE_UNSPECIFIED = 0;
  ACTOR_STATE_RUNNING     = 1;
  ACTOR_STATE_SUSPENDED   = 2;
}
```

**与 AIP-126 的分歧：** AIP-126 使枚举名称前缀和 `_UNSPECIFIED` 为零值*推荐*；基材两者都需要。
### 5.2 现场存在 (`optional`)
**仅**当 null 和零值（`false`、`0`、`""`）对于该字段的含义在语义上不同时，才在标量字段上使用 `optional` 关键字。不要普遍使用 `optional` 或作为更新语义的解决方法 - 更新会替换整个资源（第 #3.4 节），因此未设置的字段已经具有明确的含义。
```proto
// Only if "no priority" is meaningfully different from "priority 0":
optional int32 priority = 5;

// No optional needed — false and unset mean the same thing here:
bool cordoned = 6;
```

由于更新携带整个资源，因此服务器始终知道客户端希望资源是什么样子。 `optional` 保留用于资源本身具有三状态语义（设置为零、设置为非零、未设置）的情况。
---
## 6. 标准字段
*Follows [AIP-148](https://google.aip.dev/148) and [AIP-142](https://google.aip.dev/142). Diverges in that a shared message contains all standard fields.*

Substrate 中的所有资源都必须有一个 `ResourceMetadata metadata = 1` 字段来保存公共字段。
```proto
message ResourceMetadata {
  // atespace is the namespace the resource belongs to. Empty for global-scoped
  // resources. Caller-specified at creation and immutable thereafter.
  string atespace = 1;

  // name is the resource's name, unique within its atespace (or globally, for
  // global-scoped resources). Caller-specified at creation and immutable thereafter.
  string name = 2;

  // uid is a server-assigned, globally unique identifier for this resource.
  // Immutable throughout the lifecycle of the resource.
  string uid = 3;

  // version is increased on every mutation.
  int64 version = 4;

  // create_time is the time the resource was created.
  google.protobuf.Timestamp create_time = 5;

  // update_time is the time the resource was last updated by a user action.
  google.protobuf.Timestamp update_time = 6;

  // delete_time is the time the resource started its deletion.
  google.protobuf.Timestamp delete_time = 7;
}
```

### 6.1 `atespace`

- 型号：`string`。
- 资源所属的atespace（命名空间）。资源身份的一部分（请参阅第 #2 节）。
- 创建时调用者指定；此后不可改变。
- 必须是有效的资源名称（请参阅第 #2.2 节）。
- 对于 atespace 范围的资源必须为非空，对于全局范围的资源必须为空。
### 6.2 `name`
- 型号：`string`。
- 资源名称 — 对于 atespace 范围的资源，在其 `atespace` 内是唯一的，对于全局范围的资源，则在全局范围内是唯一的。
- 创建时调用者指定；此后不可改变。
- 必须是有效的资源名称（请参阅第 #2.2 节）。
- `(atespace, name)` 一起识别某个时间点的资源。 `uid`（请参阅第 #6.3 节）跨时间识别它，区分重用相同 `(atespace, name)` 的生命周期。
### 6.3 `uid`
- 型号：`string`。
- 服务器分配的 [UUID4](https://en.wikipedia.org/wiki/Universally_unique_identifier#Version_4_(random))。
- 对于资源 `name` 可能不可用的日志、事件和审计跟踪之间的关联非常有用。也有用
适用于需要进行簿记并跟踪与资源关联的状态的控制器。
- 更新请求时必需的，它保护写入的生命周期。请参阅第#7 节。
### 6.4 `version`
- 型号：`int64`。
- 每次突变都会增加；增量金额不属于合同的一部分。允许客户端进行乐观锁定
关于资源更新。还建立了给定资源的“快照”的总顺序。请参阅第#7 节。
- 更新请求时必需的，它保护写入所针对的修订。
### 6.5 `create_time`
- 型号：`google.protobuf.Timestamp`。
- 记录资源的创建时间。
- 创建时设置一次；从未更新过。
### 6.6 `update_time`
- 型号：`google.protobuf.Timestamp`。
- 记录用户操作（创建、更新或自定义变异方法）上次修改资源的时间。
- 更新每个突变。系统所做的内部状态更改（例如，分配工作人员的调度程序）**也可能**更新此字段，但不是必需的。
### 6.7 `delete_time`
- 型号：`google.protobuf.Timestamp`。
- 记录资源何时开始删除。
---
## 7. 资源新鲜度和乐观并发
*灵感来自 [AIP-154](https://google.aip.dev/154)。字段名称和类型有所不同。*
当两个客户端同时更新同一资源时，第二个写入可能会默默地覆盖第一个。新鲜度验证可以让客户端证明它正在按照它认为的状态运行，因此服务器可以拒绝过时的写入。
为此，Substrate 使用名为 **`version`** 且类型为 `int64` 的字段。 AIP-154 使用不透明的 `etag` 字符串；我们的分歧有一个具体原因：Substrate 维护一个内存中的工作缓存，防止使用数字 `>=` 比较在较新的缓存状态上应用过时的监视事件。不透明的字符串不能起到这个作用——排序保证是实现契约，因此字段类型应该反映它。
`version` 这个名称是有意为之的：它在每次写入时都会增加（如 Kubernetes 的 `resourceVersion`），并且是一个透明的、可比较的整数（如 Kubernetes 的 `generation`）。它在一个领域扮演着两种角色，因此 Kubernetes 的名字并不完全合适。
### 7.1 `version` 字段
`version` 是每个资源上的标准仅输出字段：
```proto
message ResourceMetadata {

  // ... other fields

  // version is increased on every mutation.
  int64 version = 4;
}
```

- 型号：`int64`。
- 仅输出：服务器设置它。在创建时分配并在每次突变时严格增加。增加的幅度**不是**合同的一部分，客户不得假设连续版本的差异恰好为 `1`。
- 单调递增。较高的值总是较新的。
- 更新每个突变 - 用户可见的更改和系统内部的更改（例如绑定工作程序的调度程序）。
### 7.2 使用 `version` 和 `uid` 保护写入
客户端通过回显它上次观察到的 `version` 和 `uid` 来防止突变发生意外状态。如果任一值不再匹配，服务器将拒绝该请求。
这两个守卫可以防范不同的事物，并且不能替代对方：
- **`version`** 防止*并发修改*。它在每次写入时都会发生变化，因此回显它会检测到其他人在其间写入（丢失更新问题）。 `version` 防护可以合法地拒绝其他有效的读取-修改-写入 - 这就是重点。
- **`uid`** 防止*跨生命周期的名称重用*。 `(atespace, name)`仅在某个时间点是唯一的； `uid` 在时间上是独一无二的。由于 `uid` 在生命周期内是不可变的，因此它永远不会在该生命周期内导致虚假拒绝 - 它仅在名称已被删除并重新创建为不同的资源时触发。这捕获了 `version` 单独无法实现的 ABA 情况：对于每个新的生命周期，`version` 在 `1` 处重新启动，因此陈旧写入的 `version` 可能恰好与*新*资源匹配。
**更新：两个防护都是必需的。** 它们在嵌入式资源的 `metadata` 中指定：
因为只有先前的读取才提供防护，所以**每次更新都是读取-修改-写入**：
```go
// 1. Read.
actor, err := client.GetActor(ctx, &GetActorRequest{
    Actor: &ObjectRef{Atespace: "my-space", Name: "my-actor"},
})

// 2. Modify the message you just read, in place (or clone it). 
// But, do not build a fresh Actor.
actor.WorkerSelector = &Selector{MatchLabels: map[string]string{"tier": "paid"}}

// 3. Write it back. actor.metadata already carries the required fields.
updated, err := client.UpdateActor(ctx, &UpdateActorRequest{
    Actor: actor,
})
```

- `version` 和 `uid` 是服务器管理的控制字段，而不是可变字段。客户端以警卫的身份回应它们，但它从不编辑它们。
- 两者都是**必需**：未设置 `version` (0) 或 `uid` ("") 的更新将被 `INVALID_ARGUMENT` 拒绝。没有盲目的名字更新。未读取资源的客户端无法更新资源；读过它的客户端已经持有这两个值。
- 要求仅针对更新。删除的守卫保持可选（如下），而创建分配两个字段而不是检查它们。
- 修改您读取的内容，而不是重建它：上面的步骤 2 改变服务器返回的消息，而不是组装新的 `Actor`。 
- 当服务器比客户端更新时，这一点很重要：重构的消息不携带客户端无法识别的字段，并且忽略不可变字段的更新会被拒绝，而不是默默地重写它。
- 不要通过 JSON 在读取和写入之间往返资源。 `protojson` 不能表示未知字段。编组会默默地丢弃它们。
- 不要在服务器端重试 `ABORTED` 更新。 `ABORTED` 表示其他人写了一些你没见过的东西。盲目重试会在无人审查的并发更改之上重新应用您的更改。相反，要让冲突浮出水面。
**删除：** 防护在 `DeleteOptions` 消息中指定，在每个 `Delete<Type>Request` 中重复使用。：
```proto
message DeleteActorRequest {
  ObjectRef     actor   = 1;
  DeleteOptions options = 2;
}

message DeleteOptions {
  int64  version = 1; // 0  = skip
  string uid     = 2; // "" = skip
}
```

**服务器行为（同样适用于 `version` 和 `uid`）：**
- 如果客户端提供的 `version` 或 `uid` 与服务器的当前值不匹配：返回 `ABORTED`。
- 更新时，如果客户端省略任一防护：返回 `INVALID_ARGUMENT`。请求格式错误，因此这是在读取资源之前决定的。
- 在删除时，如果客户端省略了防护：跳过该检查。
因此，更新永远不会让最后写入者获胜，而删除默认情况下仍然会这样做。
---
## 8. 资源状态：仅输出字段
每个资源都将顶层的**用户控制**字段与**服务器管理（仅输出）**字段分开。用户控制字段由调用者在 `Create` 和/或 `Update` 时间设置，并与 `metadata` 一起直接保留在资源消息上。
仅输出字段**必须**分组到名为 `status` 的单个嵌套消息字段中。
```proto
message Actor {
  // Common resource metadata: atespace, name, and other standard fields (see section #6).
  ResourceMetadata metadata = 1;

  // worker_selector is caller-specified: user-controlled, stays top-level.
  Selector worker_selector = 5;

  // Server-managed state. Absent from Create/Update request payloads.
  ActorStatus status = 7;
}

enum ActorState {
  ACTOR_STATE_UNSPECIFIED = 0;
  ACTOR_STATE_RUNNING = 1;
  ACTOR_STATE_SUSPENDED = 2;
  // ...
}

message ActorStatus {
  ActorState state = 1;

  // worker_assignment points at the worker currently hosting this Actor.
  WorkerAssignment worker_assignment = 2;

  // ... other server-managed fields
}
```

规则：
- 仅输出字段**不得** 显示为资源上的顶级字段。它们**必须**分组在 `{Resource}Status` 类型的单个 `status` 字段下。
- 没有仅输出字段的资源不需要 `status` 字段。
- `status` 内的字段遵循与任何其他字段相同的命名规则（第 5 节）。
- `ResourceMetadata`（第 6 节）不受此分割的约束。它将调用者指定的身份（`atespace`、`name`）与服务器管理的字段（`uid`、`version`、时间戳）混合在一起。
## 9. 联合类型
**联合**是一组仅设置了一个字段的字段。 Substrate 表示联合
作为一组同级字段，每个字段都标记为 `+k8s:unionMember`。
```proto
message Volume {
  // +k8s:required
  // +k8s:format=k8s-short-name
  string name = 1;

  // Exactly one of durable_dir / external / image must be set.
  //
  // +k8s:optional
  // +k8s:unionMember
  DurableDirVolumeSource durable_dir = 2;

  // +k8s:optional
  // +k8s:unionMember
  ExternalVolumeSource external = 7;

  // +k8s:optional
  // +k8s:unionMember
  ImageVolumeSource image = 4;
}
```

规则：
- 联合**不得**使用 protobuf 的 `oneof` 关键字。 `oneof` 不适用于声明性验证。
- 每个成员**必须**标记为 `+k8s:optional` 和 `+k8s:unionMember`。生成的验证强制只设置一个成员。
- 真正的原始成员**必须**使用 `optional` 关键字，以便在线上明确存在。 Protobuf 省略了零值原语，因此如果没有 `optional`，服务器无法区分设置为 `0`、`false` 或 `""` 的成员与未设置的成员。请谨慎使用，因为原始类型无法使用更多字段进行扩展。
- `map` 或 `repeated` 成员不采用 `optional` 关键字，也不需要任何关键字，但它也不存在：当它非空时，验证将其视为已设置。客户端无法通过发送空成员来选择这样的成员。如果“空”必须是一个有意义的选择，请将地图或列表包装在消息中，该消息确实存在。
- 联合**不得**携带鉴别器字段（`type` 或 `kind` 枚举命名设置的成员）。设置的成员是鉴别器。单独的鉴别器是第二个事实来源，它可能与有效负载相矛盾，并且它迫使每个客户端保持两者同步而没有任何好处。
---
## 10. 验证
所有 API 的所有字段都必须经过验证。 我们使用
[validation-gen](https://github.com/kubernetes/code-generator/tree/master/cmd/validation-gen) 为我们的 API 生成验证代码。 有关详细信息，请参阅[验证指南](api-validation.md)。
---
## 11. 注释
资源和方法带有原始选项，说明哪些消息是资源、它们如何嵌套以及每个 RPC 对哪个资源进行操作。
### 11.1 资源
每个资源消息**必须**携带 `(resource)` 选项：
```proto
message Actor {
  option (resource) = {
    scope : SCOPE_ATESPACE
    plural : "Actors"
  };

  // ... fields
}

message EgressPolicy {
  option (resource) = {
    parents : "Actor"
    singleton : true
    plural : "EgressPolicies"
  };

  // ... fields
}

message AccessPolicy {
  option (resource) = {
    parents : [ "Global", "Atespace" ]
    singleton : true
    plural : "AccessPolicies"
  };

  // ... fields
}
```

规则：
- `parents` 列出该资源是其子资源的资源类型（请参阅#2.4 节）：另一个资源的消息名称或 `Global`。顶级资源没有 `parents`。
- 对于单例来说，`singleton` 是 `true`（参见#2.5 节）。
- `scope` **必须** 设置在顶级资源上：`SCOPE_ATESPACE` 或 `SCOPE_GLOBAL`（请参阅第 #2.1 节）。子资源**不能**设置它，因为它具有其父资源的范围。
- `plural` **必须**在每个资源上设置，包括单例。 List 方法及其重复资源字段使用复数形式（请参阅第 #3 节）。
- 非资源消息，例如请求、状态消息或 `ObjectRef`，不携带 `(resource)` 选项。
- 当您添加、删除或重新设置资源父级时，也更新[资源模型](reference/resource-model.md)。
### 11.2 方法
`Control` 服务的每个 RPC **必须** 携带一个 `(method)` 选项来命名它所操作的资源，对于标准和自定义方法都是如此：
```proto
rpc GetActorEgressPolicy(GetActorEgressPolicyRequest) returns (EgressPolicy) {
  option (method).resource = "EgressPolicy";
}

rpc SuspendActor(SuspendActorRequest) returns (SuspendActorResponse) {
  option (method).resource = "Actor";
}
```

规则：
- `resource` 是资源的消息名称，并且该消息**必须**携带 `(resource)` 选项。
- 子资源的方法命名子资源，而不是其父资源：`EgressPolicy` 表示 `GetActorEgressPolicy`。
---
## 12. 敏感字段 (`debug_redact`)
*特定于基材。没有 AIP 涵盖这一点。*
持有秘密的字段**必须**带有标准的 protobuf `debug_redact` 选项。通过 Substrate 的共享日志处理程序进行日志记录的组件会屏蔽标记字段，因此可以记录请求和响应主体，而不会泄露其中的秘密。
```proto
message EnvVar {
  string name = 1;
  string value = 2 [ debug_redact = true ];
}
```

规则：
- 标记一个字段，其值授予对某些内容的访问权限，或者是用户提供的秘密材料：不记名令牌和 JWT (`MintActorJwtResponse.actor_jwt`)、密钥、密码、秘密字节以及用户提供的可能包含秘密的值 (`EnvVar.value`)。
- 不要标记对机密的引用，例如 `ate-secret://` URI (`CredentialHeader.credential_uri`)。它命名了这个秘密，但它本身并没有提供任何东西。不要标记标识符、名称或列表光标 (`page_token`)。
- 标记一个自行授予访问权限的 URL，例如签名 URL，即使它指向机密。
- 更喜欢在包含叶字段的消息上标记叶字段，以便消息的其余部分在日志中保持可读：日志行仍然显示设置了哪个环境变量，但不显示其值。仅当整个消息保密时才标记消息类型字段。
- 在添加字段的同一更改中添加标签。稍后添加的标签对已记录的行没有帮助。
[日志记录最佳实践](dev/best-practices/logging.md#logging-protos-that-hold-secrets) 中介绍了哪些进程使用共享日志处理程序，以及它的作用和不作用。
---
## 13. 文档注释
每个服务、方法、消息、字段、枚举和枚举值**必须**有一个领先的文档注释。注释是 API 参考：`apitool generate-docs` 将其渲染为参考页面，`protoc-gen-go` 将其复制到生成的 Go 代码中。
### 13.1 评论剖析
文档注释最多包含四个部分。摘要首先出现，指令最后出现。内部注释可以位于指令之前的任何部分之间，并且通常位于细节之后。
```proto
// worker_selector restricts which worker pools actors from this template may use.
//
// The scheduler evaluates the AND of this selector and the actor's own
// `worker_selector`. Changes take effect on the next ResumeActor call.
//
// (-- This is an internal comment, for API maintainers only. It is not
// rendered in the API reference. --)
//
// +k8s:optional
Selector worker_selector = 2;
```

1. **摘要**：第一段，一两句话说明元素是什么或做什么。它是独立的：读者在知道该元素的用途后就会停下来。每个元素的注释都以 1 开头，包括字段和枚举值。
2. **详细信息**：除摘要之外用户需要的任何其他段落，例如约束、默认值以及元素如何与其他元素交互。
3. **内部注释**：供 API 维护者而非 API 用户使用的文本，例如为什么选择绑定或 `TODO`，包含在 `(--` 和 `--)` 中，如 [AIP-192](https://google.aip.dev/192#internal-comments) 中所示。注释可以跨行，也可以位于指令之前的任何位置，包括段落之间。 API 文档中仅省略了注释。其后的文本仍被记录。
4. **指令**：最后是 `+k8s:` 验证指令（请参阅第 #10 节）和 `+ate:` 标签，例如 `+ate:preview`（请参阅 [预览门](dev/preview-gates.md)）。它们后面不能有任何内容：指令上的 `#` 注释保留在该指令的行上。
### 13.2 格式化
注释是 CommonMark，并且在 `.proto` 文件和生成的代码中也以纯文本形式读取，因此仅使用双向可读的部分：段落、代码跨度、强调、项目符号和编号列表、链接 (`[text](url)`) 以及用于多行示例的围栏代码块。请勿使用标题、表格、删除线、任务列表、图像或原始 HTML；表格等不会被渲染，原始 HTML 显示为文字文本。代码范围之外的任何标记形状都是原始 HTML，因此请将占位符（例如 `<name>`）与 URI 的其余部分、格式字符串或它所属的值一起放入代码范围中，如 `ate-secret://<provider-class>/<provider-name>/<provider-specific-tail>` 中那样。
在代码跨度中写入以下内容：字段名称和路径 (`metadata.atespace`)、枚举值 (`ACTOR_STATE_SUSPENDED`)、gRPC 状态代码 (`FAILED_PRECONDITION`) 和文字值 (`default`、`*.example.com`)。使用列表进行枚举，并强调而不是大写。消息和 RPC 名称保持简单的散文。