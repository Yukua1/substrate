# 治理
欢迎通过 PR 审查或 `ate-dev@googlegroups.com` 邮件提供反馈
列表。
Agent Substrate 是一个 Apache-2.0 开源项目。本文档描述了
如何做出决策以及贡献者如何承担更多责任
随着时间的推移。
For build and contribution instructions and day-to-day collaboration norms
(PR workflow, communication, AI-tool disclosure), see
[CONTRIBUTING.md](CONTRIBUTING.md). For community conduct, see
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Roles

我们区分四个层次。晋升到每一层都需要持续、
高质量的贡献； “足够”是有意基于判断的，并且
由当前维护者决定。
**默认** — 无正式指定。任何人都可以在
项目，或查看其他人的 PR 和问题。必须遵守以下准则
行为。 PR 中的每项提交都必须在 [开发人员
原产地证书](https://developercertificate.org/)（见
[贡献.md](CONTRIBUTING.md))。
**贡献者** - 至少做出一项重要贡献的人
并且为维护者所知晓或担保，或者已经积累了足够的
随着时间的推移做出的贡献。授予 `Read` 对存储库的访问权限。必须遵循
行为准则并签署[开发者证书]下的每项承诺
原产地](https://developercertificate.org/)（参见
[贡献.md](CONTRIBUTING.md))。
**审稿人** — 做出了足够贡献并得到保证的贡献者
由至少 2 名维护者负责。授予 `Triage` 访问权限：可以查看、标记和
对 PR 和问题发表评论，但在没有维护者的情况下无法合并 PR。
**维护者**——在整个领域做出了足够持续贡献的审稿人
该项目并由至少 2 名现有维护者提供担保。授予
`Write` 访问权限：可以批准和合并 PR、管理版本并代表
对外进行项目。
维护者和每个区域审核者的正式列表（例如，通过 `CODEOWNERS` 或
`OWNERS` 文件）是一个单独的讨论，并将在角色正式化后落地。
### Becoming a Contributor

贡献者是为社区做出了一定贡献的社区成员
项目并为其他社区成员所知。 成为贡献者意味着
你的 PR 可以自动运行 CI，不需要维护人员踢它
关闭。
要成为贡献者，您可以提名自己（通过电子邮件发送给
ate-dev 邮件列表）或由其他维护者或审阅者提名。
### 成为审稿人
审稿人是对本论文做出更重大贡献的贡献者
项目，并在审查其他贡献时征求其意见。
作为审阅者意味着您可以审阅并标记 PR 和问题，但不能
无需维护者即可合并 PR。
要成为审稿人，您可以提名自己（通过电子邮件发送至
ate-dev 邮件列表）或由其他维护者或审阅者提名。
### 成为维护者
维护者是做出了重大贡献的审阅者或贡献者
对项目的贡献，并被信任批准和合并其他
人们的公关。
要成为维护者，您可以提名自己（通过电子邮件发送给
ate-dev 邮件列表）或由其他维护者提名。
### 名誉维护者
根据移除或辞职的原因，维护者可能会
转换为退休人员身份。荣誉维护者因其出色的表现而受到认可
过去的贡献，仍可就项目事宜进行咨询，但不
拥有投票权或合并权。名誉维护者列于
MAINTAINERS.md 位于单独的 Emeritus 部分下。
An Emeritus Maintainer may be reinstated to active Maintainer status by a
simple majority vote of existing Maintainers, provided they meet the current
Maintainer requirements and can commit to ongoing participation.

## 决策
- **代码更改。** 每个 PR 都需要至少一名维护者批准和绿色
 合并前的 CI。作者不应该批准或合并他们自己的 PR，除非
 一些关键的事情需要紧急修复（例如构建中断）并且没有
 其他维护者可用。
- **设计更改。** 提交描述提案的 GitHub 问题或讨论
 并标记相关维护者。至少留出一周时间进行反馈。 
重大变更需要维护者支持；随着项目的发展，更多
 权限将被委托给每个子系统的所有者。
- **争议。** 首先尝试解决 PR​​ 或问题。如果失败，任何
 参与者可以要求维护者决定。
- **行为准则问题。** 按照以下规定报告和处理
 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
## 活动
角色需要持续参与。审阅者和维护者已连续六次不活动
几个月可能会审查他们的状态，并为已知的缺勤提供津贴
（例如，休假、育儿假）。 不活跃的人可能会
指定为“退休人员”，不具有正式权力，但承认他们
过去的贡献，并允许他们在未来的某个日期返回（如果他们愿意）。
### Removing a Maintainer, Reviewer, or Contributor

如果维护者认为自己无法做到这一点，他们可以随时辞职
继续履行项目职责。
维护者也可能因不活跃、未能履行职责而被移除
维护者责任、违反行为准则或其他原因。
不活动被定义为项目中活动非常低或没有活动的时期
6 个月或更长，没有明确的时间表返回完整维护者
活动。
维护者可以随时通过剩余成员的 2/3 投票被删除
维护者。
## 更改此文档
打开 PR。至少留出一周时间进行讨论。需要维护者批准
合并。