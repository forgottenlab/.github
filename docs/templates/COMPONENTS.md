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

## Document navigation / 文档导航

### README quick links / README 横向快捷导航

Use an optional block after language navigation and badges and before the README body when readers need several frequent entry points. Pick useful tasks and keep their order consistent across languages. In a plain Markdown header, use the Markdown variant in the same position. / 有多个高频入口时，按需在语言导航及徽章之后、README 正文之前加入此区块。选择对读者有用的任务，两种语言的入口顺序保持对应。采用普通 Markdown 顶部时，在相同位置使用 Markdown 版本。

**English**

```html
<p align="center">
  <a href="{{INSTALL_TARGET_EN}}">Install</a> ·
  <a href="{{QUICK_START_TARGET_EN}}">Quick start</a> ·
  <a href="{{DOCS_TARGET_EN}}">Documentation</a>
</p>
```

**简体中文**

```html
<p align="center">
  <a href="{{INSTALL_TARGET_ZH}}">安装</a> ·
  <a href="{{QUICK_START_TARGET_ZH}}">快速开始</a> ·
  <a href="{{DOCS_TARGET_ZH}}">文档</a>
</p>
```

**Plain Markdown fallback / 普通 Markdown 回退**

```markdown
[Install]({{INSTALL_TARGET_EN}}) · [Quick start]({{QUICK_START_TARGET_EN}}) · [Documentation]({{DOCS_TARGET_EN}})
```

```markdown
[安装]({{INSTALL_TARGET_ZH}}) · [快速开始]({{QUICK_START_TARGET_ZH}}) · [文档]({{DOCS_TARGET_ZH}})
```

Replace each `{{…_TARGET_EN}}` or `{{…_TARGET_ZH}}` with the verified destination for that language. Use real relative paths or fragments for internal links and explicit HTTPS URLs for external links. Check the final links from each README and label any single-language detail with its target language. / 将每个 `{{…_TARGET_EN}}` 或 `{{…_TARGET_ZH}}` 替换为对应语言的真实目标。内部链接使用实际相对路径或锚点，外部链接使用明确的 HTTPS 地址。分别从两版 README 核对最终链接，单语详细资料标明目标语言。

### Explicit table of contents / 显式目录

When readers need to jump between sections, place a bold label and a left-aligned list after the short introduction. Copy only the TOC into an existing document and update its labels and fragments to match the actual rendered H2s and any selected H3s. The headings below illustrate the targets. Verify that each fragment points to the intended heading in its own language. / 需要跨章节跳转时，在简短介绍后放置加粗标签和左对齐列表。复用时只将目录复制到已有文档，链接文字及锚点按实际渲染的 H2 和按需选取的 H3 调整。下方标题用于展示链接目标。分别核对各语言目录的锚点是否指向预期章节。

**English**

```markdown
{{INTRODUCTION_EN}}

**Table of contents**

- [Requirements](#requirements)
- [Configuration](#configuration)
  - [Configuration file](#configuration-file)

## Requirements

## Configuration

### Configuration file
```

**简体中文**

```markdown
{{INTRODUCTION_ZH}}

**目录**

- [环境要求](#环境要求)
- [配置](#配置)
  - [配置文件](#配置文件)

## 环境要求

## 配置

### 配置文件
```

The `{{INTRODUCTION_EN}}` and `{{INTRODUCTION_ZH}}` placeholders indicate where the document’s own short introduction goes. If the README also uses quick links, avoid duplicating their destinations in the TOC. / `{{INTRODUCTION_EN}}` 和 `{{INTRODUCTION_ZH}}` 表示文档自身的简短介绍所在位置。README 同时使用快捷导航时，目录避免重复列出相同链接。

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

<a name="️-classic-two-tone-badges--经典工程双色"></a>

## 🏷️ Two-tone badges / 双色徽章

### Technology badges / 技术徽章

Use `flat-square` with a `555555` label background for static badges. Put the name and optional verified logo on the left. Put a selected version or property on the right, using the brand color or a darker shade for readable text. / 静态徽章采用 `flat-square`，左侧背景为 `555555`，展示技术名称和已核实的可选图标。右侧展示版本或属性，采用品牌色或保证文字可读的深色变体。

