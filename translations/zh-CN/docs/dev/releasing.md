# 释放基材
发布是一个 `vX.Y.Z` 标签，或者是候选发布的 `vX.Y.Z-rc.N`，其中包含 `ghcr.io/agent-substrate/substrate` 中的容器映像和 GitHub 发布，其注释是从合并的拉取请求生成的。如何生成注释，以及如何为其拉取请求添加标签和标题，请参阅[发行说明](release-notes.md)。
## Who may release

推送 `vX.Y.Z` 或 `vX.Y.Z-PRERELEASE` 标签会发布将提交的图像提交到 `ghcr.io/agent-substrate/substrate` 并在存储库的令牌下创建一个版本。因此，任何可以推送此类标签的人都可以发布任何提交的图像。只有发布经理可以推送一个。
`agent-substrate/substrate` 上的标签规则集限制发布管理器创建、更新和删除 `v[0-9]*` 标签，强制执行标签推送。组织管理员维护它，并且它必须在发布图像的第一个版本之前就位。
规则集仅限制标签推送。具有写入权限的任何人仍然可以发布图像：他们可以从任何分支的“操作”选项卡启动此工作流程，并发布或覆盖其发布仍为草稿的标签的图像，并且他们推送的分支上的工作流程也可以请求 `packages: write`。发布标签的版本后，此工作流程不会为其发布任何内容。
## 发布分支
发布应始终从名为 `release-X.Y` 的发布分支进行。
## 剪掉一个版本
1. 标记发布提交并推送标签。 [`release`](../../.github/workflows/release.yaml) 工作流程按顺序执行两件事：
 1. `images` 作业运行 `ate-setup publish release-images`，它为 `linux/amd64` 和 `linux/arm64` 构建每个发布映像，将其推送到 `ghcr.io/agent-substrate/substrate/<image>:<tag>`，然后检查两个平台的每个标签是否都命名了刚刚推送的映像。 ko 映像和 `envoy-dataplane`（从其 Dockerfile 与 `docker buildx` 构建）均针对 arm64 进行交叉编译，无需仿真。 
2. 验证映像后，`draft` 作业将使用 `ate-setup publish release-binaries` 构建 `kubectl-ate` 二进制文件，然后运行 ​​[`hack/release/draft-release.sh`](../../hack/release/draft-release.sh)，这会创建草稿版本，并将二进制文件附加到其中。这些注释涵盖了自上一个 `vX.Y.Z` 版本以来的所有更改，说明发布映像的发布位置并链接到下面的列表，给出安装它们的命令，给出检查和安装 `kubectl-ate` 的步骤，并以提交者列表结尾。候选版本被标记为预发行版。
如果 `images` 作业或二进制构建失败，则不会创建草稿。如果附加二进制文件失败，则草稿将在没有它们的情况下存在。无论哪种方式，请修复原因并使用标签作为输入从“操作”选项卡再次运行工作流。
2.编辑草稿：
 - 在顶部写下摘要。 
- 重写每个重大更改及其升级步骤。 
- （可选）将功能部分分组到一个 `## Features` 标题下。 
- 删除用户不需要的其他更改条目，并移动位于错误部分的条目。
3. 发布版本。
如果工作流未运行，请从“操作”选项卡启动它并使用标签作为输入，或者使用对存储库具有写访问权限的经过身份验证的 `gh` 运行脚本：
```sh
hack/release/draft-release.sh --dry-run v0.3.0   # print the notes only
hack/release/draft-release.sh v0.3.0             # create the draft
```

该脚本永远不会修改已经存在的版本。
要在标记之前预览注释，请使用您计划推送的标签运行试运行。如果该标签尚不存在，则注释将在您的克隆中运行到 `origin/main`，该克隆必须已位于存储库中。
## 发布图像
A release publishes `ate-idp-server`, `ateapi`, `atecontroller`, `atelet`, `atenet`, `ateworker-gvisor`, `ateworker-microvm`, `kubernetes-secrets` (the Kubernetes Secrets credential provider), `objectstore-plugin`, and `podcertcontroller` (`images.ReleaseComponents` in [`cmd/ate-setup/internal/images`](../../cmd/ate-setup/internal/images/images.go)), plus `envoy-dataplane` from [`cmd/dataplane/envoy`](../../cmd/dataplane/envoy), as `ghcr.io/agent-substrate/substrate/<image>:<tag>`. The object storage plugin ships with releases until it moves out of this repository.

