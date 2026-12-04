---
title: "Federating Actor JWTs"
linkTitle: "Actor JWT Federation"
weight: 17
description: >
  Serve the actor JWT issuer publicly and set up a relying party outside the cluster to trust it.
---
# 联合参与者 JWT
集群外部的依赖方，例如云提供商的工作负载
身份联合，可以通过获取颁发者的发现来信任参与者 JWT
文档和密钥集。该页面为可以联系到的发行人提供服务，并且
列出要在依赖方上配置的内容。 [演员-jwts.md](actor-jwts.md)
描述令牌以及依赖方如何验证它。
## 公开服务发行人
集群外部的依赖方通过以下方式获取发现文档
Internet，因此默认集群内发行者 `https://idp.<namespace>.svc`，
不起作用。
1. 选择一个您拥有的主机，例如`idp.example.com`，并放置一个Ingress，
 网关或负载均衡器，其上具有公共信任的 WebPKI 证书。
2. 将 `/.well-known/openid-configuration` 和 `/openid/v1/jwks` 路由至 `idp`
 系统命名空间中的服务，端口 443，通过 HTTPS。吊舱呈现出
 来自集群 `servicedns.podcert.ate.dev/identity` 的证书
 签名者，而不是公共 CA，因此负载均衡器信任签名者的
 ClusterTrustBundle，如果不能，则跳过后端验证。
3. 通过 HTTPS 将负载均衡器的运行状况检查指向 `/healthz`。另一个
 路径返回 404。
4. 重新部署发行者集。传递您上次安装的记录，以便
 run 保留其其他设置；标志覆盖记录：
   
```sh
   ate-setup deploy ate-system \
     --config ~/.cache/ate-setup/installs/<context>.yaml \
     --actor-jwt-issuer=https://idp.example.com
   
```

该记录不包含机密，例如数据库连接字符串，因此
 你需要再次传递秘密。参见
 [安装运行记录他们使用了什么](operator-install.md#install-runs-record-what-they-used)
 保存记录的地方。
5. 从集群外部检查文档是否命名相同的发行者：
   
```sh
   curl -s https://idp.example.com/.well-known/openid-configuration | jq -r .issuer
   
```

更改之前签署的令牌会将旧的 `iss` 保留长达一个小时。
## 设置依赖方
配置依赖方：
- 发行人，正如发现文件所命名的那样。
- 它所期望的观众。出口策略的 `actorJwt.audiences` 必须
 包括它；请参阅 [Actor JWT](egress-credential-injection.md#actor-jwts)
 出口指南。
- 应有权访问的主体的授权规则。一个演员的
 `sub` 是 `actor/<atespace>/<name>`。
如果依赖方不接受 ES256，
[将池切换到 RS256](actor-jwt-key-rotation.md#changing-the-algorithm)。
要检查设置，请使用出口策略为依赖项注入令牌
一方的观众向您控制的服务器发出请求，并呈现该请求
给依赖方的令牌。网关无法将参与者 JWT 呈现给云
令牌交换端点本身，但自定义凭证提供程序可以；看到
[已知限制](actor-jwts.md#known-limitations)。