| Technology / 技术 | Right color / 右侧颜色 | Logo or fallback / 图标或回退 |
|---|---|---|
| Java | `b95413`, coordinated orange / 协调橙 | Text; review Java artwork independently of OpenJDK / 文本，分别核实 Java 与 OpenJDK 图标。[Java branding](https://www.oracle.com/a/ocom/docs/java-licensing-logo-guidelines-1908204.pdf) |
| Spring Boot | `4b7f2a`, darker Spring green / Spring 品牌绿的深色变体 | Text for this catalog / 本目录用文本。[Spring marks](https://spring.io/trademarks/) |
| Spring AI | `367035`, coordinated green / 协调绿 | Text; its project mark is distinct / 文本，项目图标独立。[Spring AI](https://spring.io/projects/spring-ai) |
| MyBatis-Plus | `456e91`, coordinated blue / 协调蓝 | Text / 文本。[MyBatis-Plus](https://baomidou.com/) |
| Maven | `c71a36`, Simple Icons palette / Simple Icons 色值 | Text in the examples; check ASF artwork conditions separately / 示例用文本，ASF 图标需独立核实。[ASF marks](https://www.apache.org/foundation/marks/faq/) |
| Python | `3776ab`, Simple Icons palette / Simple Icons 色值 | `python` for the Python device where permitted / 按品牌条件使用。[PSF logos](https://www.python.org/community/logos/) |
| PySide6 | `367035`, coordinated green / 协调绿 | Text for PySide6; review Qt artwork for a badge actually labeled Qt / PySide6 用文本，Qt 徽章另核实 Qt 图标。[Qt for Python](https://doc.qt.io/qtforpython-6/) |
| TypeScript | `3178c6`, brand blue / 品牌蓝 | `typescript`, single-color variant where appropriate / 适用时采用单色图标。[TypeScript branding](https://www.typescriptlang.org/branding/) |
| Node.js | `3e7535`, darker Node.js green / Node.js 品牌绿的深色变体 | Text for project-manifest links; check logo use under the OpenJS terms / 项目配置链接使用文本，另核实 OpenJS 图标条件。[Node.js branding](https://nodejs.org/en/about/branding) |
| PowerShell | `396ab4`, coordinated blue / 协调蓝 | Text fallback / 文本回退。[PowerShell](https://learn.microsoft.com/powershell/) |
| Windows | `0067b8`, coordinated blue / 协调蓝 | Text fallback / 文本回退。[Microsoft marks](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks) |

Use a logo slug only after checking current Simple Icons metadata, brand conditions, and actual Shields SVG output. If a slug is missing, check the official artwork and its permitted use. Use text with the selected color if the artwork, rendering, or permission cannot be verified. / 同时核实 Simple Icons 来源及品牌条件，并检查 Shields 实际返回的 SVG。没有合适 slug 时查阅官方图稿及使用条件；无法确认时使用有配色的文字徽章。[Shields logos](https://shields.io/docs/logos) · [Simple Icons](https://github.com/simple-icons/simple-icons)

Static syntax / 静态格式 (URL-encode text; double literal hyphens as required by Shields):

```markdown
[![{{LABEL}} {{VALUE}}](https://img.shields.io/badge/{{ENCODED_LABEL}}-{{ENCODED_VALUE}}-{{COLOR}}?style=flat-square&labelColor=555555&logo={{LOGO}}&logoColor=white)]({{VERIFIED_TARGET_URL}})
```

Remove both `logo` and `logoColor` for text-only badges. Encode values in the URL and use `&amp;` in HTML attributes. Label the version according to its evidence, such as a compilation target, current build dependency, or CI matrix. / 文本徽章省略两个 Logo 参数。HTML 属性中的查询分隔符写成 `&amp;`。版本标签应说明依据，例如编译目标、当前构建依赖或 CI 矩阵。以下数值用于展示格式。

```markdown
[![Java 17 compile target](https://img.shields.io/badge/Java-17%20target-b95413?style=flat-square&labelColor=555555)](pom.xml)
[![Python CI 3.12 and 3.13](https://img.shields.io/badge/Python%20CI-3.12%20%7C%203.13-3776ab?style=flat-square&labelColor=555555&logo=python&logoColor=white)](.github/workflows/ci.yml)
```

```html
<a href="pom.xml"><img src="https://img.shields.io/badge/Java-17%20target-b95413?style=flat-square&amp;labelColor=555555" alt="Java 17 compile target"></a>
<a href=".github/workflows/ci.yml"><img src="https://img.shields.io/badge/Python%20CI-3.12%20%7C%203.13-3776ab?style=flat-square&amp;labelColor=555555&amp;logo=python&amp;logoColor=white" alt="Python CI 3.12 and 3.13"></a>
```

### Engineering badges / 工程徽章

Use classic two-tone status or category colors for CI, tests, releases, licenses, and lifecycle. Use the verified workflow and Release endpoints for dynamic badges. The sample license color is `456e91` and the lifecycle reference color is `a06a29`. / CI、测试、发布、许可证及生命周期保持经典工程双色。动态徽章使用核实过的工作流及发布接口。许可证参考色为 `456e91`，生命周期参考色为 `a06a29`。

```markdown
[![CI status](https://img.shields.io/github/actions/workflow/status/{{OWNER}}/{{REPO}}/{{WORKFLOW}}?branch={{BRANCH}}&style=flat-square&label=CI)](https://github.com/{{OWNER}}/{{REPO}}/actions/workflows/{{WORKFLOW}})
[![Latest release](https://img.shields.io/github/v/release/{{OWNER}}/{{REPO}}?style=flat-square&label=Release)](https://github.com/{{OWNER}}/{{REPO}}/releases)
[![License Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-456e91?style=flat-square&labelColor=555555)](LICENSE)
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
