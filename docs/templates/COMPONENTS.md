# 🎨 Shared documentation components / 公共文档组件

> Reference snippets, not automatic includes. Copy only applicable components and replace all placeholders with verified values. / 按需复用，不是自动 include；占位符必须按实际事实替换。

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
