# 🎨 Shared documentation components / 公共文档组件

> Reference snippets, not automatic includes. Copy only applicable components and replace all placeholders with verified values. / 按需复用，不是自动 include；占位符必须按实际事实替换。

## Centered project README header / 居中的项目 README 顶部

These examples assume both READMEs and `LICENSE` are in the repository root. Copy the appropriate block, then start the native Markdown body after a blank line. / 示例假定两版 README 和 `LICENSE` 均在仓库根目录。复制对应语言的区块，空一行后开始写原生 Markdown 正文。

**English `README.md`**

```html
<h1 align="center">Entity Model Generator (EMG)</h1>

<p align="center">A Java annotation processor that generates standard models and grouped Views from entities.</p>

<p align="center">🌐 <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="https://github.com/forgottenlab/entity-model-generator/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/forgottenlab/entity-model-generator/ci.yml?branch=main&amp;style=flat-square&amp;label=CI" alt="CI status on main"></a>
  <a href="https://github.com/forgottenlab/entity-model-generator/releases"><img src="https://img.shields.io/github/v/release/forgottenlab/entity-model-generator?style=flat-square&amp;label=Release" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&amp;labelColor=555555" alt="Apache 2.0 license"></a>
</p>
```

**简体中文 `README.zh-CN.md`**

```html
<h1 align="center">Entity Model Generator (EMG)</h1>

<p align="center">一个从实体生成标准模型和分组 View 的 Java 注解处理器。</p>

<p align="center">🌐 <a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center">
  <a href="https://github.com/forgottenlab/entity-model-generator/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/forgottenlab/entity-model-generator/ci.yml?branch=main&amp;style=flat-square&amp;label=CI" alt="main 分支的 CI 状态"></a>
  <a href="https://github.com/forgottenlab/entity-model-generator/releases"><img src="https://img.shields.io/github/v/release/forgottenlab/entity-model-generator?style=flat-square&amp;label=Release" alt="最新发布版本"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&amp;labelColor=555555" alt="Apache 2.0 许可证"></a>
</p>
```

- Replace `{{PROJECT_DISPLAY_NAME}}` and `{{ONE_SENTENCE_DESCRIPTION_EN}}` or `{{一句话项目定位}}` with the display name and localized description. Escape HTML text where needed, such as `&amp;` for a literal ampersand. / 将项目名和一句话定位占位符替换为实际项目名和对应语言的说明。按需转义 HTML 文本，例如用 `&amp;` 表示 & 符号。
- Replace `{{CHINESE_README_PATH}}` or `{{ENGLISH_README_PATH}}` with the actual relative path from that file. Omit the navigation paragraph when no translation exists. / 将语言路径占位符替换为从当前文件出发的真实相对路径。暂无译本时可省略导航段。
- Replace `{{VERIFIED_BADGE_LINKS_HTML}}` with one `<a href="…"><img src="…" alt="…"></a>` per badge. Verify the target, badge URL, and localized alt text. URL-encode path or parameter values as needed, then write query separators as `&amp;` in HTML attributes. Omit the whole badge paragraph if no badge applies. / 每枚徽章使用一个带链接和 alt 的图片元素，核对目标、图片 URL 和对应语言的 alt。先按需对路径或参数值做 URL 编码，再把 HTML 属性中的查询参数分隔符写成 `&amp;`。没有适用徽章时省略整个徽章段。
- An optional logo can sit in its own centered paragraph with useful alt text. Check its visibility on light and dark backgrounds. Keep the display name as text in the H1. / 可选 Logo 可以单独放在居中段落内并提供有意义的替代文本。检查浅色和深色背景下的可读性，并在 H1 中保留文本项目名。

### Plain Markdown fallback / 普通 Markdown 回退

Use this layout for readers that cannot render HTML or for a project's explicit Markdown layout convention. Replace the centered block as a unit. Use the applicable Markdown badges below and keep real relative links. / 阅读环境不支持 HTML 或项目明确约定使用普通 Markdown 时，整段替换居中顶部。按需使用下文的 Markdown 徽章，并保留真实相对链接。

