---
title: "Deploying CSI Drivers"
linkTitle: "Deploying CSI Drivers"
weight: 6
status: preview
status_note: >
  External CSI volumes are disabled by default behind the `ExternalVolumes`
  preview gate, and APIs or behavior may change.
description: >
  Deploy CSI drivers for use with Agent Substrate.
---

# 为 Agent Substrate 部署 CSI 驱动程序
本指南介绍如何部署和配置容器存储接口 (CSI) 驱动程序以与 Agent Substrate 配合使用。
> [!重要]
> 外部 CSI 卷是预览功能。启用它们需要使用 `--preview=ExternalVolumes` 运行 Substrate 并在客户端（`kubectl ate --preview` 或 `Ate-Preview-Allowed: true` gRPC 元数据标头）上选择加入。使用详情请参阅[CSI卷](csi-volumes.md)。
在标准 Kubernetes 中，部署 CSI 驱动程序来与异步 sidecar 和 kubelet 交互。 Substrate 直接从其控制平面 (`ateapi`) 和节点守护程序 (`atelet`) 编排存储操作，引入 **CSI 控制器** 和 **CSI 节点守护程序集** 的特定部署和网络要求。
---

## 1. 部署差异概述
|组件|标准 Kubernetes CSI 部署 | Agent Substrate CSI 部署 |
| :--- | :--- | :--- |
| **CSI 控制器通信** |控制器严格侦听 Pod 内的 Unix 域套接字 (`/csi/csi.sock`)。 Sidecars（`csi-provisioner`、`csi-attacher`）监视 `etcd` 并在本地与驾驶员对话。 | Substrate 控制平面 (`ateapi`) 通过集群网络上的 gRPC 直接与 CSI 控制器通信。控制器必须通过 Kubernetes `Service` 通过 TCP 公开。 |
| **控制器身份验证** |无（仅限 Pod 内套接字通信）。 |可选但推荐：通过 Substrate 的 SPIFFE Pod 身份证书和动态 CA 轮换进行身份验证的相互 TLS (mTLS)。 |
| **CSI节点通信** | `kubelet` 与节点插件 Unix 域套接字通信。 | Substrate 的节点守护进程 (`atelet`) 直接连接到 CSI 节点插件 Unix 套接字（通过 `CSIDriverConfig` 发现）。 |
| **节点安装传播** | `kubelet` 管理 `/var/lib/kubelet/pods` 下的安装。 | CSI Node 插件必须使用 `mountPropagation: Bidirectional` 在主机上挂载 Substrate 目标目录（例如 `/var/lib/ate`），以便 `atelet` 可以将它们绑定挂载到 actor 沙箱中。 |
---
## 2. CSI 控制器部署要求
Because Substrate's control plane (`ateapi`) invokes CSI Controller methods directly (`CreateVolume`, `ControllerPublishVolume`, `ControllerUnpublishVolume`, `DeleteVolume`), the CSI Controller's gRPC endpoint must be reachable across the cluster network.

### 暴露控制器端点
标准 CSI 控制器部署可以通过以下两种方式之一进行网络访问和保护：
1. **使用 Envoy 的 TLS Proxy Sidecar（推荐）：** 将 Envoy 反向代理 Sidecar 容器添加到 CSI 控制器部署/StatefulSet。 Envoy 终止来自 `ateapi` 的传入 TLS/mTLS gRPC 连接，并通过 HTTP/2 将请求转发到本地 Unix 域套接字 (`/csi/csi.sock`)。
2. **本机 TCP 端点：** 如果 CSI 驱动程序二进制文件本机支持侦听网络套接字（例如 `--endpoint=tcp://0.0.0.0:<port>`），请将驱动程序容器配置为直接绑定到网络端口。
### 通过 Kubernetes `Service` 公开
创建针对 CSI 控制器 Pod 的 Kubernetes `Service`。这提供了稳定的 DNS 名称和跨控制器副本的负载平衡。
当代理的服务证书来自 Substrate 的 `servicedns.podcert.ate.dev/identity` 签名者时，在控制器 Pod 之前创建 `Service`：它为选择 Pod 的 `Service` 的 `<service>.<namespace>.svc` 名称颁发证书，并拒绝为尚未选择 `Service` 的 Pod 颁发证书。 `Service` 的名称也是 `CSIDriverConfig` 中的 `spec.tls.serverName` 的名称。
### Securing with mTLS and Pod Identity

