# Envoy 数据平面图像
此目录包含 Agent Substrate 的 `atenet-router` 和 `atenet-egress` 网关使用的 Envoy 数据平面容器映像 (`envoy-dataplane`) 的构建定义和自定义扩展。
## 目录内容
```
cmd/dataplane/envoy/
├── Dockerfile                       # Multi-stage build for the Envoy dataplane image
└── dynamic-modules/
    ├── Cargo.toml                   # Rust Cargo workspace manifest
    └── egress-policy/               # Rust Envoy Dynamic Module for egress policy enforcement
```

- **`Dockerfile`**：多阶段容器构建：
 1. 在 `rust:bookworm` 构建器阶段将 Rust 动态模块 (`envoy-substrate-egress-policy`) 编译为共享库 (`libenvoy_substrate_egress_policy.so`)。 
2、将编译好的`.so`打包到`/usr/local/lib/libenvoy_substrate_egress_policy.so`下的`envoyproxy/envoy:v1.39.5`运行时镜像中，并设置`ENVOY_DYNAMIC_MODULES_SEARCH_PATH=/usr/local/lib`。
- **`dynamic-modules/egress-policy/`**：使用 Envoy 动态模块 SDK (`envoy-proxy-dynamic-modules-rust-sdk`) 的 Rust 箱，它实现了用于 Substrate 出口策略评估的自定义 Envoy 侦听器过滤器。有关特定于模块的构建、测试和 Envoy 配置详细信息，请参阅 [`dynamic-modules/egress-policy/README.md`](dynamic-modules/egress-policy/README.md)。
## 构建和部署
在从源构建期间，`ate-setup` 通过 `docker buildx` 从此目录构建映像，将其推送到 `$KO_DOCKER_REPO/envoy-dataplane`，其解析的摘要将替换路由器和出口清单中的 `${ENVOY_DATAPLANE_IMAGE}` 占位符（`manifests/ate-install/atenet-router.yaml`、`manifests/ate-install/atenet-egress.yaml`）。
预构建安装 (`ate-setup deploy --image-repo REPO --image-tag TAG`) 不会构建任何内容，而是引脚 `REPO/envoy-dataplane:TAG`，因此 `REPO` 必须保留它。发布将其与其他图像一起发布在那里；请参阅 [`docs/dev/releasing.md`](../../../docs/dev/releasing.md#release-images)。
该映像的目标平台与 ko 映像相同：`KO_DEFAULTPLATFORMS`，或者 `.ko.yaml` 中的 `defaultPlatforms`（linux/amd64 和 linux/arm64），或者 `linux/amd64`。构建器阶段在构建机器的平台上运行并交叉编译 Rust 模块，因此构建另一个架构不需要 QEMU。
要在本地构建映像而不推送它：
```bash
docker buildx build -t envoy-dataplane cmd/dataplane/envoy
```
