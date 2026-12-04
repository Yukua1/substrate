---
title: "Sandbox Classes"
linkTitle: "Sandbox Classes"
weight: 6
description: >
  How the gvisor and microvm sandbox classes differ in sizing, capabilities, and snapshots.
---
# 沙箱类
每个 [`WorkerPool`](api-guide.md#1-workerpool-the-physical-capacity) 运行一个沙箱类，在 `spec.sandboxClasses[].name` 中设置：`gvisor` (`ateworker-gvisor`) 或 `microvm` (`ateworker-microvm`)。该池解析该类的集群范围的 [`SandboxConfig`](api-guide.md#3-sandboxconfig-the-sandbox-itself)。
[`ActorTemplate`](api-guide.md#2-actortemplate-the-workload-blueprint) 通过 `workerSelector` 结合演员自己的 `worker_selector` 选择符合条件的池。如果没有快照的 Actor 的选择器与两个类的池都匹配，则它可以从任一类开始。它的第一个快照记录了 `sandboxRuntime` 中的类。以后的每次恢复，无论保真度如何，都在该类的工作线程上运行。从模板的黄金快照或 `sourceTag` 创建的新 Actor 从该快照开始，因此它在拍摄快照的类上运行。
## 差异总结
|面积 | `gvisor` (`ateworker-gvisor`) | `microvm` (`ateworker-microvm`) |
| :--- | :--- | :--- |
|隔离|用户空间内核（`runsc`）| KVM 来宾（[Cloud Hypervisor](https://www.cloudhypervisor.org/) 上的[Kata Containers](https://katacontainers.io/)）|
|节点要求|标准Linux节点|具有 `/dev/kvm` 的 Linux 节点，请求作为 `ate.dev/kvm` 设备资源 |
|报告的 CPU 数量 | `max(2, ceil(cpuMillicores / 1000))`，沙箱最多可以使用的CPU | `max(1, ceil(cpuMillicores / 1000))` |
| CPU 限制执行 |在沙箱上托管 cgroup v2 `cpu.max` |来宾 vCPU 计数，加上 VMM 和 `virtiofsd` 上的主机 cgroup v2 `cpu.max` |
|最低 `limits.memoryBytes` |工人没有强制执行 | `128 MiB`（`134217728` 字节）|
|每个容器的限制 (`containers[].resources.limits`) |在 API 中接受，在运行时忽略 |通过来宾 cgroup 强制执行（`cpuMillicores` 下限为 10）|
| `VOLUMES` 和 `ROOTFS` 快照格式 | `runsc` 文件系统检查点捆绑包（`fs/`、`rootfs/`）|主机目录的 Tar 档案 |
## CPU Count and Throttling

Actor 的 CPU 大小来自其 `ActorTemplate` 上的 `resources.limits.cpuMillicores`：
- **gVisor (`gvisor`)：** `ateworker-gvisor` 从 `cpuMillicores` 设置沙箱的 cgroup v2 `cpu.max` 配额，并将 `--cpu-num-from-quota` 传递到 `runsc`。 `runsc` 将配额四舍五入到整个 CPU，最少为 2，并且永远不会报告超出沙箱可以使用的 CPU 数量。具有 `cpuMillicores: 500` 或 `1000` 的参与者会看到 2 个 CPU，并且主机内核将其限制在其配额内。
- **MicroVM (`microvm`)：** `ateworker-microvm` 将 Cloud Hypervisor `BootVcpus` 和 `MaxVcpus` 设置为 `ceil(cpuMillicores / 1000)`，最小值为 1。它还使用主机 cgroup v2 `cpu.max` 将 VMM 和 `virtiofsd` 限制在 `cpuMillicores`。具有 `cpuMillicores: 500` 的 Actor 使用 1 个 vCPU 启动，并获得一半的 CPU 主机时间。
## 内存大小
An actor's memory size comes from `resources.limits.memoryBytes` on its `ActorTemplate`:

- **gVisor (`gvisor`):** `memoryBytes` 设置沙箱 cgroup 内存限制和 Sentry 报告的总内存。
- **MicroVM (`microvm`)：** `memoryBytes` 设置访客 RAM 大小，并且必须至少为 `128 MiB`。 VMM 和 `virtiofsd` 开销计入 `memoryBytes` 之上的工作线程容量。 `MEMORY` 恢复重复使用快照中记录的来宾 RAM 和 vCPU 计数。
## 每个容器的资源限制
容器可以声明可选的 `containers[].resources.limits`（`cpuMillicores` 和 `memoryBytes`）：
- **gVisor (`gvisor`)：** 一个 Sentry 进程运行 actor 中的每个容器 ([google/gvisor#190](https://github.com/google/gvisor/issues/190))。 API 接受每个容器的限制，并且 gVisor 仅强制执行参与者的 `resources.limits`。
- **MicroVM (`microvm`)：** 来宾在其自己的 cgroup 中强制实施每个容器的限制。 Substrate 将 `cpuMillicores` 限制提高到 10 到 10 以下。超过其内存限制的容器会自行被 OOM 终止，而 actor 中的同级容器继续运行。
请参阅 API 指南中的[每个容器的限制](api-guide.md#per-container-limits)。
## 系统安装（`/dev/shm` 和 `/tmp`）
每个容器在 `/dev/shm`（`64 MiB`，模式 `1777`、`noexec`）和 `/tmp`（模式 `1777`）处都有自己的 `tmpfs`。 `/tmp` 在 `gvisor` 上最多保留 `limits.memoryBytes` 的一半，在 `microvm` 上最多保留一半的可用客户 RAM (`MemTotal`)。 `/tmp` 安装隐藏了图像在 `/tmp` 中的所有文件。任一路径上的卷都取代了 `tmpfs`。这些 `tmpfs` 安装中的文件会计入 actor 的内存限制。它们位于容器的 rootfs 覆盖层之外，因此 `MEMORY` 快照将它们保留下来，而 `ROOTFS` 快照则以它们为空。
这两个沙箱类都不会在 `/run` 上安装任何内容。与 containerd 一样，`/run` 是容器 rootfs 覆盖层的一部分，因此其中的映像文件保持可见，并且 `ROOTFS` 快照保留它们。
卷不能安装在 `/dev`、`/dev/pts`、`/proc` 或 `/sys` 上或下。
## Snapshots (`VOLUMES`, `ROOTFS`, and `MEMORY`)

在这两个类上，`MEMORY` 恢复更喜欢提供与快照的 `sandboxRuntime` 兼容的运行时的工作线程。如果这些工作线程都没有空间，则持久快照会在同一类的任何符合条件的工作线程上恢复其 `ROOTFS` 状态，并在该工作线程的默认运行时下冷启动。请参阅[快照存储布局](api-guide.md#snapshot-storage-layout)中的`sandboxRuntime`。
`VOLUMES` 和 `ROOTFS` 状态的存储方式因类别而异：
- **gVisor (`gvisor`)：** `durableDir` 卷和容器 rootfs 覆盖位于 Sentry 的内部文件系统内。 `runsc` 将它们作为文件系统检查点包保存在快照的 `fs/` 和 `rootfs/` 目录中。 `VOLUMES` 或 `ROOTFS` 恢复使用工作线程的默认 `runsc`，该版本可能与编写捆绑包的版本不同。请参阅[版本倾斜政策](version-skew-policy.md#sandboxconfig)。
- **MicroVM (`microvm`)：** 容器 rootfs 上层和 `durableDir` 卷位于主机文件系统上，并通过 `virtio-fs` 共享到来宾中。 `ateworker-microvm` 将它们归档为 tar 文件，每个卷一个，每个容器一个。该格式不取决于来宾内核或云管理程序版本。