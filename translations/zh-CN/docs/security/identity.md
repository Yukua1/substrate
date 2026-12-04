---
title: "Identity Overview"
linkTitle: "Identity Overview"
weight: 4
description: >
  Identity system overview and explanation of common call flows.
---
# 身份概述
Substrate 身份旨在轻松与外部系统集成。
IdP 颁发的人类身份由 Substrate 识别，并且
Substrate 发布的参与者身份由外部 API 识别。在
在本文档中，我们解释了核心身份流程。更高级的身份
诸如代表系统
([#3715](https://github.com/agent-substrate/substrate/issues/3715)) 和 ID-JAG
([#3714](https://github.com/agent-substrate/substrate/issues/3714)) 正在
设计的。
|流量|资质证书 |发布者 |
|---|---|---|
| [用户→演员](#user--actor) |用户的 SSO 令牌 |您的人工 IdP |
| [SRE / dev → Substrate](#sre--dev--substrate) |短暂的 OIDC 代币 |同一个人类 IdP |
| [演员→演员](#actor--actor) | Actor JWT，在出口处注入 |基材|
| [演员→云](#actor--cloud) | Actor JWT，通过 OIDC 联合 | Substrate，受云安全令牌服务 (STS) 信任 |
| [演员 → SaaS](#actor--saas-with-oauth) | OAuth 访问令牌，在出口处注入 | SaaS OAuth 服务器 |
## 用户 → 演员
![用户到演员流程](../assets/identity-user-to-actor.svg)
1. Alice 通过您的 SSO 登录您的应用程序。您的应用程序前端将使任何
 代表她与 Substrate 建立必要的联系。
2. 前端通过 mTLS 调用入口路由器 (`atenet-router`)。的
 路由器仅接受中列出的 SPIFFE ID
 [`ingressAllowedSPIFFEIDs`](../guides/operator-install.md#ingress-to-actors)。
3. 路由器将请求路由到Actor A。
Substrate 看不到 Alice 的 SSO 令牌。
## SRE / 开发 → 底层
![SRE调试流程](../assets/identity-sre-debugging.svg)
1. 工程师从您的 SSO 获取短期令牌。
2. 工程师用代币调用`ate-api-server`。服务器信任你的
 SSO 发行者作为
 [JWT 提供商](../guides/authentication.md#configuring-jwt-providers)，以及
 [角色](../guides/authorization.md#roles) 是按空间授予的。
3. 工程师可以检查、暂停、删除actor。
## 演员 → 演员
![演员到演员流程](../assets/identity-actor-to-actor.svg)
1. Actor A通过出口网关（`atenet-egress`）调用Actor B。
2. 网关为 A 注入 [actor JWT](../guides/actor-jwts.md) 并发送
 向您的应用程序前端发出请求。
3. 前端验证JWT并检查A是否可以调用B。
4. 前端调用入口路由器，该路由器将请求路由到 Actor B。
演员之间无法直接联系。您的前端授权每个调用。
路由器今天授权每个白名单中的客户端进入，因此白名单中的客户端
前端可以到达每个演员。 Per-atespace 入口授权将删除
需要通过应用程序前端进行跳转并在其中进行跟踪
[#3589](https://github.com/agent-substrate/substrate/issues/3589)。
## 演员 → 云
![演员到云流](../assets/identity-actor-to-cloud.svg)
1. Actor A 发送带有占位符标头的请求。
2. 出口网关向令牌交换凭证提供者请求
 凭证。
3. 提供商在云端STS交换A的actor JWT，这
 [通过 OIDC 信任 Substrate 的发行人](../guides/actor-jwt-federation.md)
 联合会。
4. 网关注入云令牌。
Substrate 即将支持原生代币兑换
（[#1661](https://github.com/agent-substrate/substrate/issues/1661)）。在
同时，您可以使用以下代码编写令牌交换凭证提供程序
[凭据提供程序 API](../guides/egress-credential-injection.md#the-plugin-api)。
提供者通过使用自己的调用 `MintActorJwt` 来获取参与者 JWT
SPIFFE ID，需要
[`egress_gateway`角色](../guides/authorization.md#system-roles)
（`--egress-gateway-spiffe-id`）。
## 参与者 → 带有 OAuth 的 SaaS
![参与者到 SaaS 流程](../assets/identity-actor-to-saas.svg)
1. Actor A 发送带有占位符标头的请求。
2. 出口网关从a中获取访问令牌
 [凭据提供者](../guides/egress-credential-injection.md)。的
 提供者从 OAuth 令牌代理获取它，该代理保存每个用户的
 刷新令牌。您可以自己实现代理，或者使用提供的代理
 由云提供商提供。
3. 网关注入令牌。