```markdown
# Entity Model Generator (EMG)

A Java annotation processor that generates standard models and grouped Views from entities.

🌐 **English** · [简体中文](README.zh-CN.md)

[![CI status on main](https://img.shields.io/github/actions/workflow/status/forgottenlab/entity-model-generator/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/forgottenlab/entity-model-generator/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/forgottenlab/entity-model-generator?style=flat-square&label=Release)](https://github.com/forgottenlab/entity-model-generator/releases)
[![Apache 2.0 license](https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&labelColor=555555)](LICENSE)
```

```markdown
# Entity Model Generator (EMG)

一个从实体生成标准模型和分组 View 的 Java 注解处理器。

🌐 [English](README.md) · **简体中文**

[![main 分支的 CI 状态](https://img.shields.io/github/actions/workflow/status/forgottenlab/entity-model-generator/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/forgottenlab/entity-model-generator/actions/workflows/ci.yml)
[![最新发布版本](https://img.shields.io/github/v/release/forgottenlab/entity-model-generator?style=flat-square&label=Release)](https://github.com/forgottenlab/entity-model-generator/releases)
[![Apache 2.0 许可证](https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&labelColor=555555)](LICENSE)
```

## 🌐 Language navigation / 语言导航

English `README.md`:

```markdown
🌐 **English** · [简体中文](README.zh-CN.md)
```

Chinese `README.zh-CN.md`:

```markdown
🌐 [English](README.md) · **简体中文**
```

Existing Chinese-first layout (example / 示例：中文为默认入口):

```markdown
🌐 [English](README_EN.md) · **简体中文**
```

Use actual relative paths; preserve the current default language. / 使用实际路径；保留已有默认语言。

## 🏷️ Classic two-tone badges / 经典工程双色

All examples use `flat-square`. Static label background: `555555`; the right-hand colors below are coordinated reference values, not required official brand colors. / 左侧统一中性灰，右侧为推荐配色，不宣称是品牌官方色值。

| Label / 标签 | Right color / 右侧颜色 | Logo slug (optional) |
|---|---|---|
| Java | `c58236` | `openjdk` |
| Spring Boot | `52945a` | `springboot` |
| Spring AI | `52945a` | omit if unavailable / 无适用图标则省略 |
| MyBatis-Plus | `456e91` | — |
| Maven | `a44d5b` | `apachemaven` |
| Python | `456e91` | `python` |
| PySide6 / Qt | `52945a` | `qt` |
| TypeScript | `456e91` | `typescript` |
| Node.js | `52945a` | `nodedotjs` |
| PowerShell | `456e91` | verify availability / 核实后使用 |
| Windows | `456e91` | verify availability / 核实后使用 |
| License | `456e91` | — |
| Beta / experimental | `a06a29` | — |

Static syntax / 静态格式 (URL-encode text; double literal hyphens as required by Shields):

```markdown
[![{{LABEL}} {{VALUE}}](https://img.shields.io/badge/{{ENCODED_LABEL}}-{{ENCODED_VALUE}}-{{COLOR}}?style=flat-square&labelColor=555555&logo={{LOGO}}&logoColor=white)]({{VERIFIED_TARGET_URL}})
```

Remove `logo` and `logoColor` when unavailable. Example snippets below are illustrative values, not a support statement for any project. / 以下版本仅供展示格式，不代表项目兼容性。

```markdown
[![Java 17](https://img.shields.io/badge/Java-17-c58236?style=flat-square&labelColor=555555&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot 3.5.5](https://img.shields.io/badge/Spring%20Boot-3.5.5-52945a?style=flat-square&labelColor=555555&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MyBatis-Plus 3.5.14](https://img.shields.io/badge/MyBatis--Plus-3.5.14-456e91?style=flat-square&labelColor=555555)](https://baomidou.com/)
[![License Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&labelColor=555555)](LICENSE)
```

Real status / 真实状态（verify repository, workflow filename, branch and link first）:

```markdown
[![CI status](https://img.shields.io/github/actions/workflow/status/{{OWNER}}/{{REPO}}/{{WORKFLOW}}?branch={{BRANCH}}&style=flat-square&label=CI)](https://github.com/{{OWNER}}/{{REPO}}/actions/workflows/{{WORKFLOW}})
[![Latest release](https://img.shields.io/github/v/release/{{OWNER}}/{{REPO}}?style=flat-square&label=Release)](https://github.com/{{OWNER}}/{{REPO}}/releases)
```

