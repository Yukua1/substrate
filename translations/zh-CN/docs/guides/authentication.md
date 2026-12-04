---
title: "Authentication"
linkTitle: "Authentication"
weight: 3
description: >
  How clients authenticate to ate-api-server over SPIFFE mTLS or OIDC JWTs.
---
# ate-api 身份验证
每次调用`ate-api-server`都必须携带凭证，该凭证进行身份验证
变成主体 ID。 [授权](authorization.md) 然后决定什么
那个校长可以做。
- **客户端证书。** 客户端证书必须链接到
 `podidentity.podcert.ate.dev/identity` 信任捆绑，或 TLS 握手
 失败。主体是其第一个 URI SAN，即 SPIFFE ID。发送的不记名令牌
 旁边的它被忽略。
- **不记名 JWT。** 不发送证书的客户端需要一个
 `authorization: Bearer <JWT>` 标头，带有来自 a 的令牌
 [可信发行人](#configuring-jwt-providers)。本金是代币的
 `sub`。
- 没有证书和有效令牌的调用将获得 `Unauthenticated`。
对于不调用 `ate-api-server` 的流中的身份，例如参与者调用
其他服务请参见【身份概述】(../security/identity.md)。
## 使用哪个凭证
|来电者 |资质证书 |校长 |
|---|---|---|
| [一个人跑`kubectl ate`](#people-running-kubectl-ate) | `--token-file` 带有您自己的 ServiceAccount 或来自您的身份提供商的令牌 | `system:serviceaccount:<namespace>:<name>`，或代币的 `sub` |
| [Substrate 集群中的一个 pod](#pods-in-the-substrate-cluster) |预计的 S​​erviceAccount 令牌或 pod 证书 | `system:serviceaccount:<namespace>:<name>` 或 `spiffe://cluster.local/ns/<namespace>/sa/<name>` |
| [另一个集群中的 Pod](#pods-in-another-cluster) |来自该集群的预计 ServiceAccount 令牌 | `system:serviceaccount:<namespace>:<name>` |
| [CI 作业](#ci-jobs) | CI系统的OIDC代币 |代币的`sub` |
然后授予委托人一个角色
[访问策略](authorization.md#managing-access)。
## 运行 `kubectl ate` 的人
即使您通过了，`kubectl ate` 也需要 Substrate 集群的 kubeconfig
`--token-file`。它用它来：
- 列出 ClusterTrustBundles，以验证 `ate-api-server` 的服务证书；
- 没有 `--endpoint`，获取 `api` 服务，列出 pod 并进行端口转发
 `ate-system`；
- 没有 `--token-file`，为共享 `ate-client` 创建令牌
 ServiceAccount，警告它正在充当共享身份；
- 对于 `logs actor` 和 `top worker`，读取工作单元的日志和指标，以及
 对于`admin`，读取和写入它管理的Secrets。
非集群管理员的人需要前两个角色：
```sh
kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ate-api-client
  namespace: ate-system
rules:
- apiGroups: [""]
  resources: [services]
  resourceNames: [api]
  verbs: [get]
- apiGroups: [""]
  resources: [pods]
  verbs: [list]
- apiGroups: [""]
  resources: [pods/portforward]
  verbs: [get, create]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: ate-api-client
rules:
- apiGroups: [certificates.k8s.io]
  resources: [clustertrustbundles]
  verbs: [list]
EOF
kubectl -n ate-system create rolebinding alice-ate-api-client --role=ate-api-client --user=alice@example.com
kubectl create clusterrolebinding alice-ate-api-client --clusterrole=ate-api-client --user=alice@example.com
```

`--user` 是该人的 Kubernetes 用户名，在 GKE 上是他们的 Google
帐户电子邮件。
RBAC只能通过Pod名称限制端口转发，`ate-api-server`的Pod
每次推出时名称都会发生变化，因此实际上赠款涵盖了每个 Pod
`ate-system` 中的端口。 NetworkPolicy 不会过滤它。它到达的端口
仅侦听环回，包括路由器的 `/statusz`，其中列出了最近的
向每个 atespace 发出请求，以及未经身份验证的 Envoy 管理 API
路由器和出口网关，可以耗尽或阻止它们。仅授予
您信任的 Substrate 操作人员。
没有`--token-file`，每个人都是同一个主体，`ate-setup`使得
默认情况下它是引导程序所有者（请参阅中的警告
[授权.md](authorization.md))。这适合只有您使用的集群。上一个
共享集群，通过两种方式之一为每个人提供自己的身份
下面。
`kubectl ate` 在每次调用时重读 `--token-file` 但从不刷新它，所以
过期时获取新令牌。使用 `--token-file=-` 时，它会读取一次令牌
来自标准输入。
### 您自己的服务帐户
在为每个人预留的命名空间中创建每个人的 ServiceAccount，例如
`ate-users`，让每个人只为自己创建代币
服务帐号：
```sh
kubectl create namespace ate-users
kubectl -n ate-users create serviceaccount alice
kubectl -n ate-users create role alice-token --verb=create --resource=serviceaccounts/token --resource-name=alice
kubectl -n ate-users create rolebinding alice-token --role=alice-token --user=alice@example.com
```

然后爱丽丝铸造一个令牌并传递它：
```sh
kubectl create token -n ate-users alice --audience api.ate-system.svc > alice.token
kubectl ate --token-file alice.token get actors -a team-a
```

本金是`system:serviceaccount:ate-users:alice`。观众必须是
`kubernetes` 提供商列表之一；配置 `ate-setup` 写入列表
`api.ate-system.svc`。
RBAC 授予只会累加，因此这些角色不会阻止其他人充当
爱丽丝。任何可以在 `ate-users` 中创建 Pod 或代币的人都可以，并且
内置 `edit` 和 `admin` 角色允许两者。 `ate-system` 中的相同权利
获取 `ate-client` 代币。在 GKE 上，如果 IAM 或 RBAC 允许调用
允许，并且 IAM 拨款涵盖每个命名空间：Kubernetes Engine Developer
可以为任何ServiceAccount创建令牌，基本编辑者角色可以创建
任何地方都有豆荚。
在 IAM 中仅向这些人提供 Kubernetes Engine Cluster Viewer，并授予
通过 RBAC 休息。
`ate-api-server` 无需询问即可检查令牌的签名和过期时间
Kubernetes 其 ServiceAccount 是否仍然存在。删除爱丽丝的
ServiceAccount 不会撤销她已经持有的令牌：它们会一直工作，直到它们失效为止。
过期，加上五分钟的时钟偏差余量。想要立刻切断她的联系，
将她从访问策略中删除。
### 来自您的身份提供商的令牌
如果您的身份提供商颁发 OIDC ID 令牌，
[将其添加为 JWT 提供程序](#configuring-jwt-providers) 并传递其令牌。
通过该部分的 Google 提供商：
```sh
gcloud auth print-identity-token | kubectl ate --token-file=- get actors -a team-a
```

本金是代币的`sub`。对于 Google，这是数字帐户 ID，
不是电子邮件； [引导程序所有者](authorization.md#bootstrap-owners) 显示了如何
找到它。任何 Google 帐户都可以获得 Cloud SDK 客户端 ID 的令牌，
因此该提供商会对每个 Google 帐户和访问策略进行身份验证
决定每个人可以做什么。您发送这些令牌之一的任何服务都可以
在这里重播它直到它过期，所以更喜欢为以下内容颁发令牌的提供商
你自己的观众。
## Substrate 集群中的 Pod
除了 Substrate 自己的组件之外，安装的 NetworkPolicy 也承认
仅从标记为的命名空间中的 pod 到 `ate-api-server` 的连接
`ate.dev/api-access=true`，而不是来自工作单元。给客户贴上标签
命名空间：
```sh
kubectl label namespace <namespace> ate.dev/api-access=true
```

然后拨打 `api.ate-system.svc:443` 并验证服务证书
`servicedns.podcert.ate.dev/identity` 信任包，带有服务器名称
`api.ate-system.svc`。该服务是无头的，因此 DNS 每返回一个地址
复制品；使用循环负载平衡在它们之间分散调用。去
客户端可以在 `api/ateapi/v1` 中使用生成的存根。
使用 ServiceAccount 令牌或 pod 证书进行身份验证。库贝莱特
更新所有这些文件，因此从卷中读取它们而不是缓存
他们：
```yaml
spec:
  serviceAccountName: my-app
  containers:
  - name: app
    volumeMounts:
    - {name: ate-api, mountPath: /var/run/ate, readOnly: true}
  volumes:
  - name: ate-api
    projected:
      sources:
      - clusterTrustBundle:
          signerName: servicedns.podcert.ate.dev/identity
          labelSelector:
            matchLabels:
              podcert.ate.dev/canarying: live
          path: ca.crt
      # Either a ServiceAccount token, sent as a bearer token:
      - serviceAccountToken:
          audience: api.ate-system.svc
          path: token
      # or a pod certificate, presented as the TLS client certificate:
      # - podCertificate:
      #     signerName: podidentity.podcert.ate.dev/identity
      #     keyType: ECDSAP256
      #     credentialBundlePath: credential-bundle.pem
```

- **ServiceAccount 令牌。** 主体是
 `system:serviceaccount:<namespace>:<name>`。配置`ate-setup`写入
 已经信任集群的发行者和受众。使用`kubectl ate`
 来自吊舱：
  
```sh
  kubectl ate --endpoint=api.ate-system.svc:443 --token-file=/var/run/ate/token get actors -a <atespace>
  
```

它仍然通过 Kubernetes API 读取信任包，默认情况下
 RBAC 让每个 ServiceAccount 都可以这样做。
- **Pod 证书。** 主体是
 `spiffe://cluster.local/ns/<namespace>/sa/<name>`。凭证包是
 一个 PEM 文件保存私钥，后跟证书链；
 在每次 TLS 握手时重新读取它。 `kubectl ate` 无法呈现客户
 证书。
## 另一个集群中的 Pod
另一个集群中的 Pod 从自己的集群发送 ServiceAccount 令牌。
该集群的 pod 证书不受信任，并且没有该证书的副本
Substrate 集群的 `servicedns.podcert.ate.dev/identity` 信任包，因此
Pod 的预计卷包含令牌和服务 CA 的副本
步骤3：
```yaml
  volumes:
  - name: ate-api
    projected:
      sources:
      - configMap:
          name: ate-api-ca
      - serviceAccountToken:
          audience: api.ate-system.svc
          path: token
```

1. **仅信任您将其管理员视为所有者的集群。**
 委托人不命名集群（[委托人不符合
 发行人](authorization.md#known-limitations))。任何可以获得代币的人
 对于另一个簇中的 `<namespace>/<name>` 充当
 `system:serviceaccount:<namespace>:<name>`在这里，不管是不是
 ServiceAccount 存在于此处。其中包括 `ate-system:ate-client`，
 默认[引导所有者](authorization.md#bootstrap-owners)，所以替换它
 首先，并将调用者作为 ServiceAccount 运行，而其他人都没有
 集群可以获得令牌。
2. **信任其他集群的颁发者。** 添加
 [JWT 提供商](#configuring-jwt-providers)，其 `audiences` 包括
 pod 请求的观众。作为另一个集群的集群管理员，运行
 `kubectl --context <other-cluster> get --raw /.well-known/openid-configuration | jq -r .issuer`
 打印其发行人；在 GKE 上是
 `https://container.googleapis.com/v1/projects/<project>/locations/<location>/clusters/<cluster>`。 
`ate-api-server` 获取发行者的发现文档和密钥
 HTTPS，因此必须可以从 Substrate 集群访问它们。 GKE 服务
 他们公开。
3. **访问并验证 `ate-api-server`。** 安装不会公开它
 在其集群外部，其 NetworkPolicy 只允许集群内的对等点
 [如上所述](#pods-in-the-substrate-cluster)。揭露并承认
 流量由您决定； [威胁模型](../security/threat-model.md) (T-09) 说
 不要将其直接暴露到互联网上。其服务证书名称
 仅集群内服务名称，例如 `api.ate-system.svc`，因此将其用作
 无论您拨打的地址是什么，TLS 服务器名称都是如此。将服务 CA 复制到
 其他集群，CA轮换时再次复制：
   
```sh
   kubectl --context <substrate-cluster> get clustertrustbundles -l podcert.ate.dev/canarying=live -o json \
     | jq -r '.items[] | select(.spec.signerName == "servicedns.podcert.ate.dev/identity") | .spec.trustBundle' \
     > ca.crt
   kubectl --context <other-cluster> -n <namespace> create configmap ate-api-ca --from-file=ca.crt \
     --dry-run=client -o yaml | kubectl --context <other-cluster> apply -f -
   
```

`kubectl ate` 仅适用于 Substrate 集群的 kubeconfig，
它需要读取信任包，并且对于 `logs actor` 和
`top worker`，worker pod 的日志和指标。
## CI 职位
信任 CI 系统的 OIDC 发行者并发送其令牌。 GitHub 上的任何工作流程
可以为任何受众请求 GitHub Actions 令牌，因此该提供商
对 GitHub 上的每个工作流程进行身份验证，访问策略决定哪些工作流程
他们可以做任何事。使用此安装特有的受众，以便令牌
因为它无法在信任 GitHub 的另一个安装中重播：
```yaml
- name: github-actions
  issuer: https://token.actions.githubusercontent.com
  audiences:
  - ate-api.prod.example.com
```

并在作业中请求令牌：
```yaml
permissions:
  contents: read
  id-token: write
steps:
- run: |
    curl -sSf -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
      "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=ate-api.prod.example.com" \
      | jq -r .value > "$RUNNER_TEMP/ate.token"
    kubectl ate --token-file "$RUNNER_TEMP/ate.token" get actors -a ci
```

The principal is the token's `sub`. Grant only a `sub` that names the
repository by ID and either a protected branch or an environment that only
protected branches can deploy to, such as
`repo:my-org@123456/my-repo@456789:ref:refs/heads/main`. Repositories created
before July 15, 2026 use names instead of IDs until they opt in or are renamed
or transferred, and a name can pass to a new owner. Don't grant a `sub` ending
in `:pull_request`, which every pull request job without an environment
shares. GitHub's
[OIDC reference](https://docs.github.com/en/actions/reference/security/oidc)
lists the forms; decode a token before granting it.

该作业还需要 Substrate 集群的 kubeconfig。在 GKE 上，获取一个
`google-github-actions/auth` 和 `google-github-actions/get-gke-credentials`
使用服务帐户。至于[上面](#your-own-serviceaccount)的人，给
它只是 IAM 中的 Kubernetes Engine Cluster Viewer，并绑定 `ate-api-client`
[上图](#people-running-kubectl-ate) 的角色；它的`--user`就是服务
帐户的电子邮件。
## Configuring JWT providers

`ate-api-server` reads the issuers it trusts from the file passed to
`--authentication-config`, which the install mounts from the
`ate-api-authentication` ConfigMap:

```yaml
jwtProviders:
- name: kubernetes
  issuer: https://kubernetes.default.svc.cluster.local
  audiences:
  - api.ate-system.svc
  certificateAuthorityFile: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
  discoveryTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
- name: google
  issuer: https://accounts.google.com
  audiences:
  - 32555940559.apps.googleusercontent.com
```

- Provider names and issuers must be unique. `issuer` must be an HTTPS URL and
  `audiences` must be non-empty.
- `ate-api-server` checks a token with the provider whose `issuer` equals its
  `iss`. The signature must verify against keys from the issuer's OpenID
  discovery document, and `aud` must contain one of the provider's audiences.
- `certificateAuthorityFile` and `discoveryTokenFile` are for an in-cluster
  issuer such as `https://kubernetes.default.svc`, and `ate-setup` sets them
  for one. `certificateAuthorityFile` replaces the system roots for that
  provider. `discoveryTokenFile` requires it, and sends the token in that file
  to the issuer and to any `/openid/v1/jwks` URL. The example points it at
  `ate-api-server`'s own ServiceAccount token, so set it only for the
  Substrate cluster's own issuer. `ate-api-server` re-reads both files when
  they change.
- The Google values are what the Google Cloud CLI issues today: issuer
  `https://accounts.google.com`, and the Cloud SDK's shared client ID as the
  audience. They are examples, not built-in defaults; check the claims your
  identity provider issues.

主体 ID 不记录哪个提供商颁发了令牌，因此仅记录
配置您信任的提供商不要颁发 `sub` 是另一个的令牌
校长的身份证。
`ate-setup` 在第一次安装时使用一个提供程序创建 ConfigMap，
`kubernetes`，用于集群的 ServiceAccount 颁发者和受众
`api.ate-system.svc`。以后的运行不要管它，这样您添加的提供者就可以生存
他们。如果检测到错误的发行者，设置 `ateapi.expectedJWTIssuer`，运行
`ate-setup create api-authentication-config`，重写文件并
删除您添加的所有提供程序，然后按如下方式重新启动 `ate-api-server`。
To add a provider, edit the ConfigMap and restart `ate-api-server`, which reads
it only at startup:

```sh
kubectl -n ate-system get configmap ate-api-authentication \
  -o jsonpath='{.data.authentication\.yaml}' > authentication.yaml
# Add the provider to authentication.yaml, then:
kubectl -n ate-system create configmap ate-api-authentication \
  --from-file=authentication.yaml \
  --dry-run=client -o yaml | kubectl replace -f -
kubectl -n ate-system rollout restart deployment/ate-api-server
kubectl -n ate-system rollout status deployment/ate-api-server
```

如果部署未完成，新的 pod（在
`kubectl -n ate-system get pods -l app=ate-api-server`）记录出了什么问题
配置。及时修复 ConfigMap：旧 pod 也会挂载它并读取
如果重新启动则文件损坏。
`ate-api-server` 缓存签名密钥并定期刷新它们，当
令牌命名未知的密钥 ID。
## Not yet supported

- **正在登录。** `kubectl ate` 无法运行命令来获取或刷新
 令牌；人们自己获得代币。
- **`kubectl ate` 无需 Kubernetes 访问** Substrate 集群，或者，
 来自集群外部，在 `ate-system` 中没有端口转发权。
- **从集群外部访问 `ate-api-server`。** 安装不会
 暴露它。
- **安装时的 JWT 提供程序。** `ate-setup` 仅配置集群的
 自己的 ServiceAccount 发行者；之后将其他内容添加到 ConfigMap 中。