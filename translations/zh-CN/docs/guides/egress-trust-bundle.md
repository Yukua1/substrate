---
title: "MITM Egress Interception"
linkTitle: "MITM Trust Bundle"
weight: 9
aliases:
  - "/docs/security/egress-security/"
description: >
  Configure actors to trust the egress gateway's MITM CA for HTTPS header and credential injection.
---
# 为 Actor Egress 策略启用中间人 (MITM) 拦截
## 概述
Substrate has special handling for traffic leaving actors --- it is routed
through the egress gateway.  Connections that use TLS (likely the vast majority
of your traffic to external destinations, like requests to google.com) require
special configuration inside your actor in order to successfully establish the
TLS connection.

所需的确切配置略有不同，具体取决于您是否
使用 `tls_passthrough`（无拦截）规则，或 `https`（拦截）
规则。 本文档为您提供了配置有效的 Actor 的方法
对于这两种情况。
通过 `tls_passthrough` 规则允许的连接仅通过
出口网关，无需修改。 TLS 连接已建立
直接位于参与者和外部目的地之间，因此出口网关
对连接没有可见性（除了目的地等元数据之外）。
通过 `https` 规则允许的连接在出口处终止了 TLS
网关，以便网关可以检查请求并注入凭据。
然后网关打开一个到真实目的地的新 TLS 连接，并发送
修改后的请求。
出口网关使用其创建的服务器证书进行 TLS 终止
使用内置 CA 即时进行。 为了使拦截起作用，代码
您在参与者内部运行的程序必须显式配置为信任此内置组件
加利福尼亚州。 Substrate 可以自动将该 CA 的根证书注入到
使用具有 TrustBundle 数据源的 SystemInfo 卷的参与者的文件系统。
注意：来自参与者的 DNS 流量（TCP 和 UDP）不会转发到
网关。相反，沙箱的 DNS 中继将查询转发到工作容器的
解析器，这是主机集群配置的 DNS 服务器，仅当
查询的主机名与参与者的出口策略中的主机或主机通配符匹配：
来自没有策略的参与者的查询，或者与任何不匹配的主机名
规则，答案为 `NXDOMAIN`。
## 配置工作负载以信任公共 CA 和中间人 CA
Add a `systemInfo` volume with a `trustBundle` data source to the actor
template (the manifest you pass to `kubectl ate create actor-template -f`),
and mount it in each container that makes TLS connections:

```yaml
metadata:
  atespace: my-atespace
  name: my-actor
containers:
- name: app
  image: registry.example.com/app@sha256:<digest>
  volumeMounts:
  - name: system-info
    mountPath: /run/ate/egress-trust-bundle
volumes:
- name: system-info
  systemInfo:
    dataSources:
    # This file will contain trust anchors for both the MITM CA and standard
    # public WebPKI CAs, meaning it will work for actors that use `https` rules,
    # `tls_passthrough` rules, or a mix.
    - trustBundle:
        names:
        - egress-mitm.ate.dev
        - system-roots.ate.dev
        path: trust-bundle.pem
resources:
  limits:
    cpuMillicores: 1000
    memoryBytes: 536870912
```

Substrate 仅提供一些具有众所周知名称的内置信任包：
* `egress-mitm.ate.dev` — 出口网关 CA。
* `system-roots.ate.dev` — 提供的一系列公共 CA 根证书
 由基材。 在官方 Substrate 镜像中，这是 Mozilla 根存储区
 在 Debian 上发布（通过 distroless-static 基础镜像使用）。
