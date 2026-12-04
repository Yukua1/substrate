# 代理 Substrate 网站
该项目网站，使用 [Hugo](https://gohugo.io/) 和
[Docsy](https://www.docsy.dev/) 主题。它通过以下方式发布到 GitHub Pages：
`.github/workflows/site.yaml`。
## 本地构建
您需要：
- [Hugo 扩展](https://gohugo.io/installation/)，至少是中设置的版本
 `hugo.yaml` 中的 `module.hugoVersion.min`
- Go，Hugo 使用它来获取 Docsy 作为 Hugo 模块
- Node.js 和 npm，只有生产版本需要（对于 PostCSS）
从存储库根目录：
```shell
hack/site.sh serve   # live-reloading dev server at http://localhost:1313/substrate/
hack/site.sh build   # production build into site/public/
```

## 文档如何进入网站
该网站不会签入 `site/content/` 下的任何 Markdown 内容。反而：
- 面向用户的文档位于 `docs/` 下的部分子目录中（`docs/get-started/`、`docs/concepts/`、`docs/guides/`、`docs/reference/`、`docs/security/`、`docs/project/`），示例教程与其代码一起位于 `demos/*/README.md` 中。
- 仅贡献者文档位于 `docs/dev/`（`hugo.yaml` 和 `tools/site-content` 除外）或 `docs/` 的根目录中，其中 `docsite: false` 位于其 YAML 前面。
- 在 Hugo 运行之前，`hack/site.sh` 执行 `go run ./tools/site-content --out site/content`，这会为每个包含的 Markdown 文件生成 Hugo 部分 `_index.md` 文件和 `{{% include-file %}}` 存根页面。
`include-file` 简码 (`layouts/_shortcodes/include-file.html`) 掉落
文件的前导 `# Heading` （页面标题替换它）并重写
相关链接：
- `repo_source` 中某些页面名称指向该页面的文件的链接；
- `params.repo_static_dirs` 中目录下的链接转到副本
 安装到`static/`；
- 任何其他相关链接都会转到 GitHub 上的文件。
`docs/reference/api.md` 不以这种方式包含在内。它的前题集
`layout: api-reference`，因此 `layouts/docs/api-reference.html` 渲染页面
来自 `assets/api-reference/`，侧边栏列出了其资源
`nav.json` 那里。 `hack/site.sh` 将该目录填充为
`apitool generate-docs`（参见 `tools/apitool/README.md`），它生成
主要版本和 v1.0.0 以来每个版本的参考。
`api.md` 是主页面。内容适配器
`adapters/docs/reference/api/_content.gotmpl`为每个添加一个隐藏页面
发布，页面的版本菜单链接到。 `.apiref` 变量
`assets/scss/_styles_project.scss` 设置其颜色。
要发布另一个文档，请将其放在适当的 `docs/<section>/` 中
目录（或 `demos/<name>/README.md`）。可选的 YAML 前面内容（`title`，
`linkTitle`、`weight`、`description`、`aliases`、`card_icon`、`estimated_time`、
`status`、`status_note`）直接从Markdown文件中读取；如果省略，
`tools/site-content` 从领先的 `# Heading` 推断出 `title`，
`description`来自第一款。从 `docs/` 中排除文件
网站，将 `docsite: false` 添加到其 YAML 前面的内容中。
## 文档状态和新文档
文档可以在其自己的 Front Matter 中声明其状态：
```yaml
---
status: deprecated          # or: preview, experimental, planned
status_note: >              # optional; replaces the default banner text
  Replaced by the [Egress guide](egress.md).
---
```

该页面在标题下显示横幅，以及侧边栏和部分卡
显示一颗药丸。 `status_note` 中的相对链接被重写，就像
文档。任何其他 `status` 值都会导致构建失败。存根页面的前言
覆盖文档的。
自添加 `repo_source` 以来，侧边栏将页面标记为“新”
最新完整版本标签（`vX.Y.Z`）。 `hack/site.sh release-data`（由
`hack/site.sh serve` 和 `hack/site.sh build`）从 git 中解决这个问题并且
`data/release.json` 写道。
`hack/site.sh test` 针对 `testdata/` 构建站点并检查渲染的
模板。
## 机器可读文档 (`llms.txt`)
Hugo 在 HTML 页面旁边构建了三个纯文本输出：
- `/llms.txt` (`layouts/index.llms.txt`)，简洁的项目概述和索引
 链接到每个文档页面的 Markdown 版本和存储库的原型，
 CRD 和度量模式；
- `/llms-full.txt` (`layouts/index.llmsfull.txt`)，单文件编译
 每个已发布的文档页面；
- `/docs/<section>/<page>/index.md` (`layouts/docs/single.md`)，独立
 每个页面的 Markdown 版本，相对链接重写为绝对 URL。
所有三个与每页共享 `layouts/_partials/raw-markdown.html`
“复制为 Markdown”按钮。
## 术语表悬停卡
在文档页面上，第一次提到每个术语表术语时会出现一个悬停卡，其中包含
它的定义以及术语表页面上该术语的链接。条款和
定义仅来自 `docs/glossary.md`：每个术语都是顶级
子弹状
```markdown
- **Term** (optional note): definition, continued on lines
  indented two spaces.
```

如果文档没有该形状的术语、重复术语或
在呈现的术语表页面上找不到术语的粗体标签。提及
首先匹配术语的精确大小写，然后匹配任何大小写，加上可选的大小写
复数“s”。 `assets/js/glossary.js` 持有匹配且无条件
它自己的。
## 主题
`assets/scss/_variables_project.scss` 设置调色板，取自徽标。
`assets/scss/_styles_project.scss`采用深色主题，遵循
[代理沙盒](https://agent-sandbox.sigs.k8s.io/)网站。下的模板
`layouts/` 覆盖 Docsy 的。
标志是`assets/icons/logo.png`，是`logo/ate-logo.png`的复制品。导航栏，
主页封面和网站图标都在构建时调整了大小。