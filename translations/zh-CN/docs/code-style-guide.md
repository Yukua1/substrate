---
docsite: false
---
# 代码风格指南
此存储库的 Go 约定 - 为人类和编码代理编写
一样。 [API 风格指南](api-style-guide.md) 控制原型表面；
本文档管理其背后的 Go 代码。存储库布局包括
[代码布局](dev/code-layout.md)。
基线为 [Effective Go](https://go.dev/doc/effective_go)，
[Google Go 风格指南](https://google.github.io/styleguide/go/) 和 `gofmt`。
本文档仅记录特定于该项目的决策。
## Proto 字段访问：检查存在，不要默认它
生成的吸气剂（例如 `req.GetActor().GetName()`）在任何情况下返回零值
链中的消息为零。这既方便又危险：必需
调用者忘记设置的静默消息变为 `""`，并且 bug 浮出水面
远离其原因。
- getter 链绝不能代替存在检查。每当一片田野
 代码中此时需要，明确检查它并大声失败：
 `INVALID_ARGUMENT` 在 API 边界，一个真正的错误（不是猜测的零
 值）在别处。
- 一旦边界已验证存在，下游的吸气剂就可以了
 可选消息的受保护形式：
  
```go
  if wass := worker.Assignment; wass != nil {
      // Fields of wass were validated on write; use them directly.
  }
  
```

- 缺少一组一起设置和清除的字段
 由零消息（`worker.Assignment == nil`）表示，从不通过探测
 其内部的标量场为零值。
## 测试
- 仅标准库 `testing` — 无断言或模拟框架。
- 带有 `t.Run` 子测试的表驱动测试是默认形状。
- 更喜欢真实的测试实现（如果存在）：用于存储的 PostgreSQL 测试装置，用于存储的 `envtest`
 Kubernetes API。使用`t.Cleanup`释放资源。
- 跳过缺少先决条件的测试必须在 CI 中失败 -
 跳过的测试和通过的测试是相同的退出代码。解决严格性
 通过命名谓词（`dockerenv.Required()`），并证明严格
 合并前分支为红色。参见
 [CI 失败关闭先决条件](dev/best-practices/ci-fail-closed.md)。
## 待办事项
推迟的决策在代码中记录为 `TODO(<issue-number>): ...`，放置在
最终必须做出决定。