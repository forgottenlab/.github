# 🤝 Contributing / 贡献指南

[Engineering handbook](docs/standards/README.md) · [工程手册](docs/standards/README.zh-CN.md) · [Licensing](docs/standards/LICENSING.md) · [许可证规范](docs/standards/LICENSING.zh-CN.md) · [Releases](docs/standards/RELEASE.md) · [版本与发布](docs/standards/RELEASE.zh-CN.md)

维护者的低风险改动可以直接提交到 `main`。较大变更和外部贡献再使用 Pull Request。不要求独立审查者。

Low-risk maintainer changes can go directly to `main`. Use a pull request for a substantial change or an external contribution. No independent reviewer is required.

Issue 使用描述性标题，省去 `[Bug]`、`bug:` 这类前缀。普通 Issue 使用对应的缺陷、功能、任务或测试与验证表单。需要完整 Markdown 层级时，使用空白 Issue 或 `gh issue create --body-file`，并选择适用的原生 Issue Type。标签保持很少。[Issue 规范](docs/standards/README.zh-CN.md#5--issue)

Use a descriptive issue title and omit prefixes such as `[Bug]` or `bug:`. For ordinary issues, use the appropriate Bug, Feature, Task, or Test & Validation form. When you need a complete Markdown hierarchy, use a blank issue or `gh issue create --body-file` and select the appropriate native Issue Type. Keep labels few. [Issue standard](docs/standards/README.md#5--issues)

提交 Issue 或 PR 前，按问题范围查找已有讨论。若同一问题已有人跟踪，优先补充有新信息的证据。

Before opening an issue or PR, look for relevant existing threads. If the same problem is already tracked, add evidence that brings new information.

缺陷证据优先附在原缺陷 Issue。任务的验证结果可以写在原 Task 或 PR；独立测试可用测试与验证表单。公开上传附件前请先脱敏。

Attach bug evidence to the original Bug issue. Record task verification in the original Task or PR. Use Test & Validation for standalone tests. Remove sensitive information from public attachments before uploading.

不要提交密钥、令牌或本地配置。

Do not commit secrets, tokens, or local configuration.

Issue 标题与正文可以使用不同语言。公开技术项目的维护者优先使用英文标题，项目可明确自己的约定。维护者用中文写表单正文时，把 `**English Summary**` 和摘要放在最后一个实际填写且支持 Markdown 的多行文本字段末尾。自由格式正文以 `## English Summary` 作为最后一个人工技术章节。

An issue title and body can use different languages. Maintainers of public technical projects should prefer English titles, subject to the project's own policy. In a maintainer's Chinese form submission, put `**English Summary**` and a brief summary at the end of the last Markdown-capable textarea you fill. In a free-form body, use `## English Summary` as the last human-written technical section.

自有公开项目的维护者使用英文 Conventional Commits PR 标题，正文默认简体中文，末尾附可独立理解的英文摘要。允许全英文正文。向其他项目贡献时，遵循目标项目的要求和惯例。

In owned public projects, maintainers use an English Conventional Commits PR title. Default to Simplified Chinese prose and end it with a standalone English summary. An entirely English body is also allowed. Follow target project requirements and conventions when contributing elsewhere.

外部贡献者可用英文或简体中文提交 Issue 和 PR，英文摘要可选。全文翻译对所有人都是可选的。

External contributors can use English or Simplified Chinese for issues and PRs, with an optional English summary. Full translations are optional for everyone.

首次提交、创建 PR 或准备合并前，阅读适用的工程手册章节。新写的提交技术正文使用简洁英文，简单变更可只写标题并保留有效 trailers。创建 PR 前分别核对提交消息和 PR 正文，准备合并时审核英文摘要是否适合复用。

Read the applicable handbook sections before the first commit, opening a PR, or preparing a merge. Write new technical commit bodies in concise English. Simple changes can use a subject alone, with valid trailers where needed. Review commit messages and PR text separately, and check whether the English summary is suitable for reuse when preparing a merge.

使用 GitHub 原生状态与关闭原因跟踪 Issue。语言和关闭细则以工程手册为准。

Track issues with GitHub's native states and close reasons. See the engineering handbook for language and closure guidance.
