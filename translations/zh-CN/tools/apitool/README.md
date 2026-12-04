# Substrate API 工具 (`apitool`)
`apitool` 是一个 CLI，可自动执行与 Substrate API 相关的任务。
## 用法
```bash
cd tools/apitool
go run . validate
```

`validate` 针对 `ateapi.proto` 运行 `internal/lint` 中的规则，如果有则失败
规则报告未豁免的发现（见下文）。
### 豁免
可以通过 `exemptions.json` 免除调查结果。再生`exemptions.json`
因此它与当前的每个发现完全匹配（例如，在修复某些发现后，或者
在添加您计划豁免的新内容之前），运行：
```bash
go run . validate --update
```

像任何其他更改一样检查与 `exemptions.json` 的差异：缩小差异意味着
调查结果已得到解决，越来越多的调查结果意味着新的违规行为将被免除
比固定的。
匹配是严格的，意味着额外的豁免和缺失的豁免都会
导致失败。这有助于在审核期间确保更改
豁免文件确实反映了系统的状态。
单元测试强制执行与预提交门相同的严格匹配。
```bash
go test ./internal/validate/... -run TestExemptions
```

## `generate-docs`
生成网站的 API 参考。 `hack/site.sh content` 之前运行过
每个站点构建，写入 `site/assets/api-reference/`：
- `latest/`，从此结账开始，`--releases-since` 每个目录
 发布标记为，从 git 读取。每个持有`reference.html`，该页
 body 和 `nav.json`，站点侧边栏列出的资源树。
- `versions.json`，版本名称，最新的在前。
- `style.css` 和 `search.js`，每个版本的页面都会加载。该网站的
 主题设置颜色（参见 `site/README.md`）。
```bash
go run . generate-docs --out-dir ../../site/assets/api-reference --releases-since v1.0.0
```