然后，您需要配置应用程序以使用 trust-bundle 文件。 在
一般来说，这是特定于应用程序的，但许多运行时都遵循
SSL_CERT_FILE 环境变量。 以下是一些常见的场景和
他们支持的配置：
|运行时/库 |设置|笔记|
|---|---|---|
|去 | SSL_CERT_FILE=/run/ate/egress-trust-bundle/trust-bundle.pem | SSL_CERT_FILE=/run/ate/egress-trust-bundle/trust-bundle.pem | |
| Python（大多数东西）| SSL_CERT_FILE=/run/ate/egress-trust-bundle/trust-bundle.pem | SSL_CERT_FILE=/run/ate/egress-trust-bundle/trust-bundle.pem |使用 OpenSSL 默认路径的任何内容：`ssl`、`urllib`、`aiohttp`、`psql` ... |
| Python（请求）| REQUESTS_CA_BUNDLE=/run/ate/egress-trust-bundle/trust-bundle.pem | |
| pip（使用请求）| REQUESTS_CA_BUNDLE=/run/ate/egress-trust-bundle/trust-bundle.pem | |
| Node.js | NODE_EXTRA_CA_CERTS=/run/ate/egress-trust-bundle/trust-bundle.pem | NODE_EXTRA_CA_CERTS=/run/ate/egress-trust-bundle/trust-bundle.pem | |
|德诺 | DENO_CERT=/run/ate/egress-trust-bundle/trust-bundle.pem | DENO_CERT=/run/ate/egress-trust-bundle/trust-bundle.pem | |
|卷曲 | SSL_CERT_FILE=/run/ate/egress-trust-bundle/trust-bundle.pem ||
| git（HTTPS 远程）| GIT_SSL_CAINFO=/run/ate/egress-trust-bundle/trust-bundle.pem ||
注意：如果您的应用程序依赖于内置的附加私有 CA
基础容器映像的系统信任存储（例如，如果您的企业
设置有一个额外的 TLS 中间人层，用于处理离开您的流量
网络），那么你会发现是否受到尊重取决于
您在 Actor 内部运行的软件。 例如，Deno 和 Python
请求将其环境变量覆盖视为*完全替换*
系统信任存储，大多数支持 SSL_CERT_FILE 的东西都会对待它
作为系统信任存储的“附加”。 如果您需要支持这种情况，
您将需要使用入口点包装器来构建包含以下内容的文件
基板提供的根以及您的自定义根（或直接配置
此设置在应用程序的启动逻辑中）。 请参阅下面的[示例](#example-entrypoint-wrapper-for-custom-roots)。
## 自定义根的入口点包装示例
```sh
#!/bin/sh
set -eu
sys=/etc/ssl/certs/ca-certificates.crt   # RHEL family: /etc/pki/tls/certs/ca-bundle.crt
ca=/run/ate/egress-trust-bundle/trust-bundle.pem
out=/tmp/ca-bundle.pem
{ cat "$sys"; echo; cat "$ca"; } > "$out"
export SSL_CERT_FILE="$out" REQUESTS_CA_BUNDLE="$out" CURL_CA_BUNDLE="$out" GIT_SSL_CAINFO="$out" PIP_CERT="$out"
export NODE_EXTRA_CA_CERTS="$ca" DENO_CERT="$ca"
exec "$@"
```

注意：不要在构建时将包烘焙到映像中。它将图像绑定到一个集群的 CA 并在旋转时中断。
## Verify

`demos/egress/egress-template.yaml.tmpl` 是一个完整的工作模板
正是这样做的。部署它：
```bash
go run ./cmd/ate-setup deploy demo egress
```

然后在 `https` 规则允许的 HTTPS URL 上驱动参与者的出口
确认它返回响应而不是证书错误。薄荷叶
链到没有公共根，因此 `200` 是预计的积极证据
捆绑包进行了验证。
## 操作注意事项
* 信任捆绑的问题将阻止参与者启动。 错误信息：
 - `... unknown trust bundle "foo"`：您尝试使用未知的信任包名称。 
- `... trust bundle "egress-mitm.ate.dev": ClusterTrustBundle "egress-mitm.ate.dev:mitm:primary-bundle" not found`：您的基板安装配置错误。
* 证书错误可能是参与者的问题，而不是网关的问题：如果您
 看到类似 `... certificate signed by unknown authority ...` 的错误消息，
 最可能的原因是您的参与者未配置为信任 MITM
 CA 正确。
* 此 CA 配置无法帮助参与者对目标进行身份验证。 
为此，请参阅我们有关出口凭证注入的文档。
## 另请参阅
* [API配置指南](../reference/api-guide.md) — `systemInfo`全卷
 参考。
* `demos/egress/README.md` — 如何隧道出口和参与者身份
 身份验证组合在一起。
* `cmd/atenet/internal/router/README.md` — MITM 支线的网关侧。