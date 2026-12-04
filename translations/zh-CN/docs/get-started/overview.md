---
title: "Overview"
linkTitle: "Overview"
weight: 1
aliases:
  - "/docs/overview/"
description: >
  A high-density, low-latency execution runtime for stateful agent workloads.
---
# 概述
**Agent Substrate** 是一个默认安全的代理执行运行时，旨在以比标准容器运行时**高 10 倍的密度**运行数百万个有状态沙箱。自治代理在其生命周期的大部分时间里都在等待用户输入、模型响应或外部事件； Substrate 在这些空闲期间回收计算，而不会丢失会话状态。
Substrate 将 **Actor**（有状态代理或工作负载实例）与 **Worker**（`WorkerPool` 中的预热沙箱）解耦。空闲参与者被检查到对象存储并从计算中驱逐；当请求到达路由器时，控制平面会分配一个就绪的工作线程，节点级管理程序会在 **500 毫秒**内恢复参与者的完整内存和文件系统状态，从而使 Kubernetes 控制平面脱离关键路径。
<figure class="as-diagram-card as-overview-arch">
 <div class="as-diagram-card__top">
 <span class="mono as-diagram-card__label">Agent基板平台(ate-system)</span>
 <span class="as-diagram-card__meta">顶级心智模型·控制平面、atelet&amp;工作单元</span>
 </div>
 <div class="as-diagram-card__row">
 <div class="as-diagram-node as-diagram-node--blue">
 <span class="as-diagram-node__tag as-diagram-node__tag--blue">Agent 基板控制与控制数据平面</span>
 <span class="mono as-diagram-node__title">ate-api-服务器 +atenet</span>
 <span class="mono as-diagram-node__sub">Atespace 注册表 · 路由 ate-target-actor · 调度数百万 Actors</span>
 </div>
 <div class="as-diagram-edge">
 <span class="mono as-diagram-edge__label">分配&amp;唤醒</span>
 <div class="as-diagram-edge__line"></div>
 </div>
 <div class="as-diagram-node as-diagram-node--highlight">
 <span class="as-diagram-node__tag as-diagram-node__tag--green">Kubernetes 节点 DaemonSet</span>
 <span class="mono as-diagram-node__title">atelet（节点管理器）</span>
 <span class="mono as-diagram-node__sub">streams GCS/S3 快照·驱动器检查点和驱动器检查点恢复（<500ms）</span>
 </div>
 <div class="as-diagram-edge">
 <span class="mono as-diagram-edge__label">gRPC 到 pod</span>
 <div class="as-diagram-edge__line"></div>
 </div>
 <div class="as-diagram-node as-diagram-node--stack">
 <span class="as-diagram-node__tag">预热工作单元（WorkerPool）</span>
 <span class="mono as-diagram-node__title">Worker（ateworker + 沙箱）</span>
 <span class="mono as-diagram-node__sub">ateworker · 隧道 mTLS · microVM / gVisor 托管 Actor</span>
 </div>
 </div>
 <figcaption class="as-diagram-card__caption">
 <span>Agent Substrate、<code>atelet</code> 和 <code>Worker</code> 如何交互 — 空闲参与者休眠到快照存储并根据需要恢复到任何热工作沙箱中。</span>
 <a href="../concepts/architecture.md">阅读完整架构→</a>
 </figcaption>
</figure>
* **核心平台术语概览：** 每个参与者都位于 `atespace` (`<atespace>/<actor>`) 中，流量通过 `atenet-router` 进入，节点监督和快照流由 `atelet` 处理，每个热 `Worker` 内的沙箱执行由 `ateworker`（跨二进制文件和 CRD 的内部前缀 `ate`）管理。请参阅 **[术语表](../reference/glossary.md)** 了解完整定义。
* **与框架无关：** 在零信任沙箱内运行标准 OCI 容器 - 支持 ADK、LangChain、Hermes、OpenClaw、MCP 服务器和开箱即用的有状态编码环境。
* **准备好尝试了吗？** 直接跳转到 **[快速入门](quickstart.md)** 在 [kind](https://kind.sigs.k8s.io/) 上本地启动您的第一个 Actor，按照 **[GKE 安装指南](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate)** 在 Google Kubernetes Engine 上部署，或探索 **[架构](../concepts/architecture.md)**。