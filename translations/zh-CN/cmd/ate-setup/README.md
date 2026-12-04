# ate-setup

在 Kubernetes 集群上安装和拆除 Agent Substrate。
```
go run ./cmd/ate-setup [global flags] <command> [flags]
go build -o bin/ate-setup ./cmd/ate-setup
```

## Installing pre-built images

By default every image is built from the checkout with `ko`, which is what a
developer wants and what the shell installer always did. To install images
that are already published instead, name the registry that holds them and the
tag they share:

```
ate-setup deploy ate-system \
  --storage-bucket-name=BUCKET \
  --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=IDS \
  --image-repo registry.example.com/substrate \
  --image-tag vX.Y.Z
```

On GKE, the default `--sandbox-classes=gvisor,microvm` downloads microVM guest
assets from GitHub and uploads them with `gcloud` to `gs://<BUCKET>-assets`
(created with `atelet` read access by `tools/setup-gcp create bucket` and
`create iam` in [substrate-gke](https://github.com/ai-on-gke/substrate-gke)). Pass `--sandbox-classes=gvisor` to skip microVM staging.

The registry has to hold every image the install deploys. The images a release
publishes to `ghcr.io/agent-substrate/substrate` leave out the demos and the
benchmarking fakes; see
[`docs/dev/releasing.md`](../../docs/dev/releasing.md#release-images). An
install that needs an image the registry lacks fails naming it.

没有构建任何内容，也没有推送任何注册表；清单仍然来自
结账，这应该是正在安装的标签。每个参考文献均已固定
来摘要其标签名称，因此注册表必须可以从此处读取为
以及来自集群的。
- [`commands.md`](commands.md) — 每个命令和通用全局标志。
- [`differences.md`](differences.md) — Go 端口故意表现的地方
 与它替换的 shell 脚本不同，以及复制的内容
 正是如此。