---
title: "Operator Install"
linkTitle: "Operator Install"
weight: 1
description: >
  Configure the installer with a settings document, and how it resolves flags, environment, and config.
---
# 以操作员身份安装 Agent Substrate
安装程序读取的每个设置都可以通过三种方式提供：标志、
环境变量，或者配置文件。本页描述了
文档，因为它是操作员拥有的三个文件中唯一的一个，
在变更中进行审查，并在运行中重用。
## 文档
```yaml
apiVersion: install.ate.dev/v1alpha1
kind: SubstrateInstall

namespace: ate-system
atenet:
  dataplane: envoy
images:
  repo: registry.example.com/substrate
  tag: v0.4.1
```

用 `--config` 传递，或者用 `ATE_CONFIG` 命名：
```bash
ate-setup deploy ate-system --config substrate-install.yaml
ATE_CONFIG=substrate-install.yaml ate-setup deploy ate-system
```

一个有效的示例位于 [docs/examples/substrate-install.yaml](../examples/substrate-install.yaml)。
### 键是嵌套的；下表是平的
文档中嵌套了一个写为 `ateapi.postgres.schema` 的密钥：
```yaml
ateapi:
  postgres:
    schema: public
```

无法识别的密钥将被拒绝而不是被忽略，命名该文件：
```
Error: install.yaml: unknown setting "ateapi.postgres.schemas"
```

否则，拼写错误会使安装在默认情况下运行，但什么也没有
屏幕上这么说。
## 优先级
从最低到最高：
```
default  <  environment  <  configuration file  <  flag
```

文件故意优先于环境：文件是工件
操作员编写并可以查看，并且外壳中留下的环境状态不得
默默地超越它。标志的排名高于两者，因为它是为本次运行键入的。
未提及设置的频道会将其下方的设置保留在原位，因此
文档只需命名与默认值不同的内容。
## 空值
通道提到的设置已被设置，无论它设置为什么。空值是
一个值：
```yaml
namespace: ""
```

```bash
export ATE_NAMESPACE=      # the same thing
ate-setup deploy ate-system --namespace=
```

所有这三个都清除设置而不是恢复为默认设置。那
从安装中删除设置的方法：写入其零值并
重新申请。
只有“不存在”设置才会失败。在 shell 中，区别在于
`export FOO=`和`unset FOO`之间的区别，两者并不意味着
同样的事情在这里：
|壳牌|意义|
|----------------------------------|----------------------------------|
| `unset ATE_NAMESPACE` |未设置；下面的层适用 |
| `export ATE_NAMESPACE=` |设置为空 |
| `export ATE_NAMESPACE=ate-prod` |设置为 `ate-prod` |
A script that exports an empty variable to mean "unset" is configuring the
setting. The report names the channel each value came from, so when that
happens it is visible rather than mysterious.

对于不是字符串的设置，空值不是同类值
据报道，`ATE_INSTALL_PODCERT_WORKERS_PER_SIGNER=` 是
拒绝，命名变量，而不是悄悄地忽略。
## 每次运行都会报告其解决的问题
Every setting is listed with the channel that supplied it:

```
configuration: 6 set, 35 default
  ateapi.expectedJWTIssuer                    ""            (from default)
  ateapi.postgres.readWrite.connectionString  <set>         (from ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING)
  ...
  atenet.dataplane                            agentgateway  (from ATE_ATENET_DATAPLANE)
  benchmark.sandboxClass                      microvm       (from --sandbox-class)
  benchmark.workerCount                       7             (from config.benchmark.workerCount)
  clusterSize                                 size0         (from default)
  context                                     kind-kind     (from the --kind profile)
  namespace                                   ate-prod      (from config.namespace)
```

An install that succeeds with the wrong value never produces an error, so this
report is the only place an inherited variable or a forgotten file becomes
visible -- and a value that came from a default is worth seeing for the same
reason, because next release it may be a different default.

下表中标记为秘密的设置在某些情况下会打印为 `<set>`
提供它，通道仍然命名，以便您知道在哪里更改它。一
提供的任何内容都不会打印其默认值，该默认值是空的：没有出现凭据
不管怎样。
仅列出已设置的内容：
```bash
ate-setup deploy ate-system --no-report-defaults
export ATE_NO_REPORT_DEFAULTS=1          # the same, for a shell that runs it repeatedly
```

