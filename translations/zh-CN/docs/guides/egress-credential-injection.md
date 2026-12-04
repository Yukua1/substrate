---
title: "Egress Credential Injection"
linkTitle: "Egress Credential Injection"
weight: 10
description: >
  Put secrets into an actor's outbound HTTPS requests without the actor ever holding them.
---
# 出口凭证注入
出口凭证注入将秘密放入参与者的出站 HTTP 中，并
HTTPS 请求无需参与者持有。它适用于请求
出口网关可以读取： 参与者的 `http` 规则的明文 HTTP
`EgressPolicy` 允许，`https` 规则允许 HTTPS。 `https` 规则
让网关终止参与者列出的名称的 TLS，并且
重新发起它（请参阅 [egress-trust-bundle.md](egress-trust-bundle.md)）。
当规则带有 `replaceHeaders` 效果和参与者的请求时
包括它命名的标头，网关解析引用的凭据
来自 **凭证提供者** 并用它替换标头的值（对于
例如 `Authorization: Bearer <token>`) 在请求离开之前
集群。
演员从不保守秘密。它发送带有占位符的标头
值，网关会丢弃该值，因此无法读取、快照或渗漏
秘密，也不选择离开集群的值。
网关还可以注入 **actor JWT** 来代替存储的秘密：
ateapi 为发出请求的参与者铸造的令牌，该令牌是上游
信任 Substrate 的发行人可以验证。请参阅 [Actor JWT](#actor-jwts)。

## 当你需要这个的时候
参与者调用需要不记名令牌或 API 密钥的 API，并且这些秘密必须
远离参与者的文件系统、环境和快照。其他API
需要知道哪个参与者正在呼叫并接受这样的签名令牌；
对于这些，注入一个 actor JWT。
`http` 允许的 HTTP 和 HTTPS 请求支持注入
具有凭证替换效果的 `https` 规则。对于 HTTPS，参与者必须
信任网关 CA — 请参阅 [egress-trust-bundle.md](egress-trust-bundle.md)。
## 它是如何工作的
```mermaid
flowchart LR
    actor["Actor"]
    gateway["Egress gateway<br/>applies the EgressPolicy"]
    provider["Credential provider"]
    store[("Secret store")]
    ateapi["ateapi"]
    upstream["Upstream API"]

    actor -->|"HTTPS request,<br/>placeholder header"| gateway
    gateway -->|"credentialUri:<br/>fetch credential<br/>for this actor"| provider
    provider -->|"authorize, then read"| store
    gateway -->|"actorJwt:<br/>mint a JWT<br/>for this actor"| ateapi
    gateway -->|"request with<br/>the credential"| upstream
```

1. 参与者发出 HTTPS 请求，发送带有策略名称的标头
 占位符值。对于 `https` 规则列出的名称，网关
 终止参与者的 TLS——参与者通过一个信任网关 CA
 预计的信任包 - 并根据
 演员的`EgressPolicy`。
2. 如果判定规则为`replaceHeaders`，并且请求携带以下之一
 这些标头，网关向凭证提供者询问凭证
 该标题名称。
3. 提供者决定该参与者是否可以拥有该凭证，并读取它
 从它的秘密商店中取出，并将其归还。提供商是**唯一**
 路径中有权访问秘密存储的组件——网关永远不会
 休息时读取秘密。
4. 网关用凭证替换占位符并发送
 通过新的 TLS 连接向源发出请求。
对于参与者 JWT，步骤 2 和 3 转到 ateapi 而不是凭证提供程序：
网关要求 ateapi 为参与者铸造一个令牌，或者重用它铸造的一个令牌
早些时候。
参考 k8s 秘密提供者 `cmd/credential-provider/kubernetes-secrets` 解析
Kubernetes Secrets 是一个[对于集群管理员](#for-cluster-admins)
部署。
## 政策
注入是在 `http` 或 `https` 规则的 `effects` 中声明的。该政策允许
HTTPS 到端口 443 上的 `api.example.com`（默认），并替换参与者的
带有凭证的 `Authorization` 标头：
```yaml
rules:
- https:
    hostnames: ["api.example.com"]
    effects:
      replaceHeaders:
      - header: Authorization
        prefix: "Bearer "
        credentialUri: ate-secret://k8s.io/default/ns1/example-api/token
```

然后，参与者发送带有任何占位符值的标头：
```bash
curl -H 'Authorization: placeholder' https://api.example.com/v1/items
```

此 URI 命名在 [Enable it](#enable-it) 下部署的示例 Secret。的
install 的命名空间策略不会授予任何内容，因此参与者会收到 403 直到
集群管理员授予其 atespace 对 `ns1` 命名空间的访问权限。
* `header` 命名要替换的请求标头。
* `prefix` 逐字添加到凭证前面 — 包括分隔符，
 例如`"Bearer "` 带有尾随空格。
* `credentialUri` 命名凭证；请参阅[凭据 URI](#credential-uris)。
### 凭证 URI
凭证 URI 的形式如下
`ate-secret://<provider-class>/<provider-specific-tail>`。的
主机命名解析它的提供者，提供者解释
路径。该 API 要求主机是 DNS-1123 子域以及路径
至少有两个非空段。它拒绝端口、用户信息、查询、片段、
百分比编码或尾部斜杠。提供者拒绝的 URI 拒绝
请求 403。
* **Kubernetes Secrets**（提供程序类 `k8s.io`）- 请参阅
 [参考提供者](#the-reference-provider)。
* **Google Cloud Secret Manager**（提供商类
 `secretmanager.googleapis.com`) — 参见其
 [自述文件](https://github.com/agent-substrate-plugins/credprovider-gcp-secret-manager#credential-uris)。
### 演员 JWT
条目可以设置 `actorJwt` 来代替 `credentialUri`。然后网关将
前缀和为参与者创建的 ateapi 的 JWT 放入标头中。否
涉及凭证提供程序，因此这适用于安装了
`--credential-provider='{"enabled":false}'`。
```yaml
rules:
- https:
    hostnames: ["api.example.com"]
    effects:
      replaceHeaders:
      - header: Authorization
        prefix: "Bearer "
        actorJwt:
          audiences: ["https://api.example.com"]
          expirationSeconds: 900
```

* `audiences` 成为代币的 `aud` 声明：1 到 16 个不同的值，每个值
 最多 512 个字符。使用上游检查受众的值
 反对。
* `expirationSeconds` 是令牌的生命周期，从 300 到 3600 秒，其中
 无默认值。
* 条目恰好设置 `credentialUri` 和 `actorJwt` 之一。
代币的 `sub` 是 `actor/<atespace>/<actor-name>`，其 `iss` 是
发行者安装提供了 ateapi (`ACTOR_JWT_ISSUER`)。还提到了演员的名字
atespace、名称和 UID。 ateapi 使用安装的 actor JWT 签名对其进行签名
键，`kubectl ate admin` 旋转该键（参见
[kubectl-ate 自述文件](../reference/kubectl-ate.md))。
网关为相同的参与者、受众和生命周期重复使用令牌，直到
其生命周期还剩三分之一，因此上游总是获得一个带有 at 的令牌
至少剩余时间：上述 900 秒生命周期为 300 秒。
需要相同代币的并发请求共享 1 个铸币。
## 网关的作用
|情况|结果|
|---|---|
|请求由 `http` 或 `https` 规则决定，携带标头、配置的提供程序、解析凭据 |标头值替换为凭证；请求重新发起上游 |
|由 `http` 或 `https` 规则决定的请求，不携带标头 |转发不变；未获取任何凭证 |
|请求由 `http` 或 `https` 规则决定，携带标头，未配置提供程序 (`--credential-provider='{"enabled":false}'`) | **500** (Envoy) 或 **403** (agentgateway)，失败关闭 |
|秘密缺失，或命名空间未获得 atespace 的授权 | **403**，失败关闭 |
|提供者无法访问或超时 | **503**，关闭失败但可重试 |
|提供程序返回一个空凭据，或包含控制字符 | **503**，失败关闭 |
| URI 命名此网关不服务的提供者类；不可用的标头名称；无法解析的 URI | **500** (Envoy) 或 **403** (agentgateway)，失败关闭 |
|由 `http` 或 `https` 规则决定的请求，携带 `actorJwt` 条目的标头，铸造成功 |标头值替换为前缀和参与者的 JWT，无论有或没有提供者 |
| `actorJwt`入门，演员不复存在| **403**，失败关闭 |
| `actorJwt` 入口，ateapi 无法访问或超时 | **503**，关闭失败但可重试 |
| `actorJwt`入门，任何其他铸币失败| **500** (Envoy) 或 **403** (agentgateway)，失败关闭 |
不携带标头的请求会跳过注入。在 HTTP 或 HTTPS 上
携带该凭证的请求，任何未能出示凭证的情况，包括
没有提供者，拒绝请求而不是在没有提供者的情况下将其发出
凭证。
## 对于集群管理员
### 启用它
**1.网关。** 当出口网关被选中时，选择提供商
使用 `deploy ate-system` 或 `deploy atenet` 部署，用于 Envoy
或代理网关数据平面。需要选择：安装需要
`{"enabled":false}` 没有注射说明如此。
```bash
go run ./cmd/ate-setup deploy atenet --credential-provider='{"name":"k8s.io"}'
```

`--credential-provider`（或 `ATE_CREDENTIAL_PROVIDER`，当标志为
不存在）是具有这些键的 JSON 对象，或此类对象的 JSON 数组
选择多个提供商；任何其他键都是错误的：
|关键|价值|
|---|---|
| `enabled` |默认为 `true`。 `false` 关闭注入，然后不允许使用其他按键。数组条目不能是 `false` |
| `name` |必需的，除非 `enabled` 是 `false`。 DNS 名称：捆绑的 Kubernetes Secrets 提供程序的 `k8s.io`，或您部署的提供程序的名称，它是其服务的 `ate-secret://` URI 的主机，例如`vault.example.com` 适用于 `ate-secret://vault.example.com/...`。数组中的名称必须不同。命名未配置提供程序的策略 URI 失败关闭 |
| `address` |网关拨打提供商的 `host:port`。对于您部署的提供商来说是必需的；对于 `k8s.io` 是可选的，默认为捆绑提供商的服务 `k8s-credential-provider.ate-system.svc:50051` |
例如：
```bash
--credential-provider='{"name":"k8s.io"}'
--credential-provider='{"enabled":false}'
--credential-provider='{"name":"vault.example.com","address":"vault-provider.ate-system.svc:50051"}'
--credential-provider='[{"name":"k8s.io"},{"name":"vault.example.com","address":"vault-provider.ate-system.svc:50051"}]'
```

**2.提供程序。** 通过提供程序中的 `k8s.io`，安装将部署 Kubernetes Secrets
提供者本身，来自 `manifests/egress-credential-injection/`，并等待
它位于网关旁边。安装适用：
* 提供商的 ServiceAccount、其 Deployment 及其 Service
 `ate-system`；
* ClusterRole 和 ClusterRoleBinding 让它读取每个中的 Secret
 命名空间；
* `k8s-credential-provider-namespace-policy` ConfigMap，仅当它是
 缺席（见下文）；和
* 仅允许出口网关的 Pod 的 NetworkPolicy
 (`app: atenet-egress`)，位于提供商的 gRPC 端口上。每个其他连接
 到提供者 Pod 的信息被删除。 NetworkPolicy仅对以下设备生效
 其网络插件强制执行 NetworkPolicy 的集群。在其他地方，提供商的
 检查网关的客户端证书是唯一的限制。
选择不带 `k8s.io`（包括 `{"enabled":false}`）的选项会删除捆绑的
早期安装留下的提供程序，包括 NetworkPolicy。提供者
你自己的就是你自己部署的，直到有东西服务于配置的地址
每个匹配的注入规则都失败并以 503 关闭。
提供者强制执行 atespace→namespace 授权策略，
`ate-system` 中的 `k8s-credential-provider-namespace-policy` ConfigMap。安装会创建
它是空的，仅当它不存在时才授予任何内容，因此重新部署会保留
编辑。授予每个 atespace 可以解析其 Secret 的命名空间：
```bash
kubectl -n ate-system edit configmap k8s-credential-provider-namespace-policy
```

```yaml
  namespace-policy.yaml: |
    policies:
    - atespace: team-a
      allowedNamespaces:
      - ns1
```

提供程序在启动时加载一次策略并且尚未重新加载它，
所以编辑后，重新启动提供程序：
```bash
kubectl -n ate-system rollout restart deployment/k8s-credential-provider
```

对于第一次冒烟测试，请如上所述授予演员的 atespace `ns1` 并应用
示例策略中的 URI 解析为的示例密钥：
```bash
kubectl apply -f manifests/egress-credential-injection/sample-secret.yaml
```

**3.演员。** 演员现在可以将 `replaceHeaders` 效果添加到他们的
`http` 或 `https` 规则，如[策略](#the-policy) 中所述。安
具有 `https` 规则的参与者还需要预计的出口信任包来执行
完全通过网关进行 TLS（请参阅
[egress-trust-bundle.md](egress-trust-bundle.md))。 Actor JWT 条目不需要
提供者； ateapi 使用每次安装创建的密钥对它们进行签名。
### 核实
确认提供商已准备就绪并且其 NetworkPolicy 已到位：
```bash
kubectl -n ate-system rollout status deployment/k8s-credential-provider
kubectl -n ate-system get networkpolicy k8s-credential-provider
```

然后为参与者提供 `httpbin.org` 的 `https` 规则来替换标头，
让它请求 `https://httpbin.org/headers` 并将该标头设置为
占位符，并在回显响应中查找凭证。
在 Envoy 数据平面上，网关的 `ext-proc` 容器记录请求的原因
被拒绝：
```bash
kubectl -n ate-system logs deployment/atenet-egress -c ext-proc | grep 'egress denied'
```

### 操作注意事项
**（重新）部署提供程序后立即出现短暂的 503。** 网关会保留
与提供商的长期 gRPC 通道。如果提供商的服务被删除
并重新创建后，该通道最多可以处于连接退避状态
重新解决前几分钟；注入失败，以 503 关闭（故意
可重试）直到重新连接。
**参与者 JWT 遵循参与者的名字。** 网关按参与者缓存令牌
名字。被删除并以相同名称重新创建的 Actor 可以获得其
前任的令牌，直到该令牌的刷新点，最多其三分之二
生命周期，并且该令牌的 UID 声明命名了旧参与者。
**参考提供者缓存 Secret。** 它重用它读取的每个 Secret
`--secret-cache-ttl`（默认为 10 秒；0 禁用缓存）。旋转值，
标签更改或删除的 Secret 可能需要很长时间才能生效。的
每次获取时都会检查命名空间策略。
**参考提供者的 RBAC 范围。** 示例部署授予读取
在集群范围内的 Secrets 上，因此策略可以命名任何命名空间；一个生产
部署应将其范围限定为允许提供者使用的命名空间
发球（参见 `k8s-credential-provider.yaml` 中的注释）。
## 对于凭证提供者开发人员
### 插件 API
提供者是一个插件：任何实现的 gRPC 服务
`CredentialProvider.FetchSecret` (`api/credprovider/v1/credprovider.proto`)
可以回注。自带 — 阅读 HashiCorp Vault、Google Secret
Manager，或任何其他秘密存储 - 在您自己的提供商下实施 API
类（URI 主机，例如 `ate-secret://vault.example.com/...`），然后有一个
集群管理员将网关指向它
`--credential-provider='{"name":"vault.example.com","address":"<host>:<port>"}'`。
一个网关可以面对多个提供者，每个类别一个。它将每个 URI 发送到
提供者其主机名和策略 URI 命名未配置的类会失败
关闭而不是被发送给错误的提供商。
网关仅读取 URI 主机，以选择 URI 目标的提供者。的
提供者在以下规则内解释路径
[凭据 URI](#credential-uris)。
[credprovider-gcp-secret-manager](https://github.com/agent-substrate-plugins/credprovider-gcp-secret-manager) 就是 Google Cloud Secret Manager 的此类提供商。
**信任模型。** 网关使用自己的 pod 通过 mTLS 拨打提供商的电话
身份，`spiffe://cluster.local/ns/ate-system/sa/atenet-egress`，以及每一个
`FetchSecretRequest` 携带网关验证的参与者的 SPIFFE ID。
提供商应该：
* 仅接受提供网关身份的呼叫者 - 参考
 提供程序需要链接到 pod-identity 信任的客户端证书
 在每个连接上捆绑并固定 URI SAN；和
* 对所断言的参与者 SPIFFE ID 强制执行参与者范围的授权 —
 网关证明*哪个*参与者正在询问，但是该参与者可以解决的是
 提供商的决定。
**状态代码。** 网关将 `FetchSecret` 故障映射到参与者的
请求：`NotFound` 和 `PermissionDenied` 拒绝 403（重试无法
成功）； `Unavailable` 和 `DeadlineExceeded` 无法通过可重试关闭
503;任何其他代码都会拒绝 403。
### 参考提供者
`cmd/credential-provider/kubernetes-secrets` 是一个启动的工作示例
从。它解析 `k8s.io` 类的 URI，
`ate-secret://k8s.io/default/<namespace>/<secret>/<key>`，到 Kubernetes Secret
值，并强制执行 **默认拒绝 atespace→命名空间策略**，从
`k8s-credential-provider-namespace-policy` ConfigMap：演员的空间
只能解析显式授予它的命名空间中的 Secret。
## 另请参阅
* [egress-trust-bundle.md](egress-trust-bundle.md) — 参与者方信任
 HTTPS 注入所需的投影。
* `demos/egress/README.md` — 如何通过隧道出口、参与者身份和策略
 授权配合在一起。
* `api/credprovider/v1/credprovider.proto` — 提供商插件 API 和
 它的信任模型。
* `cmd/credential-provider/kubernetes-secrets` — 参考提供者。
* `internal/e2e/suites/egresscredinject` — e2e 套件，针对
 安装有 `--credential-provider='{"name":"k8s.io"}'` 的集群。