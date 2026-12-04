# 验证图像缓存
批量验证 OCI 图像可以通过以下方式 **拉取、解析和解包**
`internal/imagecache` — 基底节点局部图像的小端侧一半
缓存。对于每个参考，它都会执行精确的生产拉动路径
（`Store.EnsureImage`：注册表拉取，并行每层流解包，
白色捕获、记录写入）并以 CSV 形式报告每个图像的结果。
它**不**安装覆盖或运行工作负载：消费者的一半是
仅限 Linux 且具有特权，并且由 `bundle_linux_test.go` 涵盖
单元测试和 e2e 套件代替。该工具回答了一个问题：
语料库规模：*“该存储库中的每个图像都可以加载到
缓存？"* — 仅出现在真实图像上的故障类别
（没有父目录条目的层 tars、重复的相同层、异国情调
白化、过大的层数……）。
## 先决条件
- 具有注册表读取权限的应用程序默认凭据
 (`gcloud auth application-default login`)。 gcr.io / pkg.dev 注册表是
 经他们验证；其他注册表都是匿名提取的。这是
 *不是*atelet 如何进行身份验证 — 它借用其节点的 kubelet 凭证
 提供程序插件，开发人员的机器上不存在 - 所以
 此处验证的语料库仍然可能无法拉取节点。另请注意
 *您的用户*可读的存储库（例如通过 `domain:google.com` 授权）
 *服务帐户*不一定可读 - 使用
 生产将使用的身份。
- 磁盘：未压缩层的大小是其压缩大小的 2-3 倍。工具范围
 通过要求缓存自己的逐出引擎在以下情况下回收空间来使用：
 缓存卷的可用空间降至 `--min-free-gb` 以下，但请为其提供空间
 呼吸（至少数十 GB）。
- 在 Go 运行的任何地方运行，包括 macOS（解包是纯文件 I/O）。注意事项：
 不区分大小写的文件系统（默认 macOS APFS）解压大小写冲突
 路径与 Linux 略有不同 - 默默地，而不是作为错误。 Linux
 是最终签核运行的参考环境。
## 生成 refs 文件
每行一个图像引用；建议使用摘要引用（它们验证缓存
离线点击并且不受标签移动的影响）：
```bash
gcloud artifacts docker images list REPOSITORY \
  --format="value[separator='@'](package,version)" > refs.txt
```

## 跑步
500 张图像的随机样本（可通过种子重现）：
```bash
go run ./tools/validate-image-cache \
  --refs-file refs.txt \
  --sample 500 --seed 1 \
  --cache-dir "$HOME/imagecache-validate" \
  --out results.csv
```

完整的语料库，针对您的节点实际运行的平台提取：
```bash
go run ./tools/validate-image-cache \
  --refs-file refs.txt \
  --cache-dir /cache/imagecache \
  --platform linux/amd64 \
  --parallel 4 --min-free-gb 40 \
  --out results.csv
```

### 旗帜
|旗帜|默认|意义|
|---|---|---|
| `--refs-file` | （必需，除非 `--evict-all`）|每行一个图像引用的文件 |
| `--cache-dir` | （必填）|缓存根；跨运行重用（和缓存命中）|
| `--sample` | 0（=全部）|验证 N 个参考文献的随机样本 |
| `--seed` | 1 |种子取样；相同的种子+文件⇒相同的样本|
| `--out` | `validate-results.csv` |结果 CSV，增量写入 |
| `--parallel` | 3 |图像同时验证（每个并行拉动最多 4 层）|
| `--timeout` | 20m |每个图像超时 |
| `--min-free-gb` | 150 | 150通过驱逐引擎收回该自由空间地板下方的缺口 |
| `--evict-idle` | 10m | eviction min-age：比这更年轻的层和记录永远不会被驱逐（在具有 actor 目录的节点上最小 1m）；必须远低于小磁盘上的磁盘填充时间 |
| `--evict-all` |假 |驱逐所有可驱逐并退出（与 `--refs-file` 互斥）； root 图像和任何比 `--evict-idle` 更年轻的东西都可以生存 |
| `--force` |假 |允许在具有 actor 目录的节点上进行驱逐（两种模式都需要）|
| `--platform` | `linux/amd64` |形象平台拉动|
## 输出并重新运行
`results.csv` 列：`ref, digest, layers, seconds, error`（空错误 =
通过）。每 10 张图像都会记录进度并注明预计到达时间；记录失败
立即作为`FAIL [n/total]`并且永不停止运行。退出代码是
如果任何图像失败，则非零。
重新运行的设计成本很低：完成的层保留在缓存中（甚至是
中断的拉动会保留完成的每一层），因此重新运行相同的
样本（或者只是失败的参考）主要从本地磁盘重新验证。
逐出永远不会删除早于 `--evict-idle` 的层或记录，因此
该进程自身的飞行中图像不会被竞争；在一个小磁盘上
高吞吐量，将其设置为远低于语料库填充所需的时间
磁盘，否则当它填满时，任何东西都不会被驱逐。
## 活节点
在具有 actor 目录的节点上，**两种模式都需要 `--force`** 和
`--evict-idle` 地板高度为 1m。引擎的锁是针对每个进程的，因此
在那里运行与节点代理自己的GC和拉取不同步。
捆绑规格生根保护放置的演员的图像和最小年龄保护
新鲜拉动，但老化超过 `--evict-idle` 并被重复使用的层
中通可以从演员下面驱逐出来：尚未安装的开始
失败一次并在重新拉动时恢复；已安装的 actor 可以进行 I/O
来自已删除的 lowerdir 的错误。请注意，refs 模式也会被驱逐——如下
`--min-free-gb`（默认150）它会重复冲洗，而不是一次。
## 横向扩展
该工具在 refs 文件中令人尴尬地并行：扫描一个大的
快速语料库，将参考文献分成碎片（按图像名称排序，因此图像
家庭将共享的基础层保留在一台机器上）并运行一个进程
每个靠近注册表区域的虚拟机，例如通过 GCE 启动脚本获取
来自 GCS 的分片，在本地 SSD 上使用 `--cache-dir` 运行该工具，上传
其 CSV，然后关闭电源。区域内，带有本地 NVMe SSD 的 c3-standard-4
在 `--parallel 4` 下维持大约 10-15 张图像/分钟。