这两个列表都是 `images.go` 中的允许列表：`released` 用于 ko 映像，`releasedDockerfiles` 用于从 Dockerfile 构建的映像。在拉取请求将新图像添加到那里之前，不会发布新图像，因此发布图像始终是明确的、经过审查的更改。
它省略了演示和基准测试假货，仅在需要时安装才会部署。需要它们的安装必须从另一个注册表中获取它们，或者从源代码构建它们。 `ate-setup --image-repo` 像其他任何图像一样查找这些图像；如果缺少一个，则会出现错误，表明版本不发布它。
以 `vX.Y.Z` 开头的标签启动工作流程。 `ate-setup` 在构建之前拒绝任何不是 `vX.Y.Z` 或 `vX.Y.Z-PRERELEASE` 的版本，因此像 `v1.2.3foo` 这样的标签不会发布任何内容。
只有 `agent-substrate/substrate` 发布图像。在分叉中，会跳过 `images` 作业，因为 GitHub 向分叉所有者收取包存储费用，并且在没有它们的情况下创建草稿。
如果两个平台上的标签的每个图像都已存在，则重新运行不会生成任何内容。运行失败留下的不完整集将被完全重建。要重建和替换完整的集合，请在选中 `overwrite` 的情况下手动运行工作流程。替换图像会更改其摘要，因此一旦标签具有已发布（非草稿）版本，无论有或没有 `overwrite`，`images` 作业都不会发布任何内容并失败。
要测试映像构建而不发布任何内容（例如在分支中），请在选中 `dry_run_images` 的情况下手动运行工作流程。图像被推送到仅存在于作业内部的注册表并在那里进行检查。没有创建草稿。
GitHub creates a new package as private. After the first release that adds an image, an owner of the `agent-substrate` organization must make the package public in its package settings, otherwise `ate-setup --image-repo` cannot read it without credentials.

要手动发布图像，请检查干净克隆中的标签，使用 `docker login` 登录注册表，然后运行：
```sh
VERSION=v0.3.0 KO_DEFAULTPLATFORMS=linux/amd64,linux/arm64 \
  go run ./cmd/ate-setup publish release-images --ko-docker-repo <registry path>
```

图像是从工作树构建的，因此它必须包含标签而没有其他内容。构建需要 Go、`ko`（`ate-setup` 从 `hack/tools/ko` 运行）和 `docker buildx`（用于 `envoy-dataplane`）。多平台推送需要一个支持它的构建器，比如用`docker buildx create --driver docker-container --use`制作的构建器；默认的 `docker` 驱动程序仅通过 containerd 映像存储支持它。
## 发布二进制文件
The `draft` job attaches `kubectl-ate` for `linux/amd64`, `linux/arm64`, `darwin/amd64`, and `darwin/arm64`, as raw binaries named `kubectl-ate-<os>-<arch>`, each with a `<name>.sha256` file. There is no Windows build. The binaries are static (`CGO_ENABLED=0`) and stamped with the tag, the commit, and the commit time, which `kubectl ate --version` prints.

仅 `agent-substrate/substrate` 附加二进制文件；叉子的吃水没有。仅当版本仍为草稿时，重新运行才会替换二进制文件。
To check and install one:

```sh
shasum -a 256 -c kubectl-ate-linux-amd64.sha256
install -m 0755 kubectl-ate-linux-amd64 ~/.local/bin/kubectl-ate
```

要手动构建它们，请检查干净克隆中的标签并运行：
```sh
VERSION=v0.3.0 go run ./cmd/ate-setup publish release-binaries
```
