# CI 失败关闭前提条件
如何编写一个在缺少依赖项时在本地跳过但失败的测试
在 CI 中。一条代码路径，从环境中解决了严格性。
对应于[代码风格指南](../../code-style-guide.md) § 测试。
## 为什么
需要 Docker、集群或工件目录的测试有三个选项：
| |本地|在 CI |
|---|---|---|
|无处不在的硬故障未经设置无法运行 |正确 |
|到处跳过 |可运行| **绿色没有运行** |
|本地跳过，CI 失败 |可运行|正确 |
跳过和通过是相同的退出代码。一次约 280 个 PostgreSQL 支持的测试
当他们的测试容器无法启动时跳过，包括 2,800 行存储
合同，工作保持绿色。
## 习俗
解决一个命名函数的严格性。 GitHub Actions 设置 `CI=true`。
### 去
参考实现，`cmd/ateapi/internal/store/dockerenv.Required()`：
```go
func Required() bool {
    return os.Getenv("CI") == "true" || os.Getenv("REQUIRE_DOCKER") == "true"
}
```

调用者在其上分支（`storetest.go:187-192`，`atepg/main_test.go:105-110`）：
```go
if containerErr != nil {
    if dockerenv.Required() {
        t.Fatalf("PostgreSQL testcontainer unavailable and required "+
            "(CI or REQUIRE_DOCKER is set): %v", containerErr)
    }
    t.Skipf("PostgreSQL testcontainer unavailable (requires Docker): %v", containerErr)
}
```

两条消息都指出了原因；致命的也说出了导致其致命的原因。
### 猛击
```bash
if [[ -z "${E2E_JUNIT_FILE:-}" && "${CI:-}" == "true" ]]; then
    echo "run-e2e.sh: E2E_JUNIT_FILE must be set when CI=true." >&2
    echo "  Set it to a path unique to this run, e.g." >&2
    echo "    E2E_JUNIT_FILE=\"\${ARTIFACTS}/e2e-gvisor.xml\"" >&2
    exit 1
fi
```

## 规则
1. **一个命名谓词。** `Required()`、`inCI()`。内联`os.Getenv("CI")`
 无法在一处进行审核或更改。
2. **使严格分支可在本地访问。** 将 `CI` 与覆盖配对：
 `REQUIRE_DOCKER=true`，或诸如 junittool 的 `-reject-duplicate` 之类的标志。
3. **失败说明修复方法。** 命名要设置的变量和有效值。 
假设读者以前没有见过这张支票。
4. **永远不要警告而不是失败。** 绿色运行中的警告不会被读取。
## 验证两个分支
默认情况下仅运行许可分支。强制之前的严格分支
合并：
```bash
# Docker precondition, without Docker
sudo systemctl stop docker.socket docker.service
CI=true go test ./cmd/ateapi/internal/store/...          # expect FAIL, not SKIP

# JUnit precondition, unset
CI=true hack/run-e2e.sh ./internal/e2e/suites/example    # expect exit 1

# Duplicate registration
CI=true go -C tools/junittool run . register /tmp/a.xml
CI=true go -C tools/junittool run . register /tmp/a.xml  # expect exit 1
```

产生错误传球的两个陷阱：
- `DOCKER_HOST=/nonexistent` 不会禁用 Docker。测试容器行走
 六源解析链并到达真正的守护进程。
- `systemctl stop docker` 使 `docker.socket` 保持活动状态，这将重新启动
 下次连接时的守护进程。停止两个装置。
## 什么时候不使用这个
- **前提条件应该始终成立。** 缺席是一个错误：到处都会失败。
- **测试可以断言它。** 跳过集群状态通常意味着
 线束中缺少前置条件检查。
- **测试可以创建它需要的东西。** 这样做而不是分支。
## 当前用户
`dockerenv.Required()` 是参考实现。相同的形状在
`hack/run-e2e.sh` 和 `hack/run-root-tests.sh`（JUnit 路径在
CI) 和 `tools/junittool`（在 CI 中重新注册路径是致命的）。
`git grep -n 'CI.*==.*true'` 查找当前集合。不作为维护
库存。