```
configuration: 6 set, 35 default
  ateapi.postgres.readWrite.connectionString  <set>         (from ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING)
  atenet.dataplane                            agentgateway  (from ATE_ATENET_DATAPLANE)
  benchmark.sandboxClass                      microvm       (from --sandbox-class)
  benchmark.workerCount                       7             (from config.benchmark.workerCount)
  context                                     kind-kind     (from the --kind profile)
  namespace                                   ate-prod      (from config.namespace)
```

## 频道命名错误
```
Error: atenet.dataplane must be envoy or agentgateway, got "nginx" (from config.atenet.dataplane)
Error: at least one of ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING or
       config.ateapi.postgres.readWrite.connectionString must be set, got none
```

## 命令范围的设置
大多数设置适用于每个命令，并且是根上的标志。有几个属于
到一个命令并且只有标志 - 但它们仍然可以从
环境和文件，因此一个文档可以描述整个安装：
```yaml
csi:
  setup: nfs
benchmark:
  workerCount: 4
```

## 安装运行记录他们使用了什么
安装 Substrate 的 `deploy` 命令将其解析的设置写入
一个文件，这样以后的运行就可以重现它，而无需任何人记住它是什么
键入。 `deploy demo` 和 `deploy benchmarks` 不写任何内容：它们部署在顶部
仅具有自己的设置的系统。
```
recorded this configuration in ~/.cache/ate-setup/installs/prod.yaml
```

记录位于用户缓存目录下，或 `record.dir` 指向的任何位置。
没有什么可以单独读取它们——记录只有在你传递它时才会生效
至 `--config`。
| Outcome   | Path                                             | Retention                                                  |
|-----------|--------------------------------------------------|------------------------------------------------------------|
| Succeeded | `<record.dir>/installs/<context>.yaml`           | replaced each run: a cluster has one current configuration |
| Failed    | `<record.dir>/failed/<context>-<timestamp>.yaml` | kept: each attempt is its own artifact                     |

### Retrying a failed install

失败的运行会打印它写入的记录以及重播它的命令：
```
Error: while reading kubeconfig: context "prod" does not exist
the settings this run used were written to ~/.cache/ate-setup/failed/prod-20260929T231438Z.yaml
retry with: ate-setup deploy atenet --config ~/.cache/ate-setup/failed/prod-20260929T231438Z.yaml
1 secret setting(s) were not written and must be supplied again: ateapi.postgres.readWrite.connectionString
```

该记录为普通`--config`输入。不需要从中剥夺任何东西
首先：保存时间戳和结果的 `cluster:` 块在以下情况下被跳过：
文件被读回。
**重试并不是完整的重播。**秘密永远不会被写入，所以最后一次
上面的行列出了再次提供的内容：
```bash
export ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING='postgres://...'
ate-setup deploy atenet --config ~/.cache/ate-setup/failed/prod-20260929T231438Z.yaml
```

失败的运行不会改变以后的运行。它的记录是惰性的，直到您
命名它——导致失败的值一定不能成为默认值
下次成功时到达集群。
### 重用成功的安装
这同样适用于成功记录，即要保留的记录：
```bash
# Rebuild a cluster the way it was, or set up a second one to match.
ate-setup deploy ate-system --config ~/.cache/ate-setup/installs/prod.yaml
```

Point `record.dir` at a checkout to keep these under version control, which is
how several operators share one configuration and how an install survives a
cluster that no longer exists:

```bash
export ATE_RECORD_DIR=~/ops/substrate-installs
```

记录不包含任何凭据，因此可以安全地提交。他们写的是
无论如何，只有您可读。
### 记录是什么样的
```yaml
apiVersion: install.ate.dev/v1alpha1
kind: SubstrateInstall
cluster:
  context: prod
  outcome: succeeded
  substrateVersion: v0.4.1
  writtenAt: "2026-09-29T23:14:38Z"
  writtenBy: ate-setup v0.4.1
atenet:
  dataplane: agentgateway
context: prod
namespace: ate-prod
```

`cluster.substrateVersion` 是运行安装的 Substrate 版本：
版本标记到它构建的二进制文件中，或者预构建的图像标签中
安装。 `cluster.writtenBy` 是写入该文件的 `ate-setup`。
Only settings something supplied are recorded. A setting left on its default
is left out on purpose, so it keeps following the default if a later release
changes it.

## Settings

