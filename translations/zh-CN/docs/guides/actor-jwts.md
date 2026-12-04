---
title: "Actor JWTs"
linkTitle: "Actor JWTs"
weight: 16
description: >
  What an actor JWT contains and how a relying party verifies it.
---
# 演员 JWT
ate-api-server 生成用于识别参与者的短期 JWT，以及
ate-idp-server 发布验证它们的密钥。依赖方，例如
云提供商的令牌交换或参与者调用的服务信任令牌
通过对照发行者的 OpenID Connect 发现文档进行检查。这个
页面描述了令牌包含的内容以及依赖方如何验证它。
令牌来自 `Control.MintActorJwt` RPC。出口网关调用它
将参与者 JWT 附加到参与者的出站请求。
## 验证令牌
依赖方配置有其信任的颁发者 URL 和受众
它期望。验证令牌：
1. 检查 `iss` 声明是否等于受信任的发行者。
2. 通过 TLS 获取 `<issuer>/.well-known/openid-configuration`，验证
 服务器的证书，并检查其 `issuer` 是否等于相同的值。 
请参阅[联系发行人](#reaching-the-issuer)了解如何信任发行人
 证书。
3. 使用相同的证书检查通过 TLS 获取文档的 `jwks_uri`，
 并获取 `kid` 与令牌头匹配的密钥。检查签名
 用那把钥匙和它的 `alg`。
4. 检查`aud`是否包含预期受众，并检查`exp`和`nbf`
 相对于当前时间。
5. 检查`sub` 是否以`actor/` 开头。相同的钥匙标志
 `worker-for-actor` 代币，它是工作人员或其他 Substrate 组件
 为演员表演时使用。那些有`sub`
 `worker-for-actor/<atespace>/<name>` 及其索赔
 `worker-for-actor.ate.dev`，以及想要演员本身的依赖方
 必须拒绝他们。
当令牌命名 `kid` 依赖方尚未见过时，它应该重新获取
密钥集：在签署任何内容之前发布新密钥。限速键
设置提取而不是在每个无法识别的 `kid` 上提取，因此无效令牌
无法使 ate-idp-server 过载。
## 代币
### 标题
|领域|价值|
|--------|--------|
| `typ` | `JWT` |
| `alg` |签名密钥的算法：`ES256` 或 `RS256` |
| `kid` |签名密钥的 ID。将其视为与键集中的一个键匹配的不透明字符串 |
### 索赔
|索赔 |价值|
|--------|--------|
| `iss` |发行人网址。参见[发行人](#the-issuer) |
| `sub` | `actor/<atespace>/<name>` |
| `aud` |调用者请求的受众，始终是 JSON 数组 |
| `exp` |过期，以 Unix 秒为单位 |
| `nbf` | `iat` 之前五分钟，以允许时钟偏差 |
| `iat` |发布时间，以 Unix 秒为单位 |
| `jti` |随机令牌 ID |
| `actor.ate.dev` |带有演员 `atespace`、`actorName` 和 `actorUID` 的物体 |
调用者用 `expiration_seconds` 选择生命周期，它必须是
300 到 3600 之间。RPC 还返回 `expire_time`，等于 `exp`。一个
请求 1 到 16 个受众的名称，每个名称最多 512 个字符。
Substrate 不添加自己的受众。
主题命名了演员，而不是它的一个化身：一名演员被删除并
以相同名称重新创建的版本将获得相同的 `sub`。依赖方必须
区分两者可以绑定到`actor.ate.dev`中的`actorUID`，这
不同。 Atespace 和演员姓名各最多 63 个字符，因此 `sub` 可以
最长为 133 字节。
### 例子
已解码的令牌，带有示例密钥 ID 和 UID：
```json
{
  "typ": "JWT",
  "alg": "ES256",
  "kid": "9XGqai5pBy8t4HsHIxcu68X4_e4fOg7MYyKYMHc7WPA"
}
```

```json
{
  "iss": "https://idp.ate-system.svc",
  "sub": "actor/team-a/agent-1",
  "aud": ["https://api.example.com"],
  "exp": 1760401800,
  "nbf": 1760399700,
  "iat": 1760400000,
  "jti": "MZ4RHTOXLJ6GSVNQ2YAKE7WB3C",
  "actor.ate.dev": {
    "atespace": "team-a",
    "actorName": "agent-1",
    "actorUID": "4f9c3a1e-8d2b-4c77-9e0a-6b5f1d2c3e4a"
  }
}
```

## 发行人
颁发者是 `https://`，后跟主机，没有路径、查询或
片段，例如 `https://idp.ate-system.svc` 或
`https://cluster-a.idp.example.com`。允许使用端口。 ate-api-server 说
在 `iss` 中，ate-idp-server 提供发现文档和密钥集
其下有固定路径。
安装程序通过`actorJWT.issuer`设置进行设置
（`ACTOR_JWT_ISSUER` 或 `--actor-jwt-issuer`；参见
[operator-install.md](operator-install.md#settings))。它默认为
`https://idp.<namespace>.svc`，ate-idp-server 的集群内 URL。的
安装程序通过以下方式为 ate-api-server 提供相同的值
`ate-api-server-envvars` ConfigMap，并到 ate-idp-server，作为其 `--issuer`
标志，因此令牌和发现文档不能命名不同的发行者。
更改后的发行人将在下一个 `ate-setup deploy ate-system` 上同时达到这两个目的。
在更改之前签名的令牌最多保留旧的 `iss` 直到过期
一个小时后。仅信任新发行人的依赖方会拒绝它们
那时。
## 发现文档和密钥集
ate-idp-server 在两条路径上应答 `GET` 和 `HEAD`，均作为
`application/json`。发现文件，位于
`<issuer>/.well-known/openid-configuration`：
```json
{
  "issuer": "https://idp.ate-system.svc",
  "jwks_uri": "https://idp.ate-system.svc/openid/v1/jwks",
  "response_types_supported": ["id_token"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["ES256"],
  "claims_supported": ["iss", "sub", "aud", "exp", "nbf", "iat", "jti", "actor.ate.dev", "worker-for-actor.ate.dev"]
}
```

`id_token_signing_alg_values_supported` 列出了签名中的每个算法
池。没有`authorization_endpoint`，因为发行人没有登录
流动。
位于 `<issuer>/openid/v1/jwks` 的密钥集是 `{"keys": [...]}`，其中有一个
池中每个键的条目，按 `kid` 排序。每个条目有 `kty`、`kid`、
`use` (`sig`)、`alg` 和公钥：`crv` (`P-256`)、`x` 和 `y`
ES256 密钥，或 RS256 密钥的 `n` 和 `e`。该套件包括以下按键
不签名，因此由旧密钥签名的令牌在
旋转。
这两份文档都是根据每个请求从签名池构建的。
ate-idp-server 每分钟最多重读一次池。
## 联系发行人
ate-idp-server 在端口上 `idp` 服务后面的系统命名空间中运行
443. 它使用来自以下机构的证书来提供 HTTPS 服务：
`servicedns.podcert.ate.dev/identity` 签名者，其中命名
`idp.<namespace>.svc`。集群内的验证者信任该证书
通过签名者的ClusterTrustBundle，投射出方式
[ate-controller.yaml](../../manifests/ate-install/ate-controller.yaml) 安装它。
集群外部的依赖方无法解析服务名称。服务
一、将 Ingress 或负载均衡器与公共信任的 WebPKI 放在一起
您拥有的主机上的证书，路由 `/.well-known/openid-configuration` 和
通过 HTTPS 将 `/openid/v1/jwks` 发送到 `idp` 服务，并将颁发者设置为
`https://<that host>`。安装程序不会创建 Ingress、DNS
记录或证书。 [actor-jwt-federation.md](actor-jwt-federation.md)
逐步完成它，并通过建立信任方来信任发行人。
## 签名密钥和轮换
签名密钥位于 `actor-id-jwt-pool` Secret 中。一个关键标志
时间，密钥集将全部发布。
安装程序使用一个 ES256 密钥创建池。设置`actorJWT.algorithm`
(`ACTOR_JWT_ALGORITHM`) 到 `RS256` 以获取 4096 位 RSA 密钥，
不支持 ES256 的依赖方；该设置仅影响池
安装程序创建。密钥的 ID 默认为其公共的 base64url SHA-256
密钥的 PKIX 编码，无填充。使用显式 ID 创建的密钥会保留
它。
使用 `kubectl ate admin` 命令针对池 Secret 进行轮换
（`--name actor-id-jwt-pool --secret-namespace ate-system`）：
1. `add-jwt-key` 添加尚未签名的密钥。 ate-idp-服务器发布
 一旦更新的 Secret 到达其 Pod，它就会重新读取池。
2. `activate-jwt-key --key-id <new>`使其成为签名密钥，一旦依赖
 各方已重新获取密钥集。
3. `remove-jwt-key --key-id <old>` 删除旧密钥，每个令牌一次
 签名已过期。
`list-jwt-keys` 显示每个密钥的 ID 和算法，并标记该密钥
迹象。 `add-jwt-key` 与 `make-jwt-pool` 一样采用 `--alg` 和 `--key-id`。
[actor-jwt-key-rotation.md](actor-jwt-key-rotation.md) 给出了时间
每个步骤以及如何处理泄露的密钥。
## 已知限制
- **不可撤销。** 令牌在 `exp` 之前保持有效，最多一小时后
 被铸造，即使其演员被删除。从池中取出钥匙会停止
 一旦依赖方重新获取，密钥为每个参与者签名的每个令牌
 按键设置。
- **代币是不记名代币。** 收到代币的人可以将其呈现给任何人
 接受其受众的依赖方直至其过期。阿特空间编辑
 编写出口策略，因此他们选择观众和主机
 接收令牌。回显请求标头的上游传递令牌
 回到演员。依赖方应将 `sub` 或 `actor.ate.dev` 检查为
 以及`aud`。
- **没有内置的云令牌交换。**云令牌交换端点需要
 JWT作为请求参数，网关只替换头部，所以
 网关无法用参与者 JWT 换取云凭证本身
 （[#1661](https://github.com/agent-substrate/substrate/issues/1661)）。一个
 自定义凭证提供者可以；看到
 [演员→云](../security/identity.md#actor--cloud)。
- **重新创建的 actor 可以获得过时的 UID。** 网关按 actor 缓存令牌
 名字。重新创建 actor 后，在令牌生命周期的三分之二内，
 网关可以注入一个令牌，其 `actorUID` 命名为旧参与者
 （[#2208](https://github.com/agent-substrate/substrate/issues/2208)）。
- **轮换是手动的。**密钥不会过期，并且没有任何东西可以轮换它们
 时间表。操作员运行以下步骤
 [签名密钥和轮换](#signing-keys-and-rotation)。