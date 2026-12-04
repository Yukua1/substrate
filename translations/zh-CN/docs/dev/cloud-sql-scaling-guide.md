# 扩展 Cloud SQL 存储
运行 ateapi PostgreSQL 存储的大小调整指南
（[tools/setup-gcp/cloud-sql.md](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/cloud-sql.md) 在substrate-gke 中）
演员数量多且请求率高。
默认配置（`db-custom-2-8192`，10 GB 磁盘）适合开发
和适度的舰队。在大型参与者数量增加时，商店变得受 I/O 限制：一旦
表和索引超出内存，统一随机读取超出缓存，
点查找会产生持久磁盘延迟（几毫秒），而不是
微秒。下面的旋钮按杠杆顺序解决了这个问题。
## 实例形状
在创建时使用 `--tier` / `--edition` 或“gcloud sql 实例”进行设置
patch` 稍后 — 版本/层更改会重新启动实例。
- 内存是主要杠杆：从缓存中读取数据直到工作
 set（表+索引）超出了 RAM 的大小，然后 p50 降级为磁盘延迟。
- 一旦数据集无法容纳任何层的 RAM，请切换到
 [`--edition=enterprise-plus`](https://docs.cloud.google.com/sql/docs/postgres/editions-intro)
 与`--tier=db-perf-optimized-N-<vCPU>`。工具
 启用其**本地 SSD 数据缓存**，从而扩展了有效缓存
 多次超出 RAM：会错过永久磁盘的读取
 从本地 SSD 提供服务，延迟仅为其一小部分。
## 贮存
在创建时用 `--storage-size` 设置；它只会在之后生长。
- 持久磁盘 IOPS 和吞吐量随预配置大小（磁盘）而扩展
 也是 I/O 旋钮。将大小预先调整为预期数据集的约 2 倍（记录 +
 索引 + WAL + 膨胀）而不是依赖于自动调整大小，自动调整大小会增长
 散装负载下的小台阶和档位。
## 目标吞吐量的连接大小
使用 `ATE_API_POSTGRES_POOL_MAX_CONNS` 设置共享读/写池限制
部署时间。 Substrate 和嵌入式 OpenFGA 服务器使用相同的池。
目标活动连接等于吞吐量乘以平均查询
延迟：
```
connections ≈ QPS × mean latency in seconds
            ≈ 10,000 req/s × 0.006 s ≈ 60 active connections
```

为突发提供约 2 倍的余量。此设置不影响所有者，
监视和就绪探测池；它们的固定限制最多可添加 6 个连接
副本超出读/写池限制（例如 4 个副本
`ATE_API_POSTGRES_POOL_MAX_CONNS=32`最多可开
4 × (32 + 2 + 3 + 1) = 152 个连接)。
池大小过小会导致 `pgx` 内的客户端排队，而不是数据库错误。
确保所有副本之间的总连接数保持在 Cloud SQL 的限制范围内：
```
replicas × (pool_max_conns + 6)  ≤  max_connections − slack (superuser, maintenance)
```

超越
[`max_connections`](https://docs.cloud.google.com/sql/docs/postgres/quotas#maximum_concurrent_connections)
发生错误（“致命：抱歉，太多客户
已经`); raise the flag with `gcloud sql实例补丁
--database-flags=…`，记住列表**替换所有标志**，所以总是
重新包含 `cloudsql.iam_authentication=on`。远远超出约 2 个 vCPU
*活动*连接也不会购买吞吐量——后端是操作系统进程，
多余的活动只是上下文切换。扫过公式
数量而不是最大化。
## 代理 sidecar 资源
代理不施加连接限制并添加
亚毫秒级延迟，但它加密了所有数据库流量，因此它的 CPU
使用具有吞吐量的秤。补丁
(`manifests/ate-install/cloudsql/proxy-sidecar-patch.yaml`) 请求 `100m` — 大小
用于控制平面流量。对于持续数千次操作/秒，提高
sidecar 的 CPU 请求，因此节点压力无法限制其成为
瓶颈。连接*流失*有单独的上限：IAM 数据库登录
每个实例的配额为 12,000/分钟 — 与稳定池无关，但
跨非常多副本的同时重连风暴可以刷它。
## 托管连接池
[托管连接池](https://docs.cloud.google.com/sql/docs/postgres/managed-connection-pooling)
（仅限 Enterprise Plus）是服务器端池化器
(`gcloud sql instances patch <instance> --enable-connection-pooling`) 那
复用多达 `max_client_connections`（默认 5,000）个客户端
每个最多连接到 `max_pool_size`（默认 50）个后端
数据库+用户对 — 当很多 ateapi 副本会出现问题时进行修复
需要数千个真实的后端。不能与 atepg 的 effective 一起使用
今天的 `transaction` 模式：worker-watch 路径使用 `LISTEN`，它
交易池不支持（`session`模式可以工作，但会丧失大部分
的复用）。如果启用，将 `max_pool_size` 大小设置为相同
公式的数量并为每个 vCPU 预留约 15 个服务器连接
`max_connections` 为池子。
## 超越配置
每个表有数十亿行，真空持续时间和索引维护
整体表成为操作限制——对大型表进行分区
表是模式工作，而不是配置更改。