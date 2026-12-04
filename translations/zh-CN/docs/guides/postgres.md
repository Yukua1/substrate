---
title: "Database Configuration"
linkTitle: "Database Configuration"
weight: 2
description: >
  PostgreSQL roles and connections for the bundled database and for bring-your-own databases.
---
# 数据库配置
## Overview
Substrate supports separate connections for schema ownership (DDL) and normal reads and writes (DML). Migrations and partition maintenance use the owner connection; application queries use the read/write connection. Each connection assumes its configured PostgreSQL role.

捆绑的开发数据库使用固定的所有者和读/写角色以及单独的登录用户。 `ate-setup` 在启动 `ateapi` 之前从 [`pkg/postgressetup/setup.sql`](../../pkg/postgressetup/setup.sql) 创建它们。该脚本没有内置的身份默认值； `ate-setup` 提供 `postgressetup.DefaultConfig` 的开发值。绑定的登录用户没有数据库密码；他们使用证书进行身份验证。
`ateapi` 或 `ate-setup` 绝不会配置外部数据库。他们的操作员必须在部署 Substrate 之前创建如下所述的数据库身份和架构。
## 捆绑数据库认证
API 服务器使用两个 Kubernetes 投影 Pod 无需密码即可连接
`postgres.podcert.ate.dev/identity` 的证书。该签名者仅发布
使用 `ate-api-server` 服务帐户向 pod 提供客户端证书
由控制器的 `--postgres-client-namespace` 标志配置的命名空间
（默认值：`ate-system`）。将此标志设置为 API 服务器的命名空间
重新安置装置；证书控制器运行在一个单独的
命名空间。每个投影套`userAnnotations.postgres.podcert.ate.dev/username`
至 `substrate_owner_user` 或 `substrate_readwrite_user`；签名人拒绝
缺少注释、未知密钥和所有其他用户名。它设置了
该授权登录的证书公用名 (CN)。每个连接池
提供自己的证书。
命名空间和服务帐户是授权边界。库伯内斯
验证每个 PodCertificateRequest 中的这些身份字段；用户名
注释仅在该身份授权的两个登录名之间进行选择。
任何允许在该命名空间中使用 `ate-api-server` 创建 Pod 的人都可以
请求任一登录，因此操作员必须将该功能限制为受信任的控制平面
管理员。这两个凭证都可供 API 服务器进程使用；
单独的登录不会将所有者角色与受感染的 API 服务器隔离。
捆绑的 PostgreSQL 服务器仅信任此签名者的客户端专用 CA
证书。其`hostssl ... cert`规则要求证书CN匹配
请求的数据库用户名。 API服务器使用`sslmode=verify-full`来
验证服务器的服务 DNS 证书。新的数据库连接重新读取
预计的客户端凭据和服务器信任根。捆绑的 PostgreSQL TLS 重新加载器
每 60 秒检查一次其服务器凭证包和客户端信任包，并且
当它们更改时请求重新加载配置。现有数据库连接
保持开放。 Pod 证书要求生命周期至少为一小时；的
签名者默认为 24 小时。数据库 Pod 内的本地 Unix 套接字访问
在引导、运行状况检查和 TLS 重新加载方面仍然受信任。
安装程序将签名者的 CA 池存储在 `postgres-ca-pool` Secret 中
`podcertificate-controller-system`； API pod 接收其客户端私钥
和通过预计卷而不是用户名/密码进行证书
秘密。所有者和读/写登录保留其各自的角色授予
引导脚本。 `postgres`管理员仅限本地
数据库 Pod 内的连接。
## BYO 数据库配置
可以向 Substrate 提供自定义数据库。
`ATE_API_POSTGRES_SCHEMA`（或直接运行 `ateapi` 时为 `--postgres-schema`）选择架构，默认为 `substrate`。操作员必须在启动 Substrate 之前配置模式及其授权。然后，`ateapi` 使用连接池和迁移的架构，覆盖连接字符串中的任何 `search_path`。
### 运营商配置的 BYO DB
对于生产系统，建议完全配置外部 Postgres 数据库并向 Substrate 提供凭证以与该数据库交互。 `ATE_API_POSTGRES_OWNER_CONNECTION_STRING` 和 `ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING` 用于配置 Substrate 的所有者和运行时连接池。
外部数据库必须包含：
- 由两个连接字符串选择的数据库。 Substrate 不需要特定的数据库名称。
- 所有者角色拥有的模式。默认架构名称为 `substrate`。
- 稳定的 `NOLOGIN` 所有者角色。默认为 `substrate_owner`。
- 稳定的`NOLOGIN`读/写角色。默认为 `substrate_readwrite`。
- 一两个登录用户。所有者登录名必须是所有者角色的成员，运行时登录名必须是读/写角色的成员。当单独的凭据不可用时，一个登录名可能同时是两个角色的成员。
使用普通 PostgreSQL 登录用户的操作员可以通过管理员连接运行 [`pkg/postgressetup/setup.sql`](../../pkg/postgressetup/setup.sql)。它是一个 `psql` 脚本，需要所有这些变量：
|变量|捆绑开发价值|
|---|---|
| `substrate_schema` | `substrate` |
| `substrate_owner_role` | `substrate_owner` |
| `substrate_owner_user` | `substrate_owner_user` |
| `substrate_owner_password` |空（证书认证）|
| `substrate_readwrite_role` | `substrate_readwrite` |
| `substrate_readwrite_user` | `substrate_readwrite_user` |
| `substrate_readwrite_password` |空（证书认证）|
登录用户来自数据库提供商：他们可能是普通 PostgreSQL 用户、IAM 身份或其他提供商管理的身份。 Substrate 不会创建它们或需要特定的登录名。
创建具有架构所有权的所有者角色和具有架构使用情况的读/写角色。授予表上的运行时角色 SELECT、INSERT、UPDATE 和 DELETE；序列上的 USAGE、SELECT 和 UPDATE；执行例程；和类型上的用法。配置所有者的默认权限，以便新迁移的对象接收这些授予。为登录用户授予相应的角色。基质-gke中的[Cloud SQL设置示例](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/cloud-sql.md#2-one-time-roles-and-schema-privileges)显示了具有两种角色的一次登录的SQL；使用单独的登录以获得更强的隔离。
在第一次 `ateapi` 启动之前应用这些授权。所有者连接通过迁移创建和更新表；读/写连接无法创建架构对象。
将 `ATE_API_POSTGRES_OWNER_ROLE` 和 `ATE_API_POSTGRES_READ_WRITE_ROLE` 设置为您创建的角色，并将角色设置保留在连接字符串之外：`ateapi` 在连接后运行 `SET ROLE`。
用户凭据作为连接字符串通过 `ATE_API_POSTGRES_OWNER_CONNECTION_STRING` 和 `ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING` 传递。直接运行 `ateapi` 时，将 DSN 作为标志传递或使用 `@env` 标志来读取这些环境变量；安装程序清单已使用 `@env`。
`ATE_API_POSTGRES_POOL_MAX_CONNS`（或直接运行 `ateapi` 时为 `--postgres-pool-max-conns`）在加载连接字符串后设置读/写池限制。未设置时，DSN 中的 `pool_max_conns` 值或 pgxpool 默认值适用。此设置不会影响所有者、监视或就绪探针池；它们的连接上限分别为 2、3 和 1。
`ateapi` 对角色名称和架构使用相同的 `@env` 标志模式。
### CloudSQL 配置
CloudSQL 设置信息可以在substrate-gke 中的专用指南[此处](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/cloud-sql.md) 中找到。