Use a release badge only if its selection (stable/prerelease, filtering and sorting) matches the intended published version; verify before publishing. Do not hard-code passing, downloads, or license claims. / 发布徽章需核对稳定版/预发布与筛选语义；不得静态伪造成功状态。

See Shields.io for [static badges](https://shields.io/badges/static-badge), [workflow status](https://shields.io/badges/git-hub-actions-workflow-status), and [GitHub releases](https://shields.io/badges/git-hub-release). / 徽章语法见 Shields.io。

## Selecting components / 组件选择

Use the catalog revision and the project's own display name, translated description and real relative paths for the README header. A repository may omit an inapplicable badge. A CI badge follows the workflow, a Release badge follows published releases, a license badge follows the actual grant, and technology badges link to the relevant manifest or compatibility evidence. / 顶部复用排版，定位、翻译、路径与徽章事实由项目维护。版本与验证结论须链接到对应记录。

### Alerts and diagrams / 提示与图表

| GitHub syntax | Use / 适用语义 | Project-owned example / 内容归属示例 |
| --- | --- | --- |
| `> [!NOTE]` | Context needed to read the section / 阅读前提 | Development coordinates and where to verify publication / 开发坐标及发布查询入口 |
| `> [!TIP]` | An optional easier path / 可选捷径 | A maintained quickstart / 已维护的快速开始 |
| `> [!IMPORTANT]` | Essential condition / 关键边界 | Which integration layer the project owns / 项目负责的集成层 |
| `> [!WARNING]` | Risk requiring action / 需要防范的风险 | A documented unsafe configuration / 项目已记录的配置风险 |
| `> [!CAUTION]` | Potentially destructive consequence / 潜在破坏性后果 | An irreversible operation described in the safety guide / 安全指南中的不可逆操作 |

Put each message on subsequent quoted lines. Use alerts sparingly and keep their words in the owning project's language files. The central source defines the meaning of each alert. Link time-sensitive claims to a dated result, manifest or Release. A short relative link to the documentation index is often sufficient. / 提示正文使用连续引用行，按需选用。在项目内维护技术边界与动态事实；导航优先使用真实相对链接。

Use a fenced `mermaid` diagram for a supported flow when it explains a relationship better than text. Keep a short textual description for readers without that renderer. Use `<details><summary>…</summary>…</details>` for optional detail and leave essential limits visible. / 流程图应有简短文字说明；可折叠补充信息，重要限制直接可见。[Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts) · [Diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) · [Collapsed sections](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections)

## 🧭 Semantic headings / 语义标题

| Emoji | English | 简体中文 |
|---|---|---|
| 🎯 | Purpose / Overview | 目的 / 项目概览 |
| ✨ | Features / New features | 核心功能 / 新增功能 |
| 🚀 | Quick start / Release introduction | 快速开始 / 发布正文开篇 |
| 🖼️ | Screenshots | 界面截图 |
| 📋 | Requirements | 环境要求 |
| 📦 | Installation / Downloads | 安装 / 下载 |
| ⚙️ | Configuration | 配置 |
| 📖 | Usage | 使用方法 |
| 🧱 | Architecture | 架构 |
| 🧩 | Modules / Extensions | 模块 / 扩展 |
| 🛠️ | Development | 开发 |
| 🔧 | Improvements | 改进 |
| 🐛 | Fixes | 修复 |
| 🧪 | Testing / Verification | 测试 / 验证 |
| 📚 | Documentation | 文档导航 |
| 🔐 | Security / Safety | 安全 |
| ⚠️ | Limitations / Warnings | 限制 / 注意事项 |
| 🗺️ | Roadmap | 路线图 |
| 📝 | Progress / Notes | 进展 / 记录 |
| 🤝 | Contributing | 参与贡献 |
| 📮 | Feedback | 反馈 |
| 🙏 | Acknowledgements | 致谢 |
| 📜 | License | 许可证 |

Use one semantic symbol per relevant major heading. Existing meaningful variations may remain; verify anchors before changing headings. / 主要章节使用一个语义符号；保留有价值的既有差异，改标题先核对锚点。 Fixed engineering headings and machine-parsed formats are excluded. / 固定工程标题及机器解析格式不使用此装饰规则。
