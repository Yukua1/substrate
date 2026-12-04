# 阿特网
atenet 是一个用于所有网络功能的组合守护进程。
* 用于编程 ATE 分辨率的 Envoy 控制平面。 `atenet router`
为了方便原型设计，它被构建为单个二进制文件。
## 集群部署
###路由器
（注意：此部署模型将 Envoy 数据平面与路由器结合在一起。这将
将来可能会被拆分以获得更好的可扩展性。）
* `atenet router` 将作为部署和服务进行部署
* 部署将包含：
 *特使
 * 互联网路由器
* 服务将公开：
 * Envoy 端口 443 用于普通入口流量，加上专用端口
 用于任意端口入口的 CONNECT 端口 (8444)：客户端
 使用 HTTP 到达 Actor 上除默认端口 (80) 之外的端口
 `CONNECT` 请求命名端口的权限。仅 HTTP(S) 流量
 现在支持通过隧道，而不是原始 TCP。
* 上游：Envoy 的 `ORIGINAL_DST` actor 集群拨打 actor 的 in-worker
 `atunnel` 入口服务器通过 mTLS 位于工作单元 pod 的端口 443 上，使用
 地址 `atenet router` 的 ext_proc 解析为动态元数据而不是
 比标题。不过，`atunnel` 无法直接读取该元数据 - 它是
 Worker Pod 上的一个单独进程，不是 Envoy 的一部分——因此端口
 到达参与者本身（其默认端口，或任意端口）
 CONNECT）仍然作为真正的标题行进，`TargetPortHeader` 在 `internal/atunnel/ingress` 中。 
`ate-target-actor: <atespace>/<actor>` 独立识别 Actor
 `:authority`/`Host`。
* 终止：路由器在 SIGTERM 上优雅地耗尽（就绪翻转 →
 端点传播 → Envoy admin-API 消耗 → ext_proc 消耗），以及
 Envoy 容器的 `preStop` 钩子等待路由器的排空完成
 pod 共享的 emptyDir 上的标记 — 因此建立连接并停放
 请求完成而不是重置。整个序列必须符合
 `terminationGracePeriodSeconds`（参见清单注释）。升级
 将路由器作为普通的部署更新进行滚动（请参阅
 [文档/指南/upgrade.md](../../docs/guides/upgrade.md))。排水管让每个旧豆荚
 请求完成，但在排空后约 15 秒仍打开一个请求
 开始，即被剪切。
RBAC 权限：
* 在 ate 系统 EndpointSlices 上获取、列出、观看
## 测试
使用 `go test ./cmd/atenet/...` 运行包测试。集群端到端
测试使用共享的 `hack/run-e2e.sh` 运行程序。