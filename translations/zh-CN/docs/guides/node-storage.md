---
title: "Node Storage"
linkTitle: "Node Storage"
weight: 11
docsite: false
description: >
  Where atelet keeps node-local state, and how to give snapshot I/O its own disk.
---
# 节点存储
atelet 和工作人员将节点本地状态保持在 `/var/lib/ate` 下。除了
下面的快照目录，它的布局是一个实现细节，请
不要依赖它。
## 专用快照存储
快照暂存位于 `/var/lib/ate/snapshots` 下。默认情况下共享
节点的启动磁盘，因此大量的来宾磁盘写入会减慢检查点速度并
恢复。为了避免这种情况，您可以在那里安装专用磁盘：
- 在节点上运行任何参与者之前安装它。一个安装在人口稠密的地方
 目录隐藏已有的快照。
- 使用挂载而不是符号链接，因为工作单元只能看到 `/var/lib/ate`。
- 将 `/var/lib/ate/actors` 保留在与 `/var/lib/ate` 相同的文件系统上。 
atelet 在启动时检查这一点。
- 共享快照缓存保留在启动磁盘上，因此 gVisor 从
 共享快照复制缓存的文件而不是硬链接它们。