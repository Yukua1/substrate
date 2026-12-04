---
title: "Rotating the Actor JWT Signing Key"
linkTitle: "Actor JWT Key Rotation"
weight: 18
description: >
  The rotation steps, how long to wait between them, and replacing a compromised key.
---
# 轮换 actor JWT 签名密钥
ate-api-server 使用 `actor-id-jwt-pool` 中的活动密钥对 actor JWT 进行签名
秘密，ate-idp-server 发布池中的每个密钥。旋转增加了一个
密钥，等到依赖方拥有它，使其成为签名密钥，并且
一旦旧密钥签名的内容仍无法呈现，则删除旧密钥。
[actor-jwts.md](actor-jwts.md#signing-keys-and-rotation) 描述池。
以下命令使用默认 Secret。将 `ISSUER` 设置为您的
`actorJWT.issuer`：
```sh
ISSUER=https://idp.example.com
POOL="--name actor-id-jwt-pool --secret-namespace ate-system"
```

## 每一步需要多长时间
- **到达 pod。** 对 Secret 的更改到达 ate-api-server 并
 当 kubelet 下次同步挂载的 Secret 时，ate-idp-server pods
 此后一分钟内进程会重新读取池。请等待几分钟。
- **到达依赖方。** 每个依赖方都缓存其密钥集
 自己的时期。除非每个依赖方都记录了较短的文件，否则请等待一天。
- **流通中的代币。** 代币的有效期长达一小时。出口网关
 重复使用令牌，直到其生命周期剩下三分之一，因此签名的令牌
 在新密钥接管之前仍然可以呈现，并且必须验证，对于
 之后最多一个小时。
## 常规轮换
1.记下激活键：
   
```sh
   kubectl ate admin list-jwt-keys $POOL
   
```

2. 添加新密钥。它已发布，但尚未签署任何内容。通过`--alg RS256`
 改变算法；请参阅[更改算法](#changing-the-algorithm)。
   
```sh
   kubectl ate admin add-jwt-key $POOL
   
```

3. 等待密钥集列出新的密钥 ID：
   
```sh
   curl -s "$ISSUER/openid/v1/jwks" | jq -r '.keys[].kid'
   
```

然后等待依赖方中最长的密钥集缓存。
4. 将新密钥设为签名密钥：
   
```sh
   kubectl ate admin activate-jwt-key $POOL --key-id <new>
   
```

5. 等待至少一个小时，再加上几分钟，以使更改到达每个
 ate-api-server pod。
6. 删除旧密钥：
   
```sh
   kubectl ate admin remove-jwt-key $POOL --key-id <old>
   
```

## 改变算法
按照相同的步骤，将 `--alg` 传递给 `add-jwt-key`，例如移动
对于不接受 ES256 的依赖方，将其转换为 RS256。每个依赖方
必须在步骤 4 之前接受新算法。在重叠期间
发现文档的 `id_token_signing_alg_values_supported` 列出了两者。
`actorJWT.algorithm` 设置仅影响安装程序创建的池，因此
旋转是更改现有安装的方式。
## 替换受损的密钥
跳过等待：
1. 添加新密钥并立即激活。尚未建立的依赖方
 获取新密钥拒绝其签名的令牌，直到重新获取密钥集。
2. 一旦激活到达每个 ate-api-server pod，请删除
 泄露的密钥。
3. 重新启动出口网关，以便它删除缓存的令牌：
   
```sh
   kubectl rollout restart deployment/atenet-egress -n ate-system
   
```

依赖方不断接受泄露的密钥，直到重新获取密钥
设置，因此如果它提供了一种方法，请重新获取每个。