Defaults are also shown by `ate-setup --help` and by `--help` on the owning
command. A setting with no default is unset unless something supplies it.
The `ateapi.authz.*` settings are described in
[authorization.md](authorization.md), and `ateapi.expectedJWTIssuer` in
[authentication.md](authentication.md#configuring-jwt-providers).

演示、基准测试和 e2e 测试的设置与它们一起列出：
[计数器](../../demos/counter/README.md#settings) 和
[克劳德码复用](../../demos/claude-code-multiplex/README.md#settings)
演示、[基准](benchmarking.md#settings) 和
[端到端测试](../../internal/e2e/README.md#settings)。
|关键|环境变量 |旗帜|默认 |适用于 |
|------------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------|
| `actorJWT.algorithm` | `ACTOR_JWT_ALGORITHM` | `--actor-jwt-algorithm` | `ES256` | （全球）|
| `actorJWT.issuer` | `ACTOR_JWT_ISSUER` | `--actor-jwt-issuer` | — | （全球）|
| `ateapi.authz.bootstrapOwners` | `ATE_API_AUTHZ_BOOTSTRAP_OWNERS` | `--ateapi-authz-bootstrap-owners` | `system:serviceaccount:<namespace>:ate-client` | （全球）|
| `ateapi.authz.egressGatewayExtraSPIFFEIDs` | `ATE_EGRESS_GATEWAY_EXTRA_SPIFFE_IDS` | `--egress-gateway-extra-spiffe-ids` | — | （全球）|
| `ateapi.expectedJWTIssuer` | `EXPECTED_JWT_ISSUER` | `--ateapi-expected-jwt-issuer` | — | （全球）|
| `ateapi.logLevel` | `ATE_API_LOG_LEVEL` | `--ateapi-log-level` | — | （全球）|
| `ateapi.postgres.cloudsql.gsa` | `ATE_API_POSTGRES_CLOUDSQL_GSA` | `--ateapi-postgres-cloudsql-gsa` | — | （全球）|
| `ateapi.postgres.cloudsql.iamAuth` | `ATE_API_POSTGRES_CLOUDSQL_IAM_AUTH` | `--ateapi-postgres-cloudsql-iam-auth` | — | （全球）|
| `ateapi.postgres.cloudsql.instance` | `ATE_API_POSTGRES_CLOUDSQL_INSTANCE` | `--ateapi-postgres-cloudsql-instance` | — | （全球）|| `ateapi.postgres.cloudsql.ipType`            | `ATE_API_POSTGRES_CLOUDSQL_IP_TYPE`             | `--ateapi-postgres-cloudsql-ip-type`               | —                     | (global)                                 |
| `ateapi.postgres.owner.connectionString`     | `ATE_API_POSTGRES_OWNER_CONNECTION_STRING`      | — (no flag)                                        | — (secret)            | (global)                                 |
| `ateapi.postgres.owner.role`                 | `ATE_API_POSTGRES_OWNER_ROLE`                   | `--ateapi-postgres-owner-role`                     | `substrate_owner`     | (global)                                 |
| `ateapi.postgres.poolMaxConns`               | `ATE_API_POSTGRES_POOL_MAX_CONNS`               | `--ateapi-postgres-pool-max-conns`                 | —                     | (global)                                 |
| `ateapi.postgres.readWrite.connectionString` | `ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING` | — (no flag)                                        | — (secret)            | (global)                                 |
| `ateapi.postgres.readWrite.role`             | `ATE_API_POSTGRES_READ_WRITE_ROLE`              | `--ateapi-postgres-read-write-role`                | `substrate_readwrite` | (global)                                 |
| `ateapi.postgres.schema`                     | `ATE_API_POSTGRES_SCHEMA`                       | `--ateapi-postgres-schema`                         | —                     | (global)                                 |
| `ateapi.postgres.serverCAFile`               | `ATE_API_POSTGRES_SERVER_CA_FILE`               | `--ateapi-postgres-server-ca-file`                 | —                     | (global)                                 |
| `ateapi.postgres.storageClass`               | `ATE_API_POSTGRES_STORAGE_CLASS`                | `--ateapi-postgres-storage-class`                  | —                     | (global)                                 |
| `atenet.dataplane`                           | `ATE_ATENET_DATAPLANE`                          | `--atenet-dataplane`                               | `envoy`               | (global)                                 |
| `atenet.egress.additionalExtprocService`     | `ATE_ADDITIONAL_EGRESS_EXTPROC_SERVICE`         | `--experimental-additional-egress-extproc-service` | —                     | (global)                                 |
| `atenet.egress.credentialProvider`           | `ATE_CREDENTIAL_PROVIDER`                       | `--credential-provider`                            | —                     | (global)                                 |
| `clusterSize`                                | `ATE_INSTALL_CLUSTER_SIZE`                      | `--cluster-size`                                   | `size0`               | (global)                                 |
| `context`                                    | `KUBECTL_CONTEXT`                               | `--context`                                        | —                     | (global)                                 |
| `cordonSystemInfraComponents`                | `ATE_INSTALL_CORDON_SYSTEM_INFRA_COMPONENTS`    | `--cordon-system-infra-components`                 | `false`               | (global)                                 |
| `csi.setup`                                  | `SETUP_CSI`                                     | `--setup-csi`                                      | `none`                | `deploy ate-system`                      |
| `docker.buildFlags`                          | `DOCKER_BUILD_FLAGS`                            | `--docker-build-flags`                             | —                     | (global)                                 |
| `fakeDataPlane.enabled`                      | `ATE_INSTALL_FAKE_DATA_PLANE`                   | `--fake-data-plane`                                | `false`               | (global)                                 |
| `gcp.clusterLocation`                        | `CLUSTER_LOCATION`                              | `--gcp-cluster-location`                           | —                     | (global)                                 |
| `gcp.clusterName`                            | `CLUSTER_NAME`                                  | `--gcp-cluster-name`                               | —                     | (global)                                 |
| `gcp.projectID`                              | `PROJECT_ID`                                    | `--gcp-project-id`                                 | —                     | (global)                                 |
| `images.repo`                                | `ATE_IMAGE_REPO`                                | `--image-repo`                                     | —                     | (global)                                 |
| `images.tag` | `ATE_IMAGE_TAG` | `--image-tag` | — | （全球）|
| `ingressAllowedSPIFFEIDs` | `ATE_INGRESS_ALLOWED_SPIFFE_IDS` | `--ingress-allowed-spiffe-ids` | — | （全球）|
| `kindCluster.enabled` | `ATE_INSTALL_KIND` | `--kind` | `false` | （全球）|
| `kindCluster.name` | `KIND_CLUSTER_NAME` | `--kind-cluster-name` | `kind` | （全球）|
| `ko.defaultPlatforms` | `KO_DEFAULTPLATFORMS` | `--ko-default-platforms` | — | （全球）|
| `ko.dockerRepo` | `KO_DOCKER_REPO` | `--ko-docker-repo` | — | （全球）|
| `kubeconfig` | `KUBECONFIG` | `--kubeconfig` | — | （全球）|
| `namespace` | `ATE_NAMESPACE` | `--namespace` | `ate-system` | （全球）|
| `otlpEndpoint` | `ATE_OTLP_ENDPOINT` | `--otlp-endpoint` | — | （全球）|
| `podcert.workersPerSigner` | `ATE_INSTALL_PODCERT_WORKERS_PER_SIGNER` | `--podcert-workers-per-signer` | `0` | （全球）|
| `preview` | `ATE_PREVIEW` | `--preview` | — | （全球）|| `publish.binariesDir` | `ATE_PUBLISH_BINARIES_DIR` | `--out` | `bin/release` | `publish release-binaries` |
| `publish.overwrite` | `ATE_PUBLISH_OVERWRITE` | `--overwrite` | `false` | `publish release-images` |
| `record.dir` | `ATE_RECORD_DIR` | `--record-dir` | — | （全球）|
| `rolloutTimeout` | `ATE_INSTALL_ROLLOUT_TIMEOUT` | `--rollout-timeout` | `1m0s` | （全球）|
| `sandboxClasses` | `ATE_INSTALL_SANDBOX_CLASSES` | `--sandbox-classes` | `gvisor,microvm` | `deploy ate-system`、`deploy sandboxconfig` |
| `storage.bucketName` | `BUCKET_NAME` | `--storage-bucket-name` | — | （全球）|
| `storage.snapshotLocation` | `SNAPSHOT_LOCATION` | `--snapshot-location` | — | （全球）|
| `storage.transferGSAName` | `SNAPSHOT_TRANSFER_GSA_NAME` | `--snapshot-transfer-gsa-name` | — | （全球）|
## 快照存储
ate-api-server stores every actor and tag snapshot under a cluster-wide
`--snapshot-location`, an object-storage URI such as `gs://BUCKET/PREFIX/`.
Its path segments may contain only ASCII letters, digits, `_` and `-` (see
[Snapshot Storage Layout](../reference/api-guide.md#snapshot-storage-layout)).
Set it with `SNAPSHOT_LOCATION` (or ate-setup's `--snapshot-location`). It has
no default, and ate-setup fails before deploying without it unless the
`PerTemplateSnapshotLocation` preview gate is enabled. Even with the gate, the
demos and benchmarks need it, since they do not set
`snapshotConfig.storageLocation`. So do e2e runs, which deploy the demos. If you deploy ate-api-server
some other way, pass the flag yourself; without the gate, the server refuses to
start without it.

在 GCS 上，ate-api-server 的凭证交换将快照传输作为
专用的 Google 服务帐户，因此 GCS 审核日志会命名该帐户。套装
其名称带有 `SNAPSHOT_TRANSFER_GSA_NAME` （或 ate-setup 的
`--snapshot-transfer-gsa-name`)，并且 ate-setup 在中构建其电子邮件
`gcp.projectID`。 ate-setup 拒绝在 GKE 上部署 ate-api-server
一。交易所冒充账户，所以
ate-api-server 的身份需要 `roles/iam.serviceAccountTokenCreator` ，
并且该帐户需要每个快照存储桶上的对象管理员和存储桶查看器。
[substrate-gke](https://github.com/ai-on-gke/substrate-gke) 中的 `tools/setup-gcp create iam` 以该名称创建它，
默认情况下为 `ate-snapshot-transfer`，两者均授予。
种类不使用它。
交易所使用从 `actorJWT.issuer` 获取的密钥来验证参与者 JWT
通过 OpenID Connect 发现。默认颁发者是安装者
ate-idp-服务器。自定义发行者必须路由到该 ate-idp-server，该服务器
为安装签名参与者 JWT 提供密钥。也必须是可达的
从 ate-api-server pod 并提供安装的证书
服务 DNS CA 信任。对于主机不以 `.svc` 结尾的发行人，
系统根信任的证书也有效。
交易所在启动时获取一次密钥，如果发行者的
证书不验证。然后 ate-api-server 也不会启动。
对于 `--kind`，ate-setup 默认 `storage.snapshotLocation` 为
`gs://<storage.bucketName>/`（`gs://ate-snapshots/`，集群内桶
rustfs 创建）并忽略环境 `SNAPSHOT_LOCATION`。在 GKE 上，ate-setup
不创建存储桶或授予对其的访问权限：运行substrate-gke's
首先是 `tools/setup-gcp create bucket` 和 `create iam`，或者两者都是 `bootstrap`
（请参阅substrate-gke 中的[tools/setup-gcp](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/README.md)）。
Substrate-gke 的 setup-gcp 还会创建一个资产存储桶 `<BUCKET_NAME>-assets`，其中
`ate-setup` 暂存 microVM 沙箱资产，并提供atelet
对其进行读取访问。 atelet 无法访问快照存储桶：每个快照
传输在其参与者范围内的令牌上运行，由 ate-api-server 颁发
凭证交换。在资产存储桶存在之前设置的 GCP 项目
保留atelet的旧授权，因为substrate-gke的setup-gcp仅添加绑定。将它们删除为
基底 gke 中的 [工具/设置-gcp](https://github.com/ai-on-gke/substrate-gke/blob/main/tools/setup-gcp/README.md#moving-to-per-actor-snapshot-credentials)
演示，其中还介绍了使用 microVM 工作线程重新创建集群。
通过 `PerTemplateSnapshotLocation` 预览门，ActorTemplate 可以设置
`snapshotConfig.storageLocation` 将其快照存储在其他地方；模板
将其留空使用 `--snapshot-location`。授予 ate-api-server 的身份
以及快照传输服务帐户对象 admin 和存储桶查看器
模板命名的任何其他存储桶，就像substrate-gke 的 setup-gcp 在快照存储桶上所做的那样。没有门，
ate-api-server 拒绝设置 `snapshotConfig.storageLocation` 的模板。参见
[快照存储布局](../reference/api-guide.md#snapshot-storage-layout)。
## 演员入口
> [!重要]
> 仅当客户端的 SPIFFE ID 为
> 在 `ingressAllowedSPIFFEIDs` (`--ingress-allowed-spiffe-ids`) 中。设定
> 没有默认值，因此未设置的安装不接受任何入口
> 交通。
列出每个调用atenet-router 的客户端。如果所有流量都到达演员
通过一个前端或网关，列出该网关的身份。如果有几个
服务调用路由器，列出每个服务。任何列出的客户都可以到达任何
演员。
## 秘密
凭证应该来自环境，而不是来自获取的文档
承诺：
```bash
export ATE_API_POSTGRES_READ_WRITE_CONNECTION_STRING='postgres://...'
ate-setup deploy ate-system --config substrate-install.yaml
```

这些设置没有标志。 `ps` 中的命令行对每个用户都是可见的
在主机上并写入 shell 历史记录，因此提供了凭据
通过环境或通过文件您可以许可。
运行报告打印这些值的 `<set>` 而不是值。