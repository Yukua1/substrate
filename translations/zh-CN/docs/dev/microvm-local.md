# 本地运行 microVM 运行时
microVM 沙箱类（`ateworker-microvm`：Cloud Hypervisor 上的 Kata 来宾）
需要 `/dev/kvm`，与默认的 gVisor 相比，这需要一些额外的设置
路径。本指南仅涵盖这个增量：获取支持 KVM 的 Docker
环境 — 在 Linux 上，或在 Apple Silicon macOS 上，通过
[Lima](https://lima-vm.io/) — 然后运行 microVM 计数器演示并
验证来宾内存快照往返。
## 先决条件
完成
[快速入门（开发）](../../README.md#quickstart-development) 中
首先自述文件 - 它涵盖了基本工具和默认 (gVisor) 路径
指南建立在。有关运行时的背景，请参阅
[架构.md](../concepts/architecture.md)。
`microvm` 运行时 (`cmd/ateworker-microvm`) 在以下位置获取其来宾工具链：
运行时而不是将 Kata 烘焙到工作映像中。每个演员容器的
rootfs 是只读下层（OCI 映像，服务于来宾系统）的覆盖层
通过 `virtiofsd` 的 virtio-fs）和来宾 tmpfs 上的可写上部，因此
资产集每个架构有四个文件（`amd64` 和 `arm64`）：
- `cloud-hypervisor` — VMM 二进制文件（来自其版本）
- `virtiofsd` — 为只读下层提供服务的 virtio-fs 守护进程（来自 `kata-static`）
- `vmlinux` — 来宾内核（来自 `kata-static`）
- `rootfs.img` — 来宾 rootfs 映像（来自 `kata-static`）
`go run ./cmd/ate-setup deploy ate-system`（和 `deploy sandboxconfig`）
将来宾资产组装成 `bin/microvm-assets/<arch>/`（主机
种类上的架构，以及非种类上的 `amd64` 和 `arm64`），验证
他们针对 `manifests/ate-install/sandboxconfig-microvm.yaml.tmpl` 的 SHA-256 摘要，
将它们暂存在 `microvm-assets/<arch>/<sha256>` 下的集群对象存储中
（同类上的共享 `rustfs` 存储桶，以及 GKE 上的 `<BUCKET_NAME>-assets`，是唯一的
存储桶substrate-gke的`setup-gcp`让节点读取），并应用集群范围的`microvm`
`SandboxConfig`。资产不得存储在快照位置（
ActorTemplate 的 `snapshotConfig.location` 后面是 `/atespaces/`），作为
节点的对象存储插件拒绝将任何东西作为资产提供。
## 选项 A：带有 KVM 的 Linux 主机
适用于裸机 Linux 或任何启用了嵌套虚拟化的云虚拟机
（例如具有嵌套 virt 的 GCE N4/N4D 实例，或其他云上的等效实例）。
### 1. 验证KVM
```sh
ls -la /dev/kvm
# Expected: crw-rw---- 1 root kvm 10, 232 ... /dev/kvm

grep -cE '(vmx|svm)' /proc/cpuinfo   # >0 means CPU virt support (x86)
```

`hack/create-kind-cluster.sh` 通过运行根容器来探测 KVM
`--device /dev/kvm`，开箱即用，具有标准（rootful）
Docker 安装。使用 **rootless Docker** 容器的根目录被重新映射到
您的用户，因此探测失败并显示 `permission denied` — 使用 rootful Docker
相反，或者使用 `sudo chmod 666 /dev/kvm` 打开设备。
### 2.创建集群
```sh
./hack/create-kind-cluster.sh
# Look for: "/dev/kvm found: microVM (kata + cloud-hypervisor) support will be enabled."
```

一旦控制平面启动，atelet 就会在每个支持 KVM 的设备上通告该设备
节点，这是放置 microVM 工作线程的地方：
```sh
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.capacity.ate\.dev/kvm}{"\n"}{end}'
```

### 3. 运行 microVM 演示
```sh
go run ./cmd/ate-setup --kind deploy ate-system --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client
go run ./cmd/ate-setup --kind deploy demo counter-microvm
```

`deploy ate-system` 为主机组装来宾运行时资产
如果 `bin/microvm-assets/<arch>/` 下尚未存在架构，则阶段
将它们放入集群内的 rustfs 存储桶中，并应用集群范围的 `microvm`
`SandboxConfig`。 `deploy demo counter-microvm` 然后部署演示工作线程
池+模板。
### 4. 验证
```sh
kubectl get pods -n ate-demo-counter-microvm
kubectl get workerpools -A
kubectl ate get actor-templates -a ate-demo-counter-microvm
```

预期的：
```
NAMESPACE                  NAME                                 DESIRED  READY  AVAILABLE
ate-demo-counter-microvm   workerpool.ate.dev/counter-microvm   1        1      1

ATESPACE                   NAME              GOLDEN TAG                             ERROR   AGE
ate-demo-counter-microvm   counter-microvm   b9f6bd93-3c5a-4b64-9d5e-2f8a1c7d0e42           1m
```

一旦 GOLDEN TAG 列非空（
值是 UUID）； ERROR 表示黄金构建失败，`-o yaml` 显示
完整的错误消息。没有错误的空黄金标签意味着
黄金构建——完整的来宾启动加上检查点——仍在运行。
## 选项 B：通过 Lima 的 Apple Silicon macOS
Lima 可以通过**嵌套虚拟化**运行 Linux VM，将 `/dev/kvm` 暴露给
虚拟机内的 Docker（以及类型节点）。这是一个广为人知的
路径 — Substrate 的大部分开发都是通过 limactl 在 macOS 上进行的。
> [!重要]
> 苹果的虚拟化框架
> [仅在 M3 及更高版本上支持嵌套虚拟化](https://developer.apple.com/documentation/virtualization/vzgenericplatformconfiguration/isnestedvirtualizationsupported)
> — 在早期的 Apple Silicon (M1/M2) 上，Lima 失败了
> `[hostagent] Starting VZ ... FATA exiting`。回退到选项 A
> Linux 主机。
### 1. 安装 Lima 和 Docker CLI
```sh
brew install lima docker
```

### 2. 使用嵌套虚拟化启动 Lima
启动具有嵌套虚拟化和可写主挂载的 `docker-rootful` 模板：
```sh
limactl start --name=docker-nested template:docker-rootful --cpus=8 --memory=16 --nested-virt --mount-writable
```

如果提示编辑配置，请验证它至少包括：
```yaml
cpus: 8
memory: "16GiB"
nestedVirtualization: true
networks:
  - vzNAT: true
mounts:
  - location: "~"
    writable: true
```

可写的家庭安装让 kind/ko 工作流程写入您的结帐中，
8 个 CPU / 16 GiB 是控制平面加 microVM 的舒适底板
worker，`vzNAT` 提供 vz VM 类型下的 VM 出站网络。
在 `arm64`（`amd64` 不受影响）上，Linux 6.19 及更高版本清除活动状态
当在虚拟机退出时折叠列表寄存器（上游提交）时，GICv3 LPI
`73c9726975af`）。嵌套虚拟化下，L2 microVM 中的硬件 EOI
然后，来宾使 `ICH_AP1R0_EL2` 中的中断优先级处于活动状态并阻止
随后的 `virtio` 中断。启用 `kvm-arm.vgic_v3_group1_trap=1`
Lima 客户内核，因此 L1 KVM 捕获第 1 组 EOI 写入并清除活动
软件优先级：
```sh
limactl shell docker-nested sudo tee /etc/default/grub.d/99-vgic-trap.cfg <<'EOF'
GRUB_CMDLINE_LINUX_DEFAULT="${GRUB_CMDLINE_LINUX_DEFAULT:-} kvm-arm.vgic_v3_group1_trap=1"
EOF
limactl shell docker-nested sudo update-grub
limactl stop docker-nested
limactl start docker-nested
```

### 3. 将 Docker CLI 指向 Lima 并启动所有内容（在 macOS 上）
```sh
export DOCKER_HOST="unix://${HOME}/.lima/docker-nested/sock/docker.sock"
echo 'export DOCKER_HOST="unix://${HOME}/.lima/docker-nested/sock/docker.sock"' >> ~/.zprofile

cd <your substrate checkout>

./hack/create-kind-cluster.sh
go run ./cmd/ate-setup --kind deploy ate-system --credential-provider='{"name":"k8s.io"}' \
  --ingress-allowed-spiffe-ids=spiffe://cluster.local/ns/ate-system/sa/atenet-client
go run ./cmd/ate-setup --kind deploy demo counter-microvm
```

`deploy ate-system` 的第一次运行下载来宾运行时
将它们释放并提取到`bin/microvm-assets/<arch>/`中；后来
当版本标记和 SHA-256 摘要匹配时，运行重用该目录。
按照选项 A 第 4 步进行验证。
## 尝试一下
接下来，从 `counter-microvm` 模板创建一个 actor，进入 RAM
计数器，然后暂停并恢复它并确认计数继续 - 证明
来宾内存快照往返。流程与以下相同
[README 快速入门](../../README.md#quickstart-development)，只需使用
微虚拟机模板；看到
[反演示的microVM步骤](../../demos/counter/README.md#1-build-and-deploy)
为背景。请注意，演员模板在
验证步骤已经端到端地执行了运行时——黄金快照
需要完整的来宾引导和检查点。
## 故障排除
|症状|根本原因|修复 |
|---|---|---|
| `/dev/kvm: permission denied` 期间实物KVM探针| Rootless Docker：探测容器的根被重新映射到您的用户，该用户无法打开设备（`660 root:kvm`） |在 `./hack/create-kind-cluster.sh` 之前使用 rootful Docker，或 `sudo chmod 666 /dev/kvm` |
|利马：M1/M2 上的 `[hostagent] Starting VZ ... FATA exiting` | Apple 的虚拟化框架仅在 M3 及更高版本上支持嵌套虚拟化 |使用 M3+ Mac 或 Linux/KVM 主机（选项 A）|
| MicroVM 黄金构建或 actor 启动在 arm64 Linux 6.19+ 上挂起 | L1 KVM 在 VM 退出时丢弃 LPI 活动状态，从而阻止嵌套来宾中的 `virtio` 中断 |将 `kvm-arm.vgic_v3_group1_trap=1` 添加到 Lima VM 内核命令行并重新启动（选项 B，步骤 2） |