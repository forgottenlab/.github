# 📚 Documentation templates / 文档模板

> Reviewable starting points, not a generator or a second source of project facts. / 可审阅的骨架，不是生成器或第二份项目事实来源。

[Documentation standard](../standards/DOCUMENTATION.md) · [文档规范](../standards/DOCUMENTATION.zh-CN.md) · [Shared components / 公共组件](COMPONENTS.md)

| Template / 模板 | Destination in target project / 目标位置 |
|---|---|
| [README English](project-readme.md) | `README.md` (or existing English file) |
| [README 简体中文](project-readme.zh-CN.md) | `README.zh-CN.md` (or existing Chinese file) |
| [Documentation index EN](documentation-index.md) | `docs/README.md` if needed |
| [文档索引中文](documentation-index.zh-CN.md) | `docs/README.zh-CN.md` if needed |
| [Release notes 中文主文](release-notes.md) | Approved GitHub Release body, not a tag or asset |
| [AI reading index](llms.txt) | `llms.txt` for an approved repository pilot / 经授权的仓库试点 |

## 🧩 Usage / 使用方法

1. Read the applicable project instructions and central standard. Inspect existing README, actual paths, build manifests, LICENSE, workflows, and release records.
2. Select a template and only relevant components. Replace `{{...}}` placeholders, remove unused optional sections, and fix paths relative to the destination. Never publish project copies with unresolved placeholders.
3. Preserve useful existing prose, headings/anchors, screenshots, validation and project-specific boundaries. Do not overwrite a complete README with a generic skeleton.
4. Use the badge examples in [Shared components](COMPONENTS.md) to fill the existing README badge placeholder in both languages. Verify brand usage, the actual SVG, version evidence, links, safety, and the exact diff before approval. / 按公共组件填写双语 README 的现有徽章占位符，核实图标使用条件、实际 SVG、版本依据、链接和差异。

The README introduces the project. The documentation index guides readers between files. An optional `llms.txt` points AI readers to authoritative public sources. `AGENTS.md` holds assistant instructions, and `.ai/` holds internal context and history. In the optional index, use different links for current docs, fixed-version docs, and historical evidence. Remove entries without real public sources.

README 介绍项目，文档索引用于跨文件导航。可选的 `llms.txt` 为 AI 阅读者指向权威公开资料。`AGENTS.md` 存放助手执行指令，`.ai/` 保存内部上下文与历史。可选索引应区分当前文档、固定版本文档和历史证据，删除没有真实公开来源的条目。

以上模板中的链接占位符、版本和内容都须核对；原有文档索引优先复用。Release 依据[发布规范](../standards/RELEASE.zh-CN.md)，PR 和 Commit 依据[工程手册](../standards/README.zh-CN.md)。不为统一外观改变标签、发布资产或历史。

Future / 后续：Roadmap and progress-log templates will be reviewed separately after defining their roles and auditing real project records. / 路线图与进展日志后续单独治理，当前不创建重复状态文件。
