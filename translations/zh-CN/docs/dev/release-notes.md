# 发行说明
GitHub 根据合并的拉取请求的标签和标题生成每个 Substrate 版本的发行说明。 [`.github/release.yml`](../../.github/release.yml) 定义部分。推送发布标签会创建带有生成注释的草稿版本。维护者编辑草稿并发布；参见[释放基材](releasing.md)。
注释的好坏取决于标签的好坏。您可以使用 `gh` 获取当前标签及其描述。
```sh
gh label list --repo agent-substrate/substrate --limit 200 --json name,description,color
```

## Sections

每个拉取请求都按以下顺序列在其匹配的第一部分中：
| Section | Labels |
|---|---|
| ⚠️ Breaking Changes | `breaking-change` |
| Bug Fixes | `kind/bug` |
| Features: Networking and Egress | `area/network` |
| Features: Security and Identity | `area/security`, `area/identity` |
| Features: Observability | `area/observability` |
| Features: Workers and Actors | `area/node`, `area/gvisor`, `area/microVM`, `area/scheduling`, `area/storage`, `area/api`, `area/api-machinery` |
| Features: Install and Operations | `area/dev-infra`, `area/cli`, `area/reliability`, `area/demos`, `area/benchmarking` |
| Documentation | `kind/docs` |
| Dependencies | `dependencies` |
| Other Changes | everything else |

核心功能部分（除安装和操作之外的所有内容）从最具体的区域到最广泛的区域。 Workers 和 Actors 排在最后，因为 `area/node` 和 `area/api` 作为次要区域出现在许多拉取请求中。安装和操作位于所有其他功能区域之后。 `kind/cleanup` 拉取请求从未被列为功能；他们会因其他变化而失败。标记为 `release-note/none` 或 `DO NOT MERGE` 的拉取请求被完全忽略。
## 将标题写为发行说明
生成的注释将每个拉取请求列为 `<title> by @author in <link>`。为升级 Substrate 的人写标题：说明他们发生了什么变化，而不是代码如何变化。
|而不是 |写|
|---|---|
| `Egresspolicy impl` | `Enforce EgressPolicy in the egress gateway` |
| `multi actor worker support` | `Run more than one actor on a worker` |
| `Fix #1234` | `Fix the kind install on arm64 hosts` |
对于重大更改，请在拉取请求描述中描述升级步骤并添加 `breaking-change` 标签。发布经理用它来编写注释。