通过网络公开 CSI 控制器时，应使用相互 TLS (mTLS) 来保护通信。在 [`CSIDriverConfig`](csi-volumes.md#2-dynamic-csi-driver-discovery-csidriverconfig) 资源中，在 `spec.tls` 下配置以下字段：
* `enabled: true`：为 `ateapi` 和 CSI 控制器服务之间的 gRPC 通信启用 TLS/mTLS。如果 `false`（或省略），通信将回退到未加密的明文 gRPC。
* `usePodIdentity: true`：指示 `ateapi` 使用 Substrate 的 SPIFFE Pod Identity 客户端证书 (`/run/podidentity.podcert.ate.dev/credential-bundle.pem`) 进行身份验证，并使用 Substrate 的动态服务 DNS CA 信任捆绑包 (`/run/servicedns.podcert.ate.dev/trust-bundle.pem`) 验证控制器的服务器证书。
* `serverName: <hostname-or-ip>`：指定用于 TLS 证书验证的控制器的预期主题备用名称 (SAN)。当 `enabled` 为 `true` 时需要。
> [!重要]
> **如果 `usePodIdentity` 是 `false` 会发生什么？**
> 目前，当 `spec.tls.enabled` 为 `true` 时，Substrate 需要 `usePodIdentity: true`。如果 `usePodIdentity` 设置为 `false`（或在启用 TLS 时省略），则 `CSIDriverConfig` 资源将被 CRD 验证 (`tls.usePodIdentity must be true when tls.enabled is true; manual certificates are not yet supported`) 拒绝，并且 `ateapi` 将在运行时返回错误。
### Restricting Controller Communication to `ateapi`

由于 CSI 控制器执行特权存储操作（例如创建和删除卷），因此网络访问应仅限于 Substrate 控制平面 (`ateapi`)。这可以通过 Envoy 代理 sidecar 强制执行。
在 Envoy 反向代理 sidecar 中，启用客户端证书验证 (`require_client_certificate: true`) 并使用 Substrate Pod Identity CA (`signerName: podidentity.podcert.ate.dev/identity`) 配置验证上下文。在 `match_typed_subject_alt_names` 中，指定 `ateapi` 的确切 SPIFFE SAN：
```yaml
match_typed_subject_alt_names:
- san_type: URI
  matcher:
    exact: "spiffe://cluster.local/ns/ate-system/sa/ate-api-server"
```
Envoy 将拒绝来自未提供颁发给 `ateapi` 的有效证书的客户端的任何连接。
### 示例：使用 Envoy TLS 代理进行 `csi-nfs` 控制器部署
以下示例演示了使用 **Envoy sidecar 代理** 配置 `csi-nfs-controller` 部署，以终止 mTLS、使用服务 DNS 证书进行身份验证、通过 Pod Identity CA 验证 `ateapi` 的 SPIFFE 身份，以及将 gRPC 流量转发到 `/csi/csi.sock`：
#### 1. Envoy 代理 ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: csi-nfs-envoy-config
  namespace: kube-system
data:
  envoy.yaml: |
    # SDS (used for the TLS certs below) requires a node id and cluster.
    node:
      id: csi-nfs-envoy
      cluster: csi-nfs-envoy
    static_resources:
      listeners:
      - name: grpc_listener
        address:
          socket_address:
            address: 0.0.0.0
            port_value: 10000
        filter_chains:
        - transport_socket:
            name: envoy.transport_sockets.tls
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.DownstreamTlsContext
              require_client_certificate: true
              common_tls_context:
                alpn_protocols:
                - h2
                # Serving cert and trust bundle via filesystem SDS (the
                # sds-*.yaml keys below): watched_directory only works on
                # SDS-delivered secrets.
                tls_certificate_sds_secret_configs:
                - name: servicedns_serving_cert
                  sds_config:
                    resource_api_version: V3
                    path_config_source:
                      path: /etc/envoy/sds-servicedns-cert.yaml
                combined_validation_context:
                  default_validation_context:
                    match_typed_subject_alt_names:
                    - san_type: URI
                      matcher:
                        exact: "spiffe://cluster.local/ns/ate-system/sa/ate-api-server"
                  validation_context_sds_secret_config:
                    name: podidentity_validation_context
                    sds_config:
                      resource_api_version: V3
                      path_config_source:
                        path: /etc/envoy/sds-podidentity-validation.yaml
          filters:
          - name: envoy.filters.network.http_connection_manager
            typed_config:
              "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
              stat_prefix: grpc_csi
              http2_protocol_options: {}
              route_config:
                name: local_route
                virtual_hosts:
                - name: csi_controller
                  domains: ["*"]
                  routes:
                  - match:
                      prefix: "/"
                    route:
                      cluster: csi_unix_socket
              http_filters:
              - name: envoy.filters.http.router
                typed_config:
                  "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
      clusters:
      - name: csi_unix_socket
        connect_timeout: 0.25s
        type: STATIC
        typed_extension_protocol_options:
          envoy.extensions.upstreams.http.v3.HttpProtocolOptions:
            "@type": type.googleapis.com/envoy.extensions.upstreams.http.v3.HttpProtocolOptions
            explicit_http2_config: {}
        load_assignment:
          cluster_name: csi_unix_socket
          endpoints:
          - lb_endpoints:
            - endpoint:
                address:
                  pipe:
                    path: /csi/csi.sock
  # SDS resources referenced by the listener above.
  sds-servicedns-cert.yaml: |
    resources:
    - "@type": type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.Secret
      name: servicedns_serving_cert
      tls_certificate:
        certificate_chain:
          filename: /run/servicedns/credential-bundle.pem
        private_key:
          filename: /run/servicedns/credential-bundle.pem
        watched_directory:
          path: /run/servicedns
  sds-podidentity-validation.yaml: |
    resources:
    - "@type": type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.Secret
      name: podidentity_validation_context
      validation_context:
        trusted_ca:
          filename: /run/podidentity-ca/trust-bundle.pem
        watched_directory:
          path: /run/podidentity-ca
```

> **注意：** `watched_directory` 仅对 SDS 传送的机密生效。将其附加到内联 `tls_certificates` 或 `validation_context` 条目不会执行任何操作：Envoy 在配置加载时读取这些文件一次，因此永远不会选择轮换证书，并且代理最终会提供（或信任）过期的材料。
#### 2. `csi-nfs-controller` 部署中的 Envoy Sidecar
`envoy-proxy` sidecar 与 CSI 驱动程序共享 `socket-dir` (`/csi`)
容器并安装 Envoy 配置 (`envoy-config`)、服务 DNS
服务证书 (`servicedns-certs`) 和 Pod Identity 信任捆绑包
（`podidentity-ca`）。即使 CSI 驱动程序容器本身需要提升
权限（例如[上游 `csi-nfs-controller` 清单](../../hack/third_party/csi-driver-nfs/deploy/csi-nfs-controller.yaml)），
Envoy sidecar 与受限制的 `securityContext` 一起运行
（`allowPrivilegeEscalation: false`、`readOnlyRootFilesystem: true` 以及所有
能力下降）。
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: csi-nfs-controller
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: csi-nfs-controller
  template:
    metadata:
      labels:
        app: csi-nfs-controller
    spec:
      containers:
      # Upstream CSI NFS driver container listening on local Unix socket
      - name: nfs
        image: registry.k8s.io/sig-storage/nfsplugin:v4.13.4
        securityContext:
          privileged: true
        args:
        - "--nodeid=$(NODE_ID)"
        - "--endpoint=unix:///csi/csi.sock"
        env:
        - name: NODE_ID
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        volumeMounts:
        - name: socket-dir
          mountPath: /csi
      # Envoy proxy sidecar terminating mTLS and forwarding to /csi/csi.sock
      - name: envoy-proxy
        image: envoyproxy/envoy:v1.39.5@sha256:8fc594a5d85eb76dca24155cfb9208882406873932b20cf33649a0a611194c43
        command:
        - "/usr/local/bin/envoy"
        args:
        - "-c"
        - "/etc/envoy/envoy.yaml"
        # The proxy needs no privilege, only to be able to connect to the
        # driver's socket, which the nfs container creates root-only.
        securityContext:
          runAsUser: 0
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop: ["ALL"]
        volumeMounts:
        - name: socket-dir
          mountPath: /csi
        - name: envoy-config
          mountPath: /etc/envoy
        - name: servicedns-certs
          mountPath: /run/servicedns
          readOnly: true
        - name: podidentity-ca
          mountPath: /run/podidentity-ca
          readOnly: true
      volumes:
      - name: socket-dir
        emptyDir: {}
      - name: envoy-config
        configMap:
          name: csi-nfs-envoy-config
      - name: servicedns-certs
        projected:
          sources:
          - podCertificate:
              signerName: servicedns.podcert.ate.dev/identity
              keyType: ECDSAP256
              credentialBundlePath: credential-bundle.pem
      - name: podidentity-ca
        projected:
          sources:
          - clusterTrustBundle:
              signerName: podidentity.podcert.ate.dev/identity
              labelSelector:
                matchLabels:
                  podcert.ate.dev/canarying: live
              path: trust-bundle.pem
```

#### 3. 控制器的 Kubernetes `Service`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: csi-nfs-controller
  namespace: kube-system
spec:
  selector:
    app: csi-nfs-controller
  ports:
  - name: grpc
    port: 50052
    targetPort: 10000
```

#### 4.对应`CSIDriverConfig`
```yaml
apiVersion: ate.dev/v1
kind: CSIDriverConfig
metadata:
  name: nfs.csi.k8s.io
spec:
  driverName: nfs.csi.k8s.io
  controllerEndpoint: tcp://csi-nfs-controller.kube-system.svc.cluster.local:50052
  nodeSocketOverride: unix:///var/lib/kubelet/plugins/csi-nfsplugin/csi.sock
  tls:
    enabled: true
    usePodIdentity: true
    # The one DNS name servicednssigner puts in the proxy's certificate is
    # <service>.<namespace>.svc, so that, not the cluster.local form the
    # endpoint dials, is the server name to verify.
    serverName: csi-nfs-controller.kube-system.svc
```

---
## 3. CSI 节点 DaemonSet 挂载要求
CSI 节点插件在每个工作节点上作为 DaemonSet 运行，并在 Actor 恢复时处理 `NodeStageVolume` 和 `NodePublishVolume` 操作。
### 安装传播要求
当 CSI 节点插件挂载外部卷（例如 NFS 共享或格式化块设备）时，会在插件容器内创建文件系统挂载。为了让主机上的 Substrate 节点管理程序 (`atelet`) 和工作线程沙箱 (`ateworker-gvisor`、`ateworker-microvm`) 看到此文件系统挂载，必须满足以下要求：
1. **双向挂载传播 (`mountPropagation: Bidirectional`)：** CSI Node 插件容器中主机 Substrate 目标目录（例如 `/var/lib/ate`）上的卷挂载必须具有 `mountPropagation: Bidirectional`。这可确保容器内 CSI 插件进行的任何挂载都会传播回主机文件系统。
2. **Unix 域套接字可访问性：** CSI 节点插件必须将其 Unix 域套接字放置在 `/var/lib/kubelet/plugins/<driverName>/`（或 `CSIDriverConfig.spec.nodeSocketOverride` 中定义的路径）下，该路径与 `atelet` 共享。
### 示例：`csi-nfs-node` DaemonSet 配置
在 `csi-nfs` 驱动程序部署中（请参阅 [`hack/third_party/csi-driver-nfs/deploy/csi-nfs-node.yaml`](../../hack/third_party/csi-driver-nfs/deploy/csi-nfs-node.yaml) 和 [`hack/setup-csi-nfs-kind.sh`](../../hack/setup-csi-nfs-kind.sh)），DaemonSet 配置为具有到 `/var/lib/ate` 的双向安装传播：
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: csi-nfs-node
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: csi-nfs-node
  template:
    metadata:
      labels:
        app: csi-nfs-node
    spec:
      hostNetwork: true
      dnsPolicy: ClusterFirstWithHostNet
      serviceAccountName: csi-nfs-node-sa
      nodeSelector:
        kubernetes.io/os: linux
      containers:
      - name: nfs
        image: registry.k8s.io/sig-storage/nfsplugin:v4.13.4
        securityContext:
          privileged: true
          capabilities:
            add: ["SYS_ADMIN"]
          allowPrivilegeEscalation: true
        args:
        - "--nodeid=$(NODE_ID)"
        - "--endpoint=unix:///csi/csi.sock"
        env:
        - name: NODE_ID
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        volumeMounts:
        # CSI communication socket shared with host/atelet
        - name: socket-dir
          mountPath: /csi
        # Target directory with bidirectional mount propagation
        - name: ate-base
          mountPath: /var/lib/ate
          mountPropagation: Bidirectional
      volumes:
      - name: socket-dir
        hostPath:
          path: /var/lib/kubelet/plugins/csi-nfsplugin
          type: DirectoryOrCreate
      - name: ate-base
        hostPath:
          path: /var/lib/ate
          type: DirectoryOrCreate
```
