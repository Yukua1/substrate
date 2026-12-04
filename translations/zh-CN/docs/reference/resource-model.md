---
title: "Resource Model"
linkTitle: "Resource Model"
weight: 2
description: >
  The resources Agent Substrate exposes through its gRPC and Kubernetes APIs, and how they relate.
---

# Substrate Resource Model

Substrate exposes resources through two APIs:

- **gRPC API** (`api/ateapi/v1/ateapi.proto`)，由
 Substrate API 服务器。其资源遵循
 [API风格指南](../api-style-guide.md)。
- **Kubernetes API**，通过 `api/infra/k8s/ate/v1` 中的 CRD，用于
 管理计算基础设施。其资源遵循
 [Kubernetes API约定](https://github.com/kubernetes/community/blob/main/contributors/devel/sig-architecture/api-conventions.md)
## 范围和父级
每个资源要么属于整个 Substrate 安装，要么属于一个
单一空间。 **全局**资源，例如 `Atespace` 或 `Worker`，
属于整个 Substrate 安装。 **atespace范围**资源，
例如 `Actor` 或 `Tag`，属于一个 atespace，并且 atespace 保留
他们的资源彼此分开。
有些资源仅作为另一个资源的一部分存在。这些是
**子资源**，它们所属的资源是它们的**父资源**。对于
例如，`EgressPolicy` 是 `Actor` 的一部分。子资源总是
通过其父级到达并在其父级到达时消失。
子资源的父资源也可以是**Global**，代表整个
基板安装。全球不是资源。它是
下面的层次结构。
## 等级制度
```
Global
├── AccessPolicy "default"         subresource (singleton)
├── Atespace
│   ├── AccessPolicy "default"     subresource (singleton)
│   ├── ActorTemplate
│   ├── Actor
│   │   └── EgressPolicy "default" subresource (singleton)
│   └── Tag
└── Worker
    └── ActorAssignment            subresource (one per hosted Actor, managed by Substrate)
```

## 顶级资源
|资源 |范围 |基数 |撰写者 |
| :--- | :--- | :--- | :--- |
| `Atespace` |全球| 0..N |客户|
| `ActorTemplate` |空间 | 0..N |客户|
| `Actor` |空间 | 0..N |客户|
| `Tag` |空间 | 0..N |客户|
| `Worker` |全球| 0..N |基材|
## 子资源
| Subresource | Parent | Cardinality | Written by |
| :--- | :--- | :--- | :--- |
| `EgressPolicy` | `Actor` | 0..1, named `default` | Clients |
| `AccessPolicy` | Global | 0..1, named `default` | Clients |
| `AccessPolicy` | `Atespace` | 0..1, named `default` | Clients |
| `ActorAssignment` | `Worker` | 0..N | Substrate |

## Kubernetes 资源
|客户关系发展 |范围 |
| :--- | :--- |
| `WorkerPool` |命名空间 |
| `SandboxConfig` |集群|
| `CSIDriverConfig` |集群|
## 关系
```mermaid
classDiagram
    namespace kube-apiserver {
        class WorkerPool {
            <<CRD>>
        }
        class SandboxConfig {
            <<CRD>>
        }
        class WorkerPod
    }

    namespace substrate-api-server {
        class Atespace
        class AtespaceAccessPolicy
        class ActorTemplate
        class Actor
        class EgressPolicy
        class Tag
        class Worker
        class ActorAssignment
    }

    Atespace "1" *-- "0..1" AtespaceAccessPolicy
    Atespace "1" o-- "*" ActorTemplate
    Atespace "1" o-- "*" Actor
    Atespace "1" o-- "*" Tag
    Actor "1" *-- "0..1" EgressPolicy
    Worker "1" *-- "*" ActorAssignment
    Actor "*" --> "1" ActorTemplate : actor_template
    Actor "*" --> "0..1" Tag : source_tag
    Tag "*" --> "1" Actor : source_actor
    ActorAssignment "0..1" --> "1" Actor : actor
    ActorTemplate ..> WorkerPool : worker_selector
    WorkerPool ..> SandboxConfig : sandboxClasses
    WorkerPool "1" *-- "*" WorkerPod
    Worker "1" --> "1" WorkerPod
```
