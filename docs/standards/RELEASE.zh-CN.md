# 📦 ForgottenLab 版本、标签与 GitHub Release 规范

[English](RELEASE.md) | [简体中文](RELEASE.zh-CN.md)

> 这是给个人维护者用的轻量建议，不是强制管理制度，也不要求为每个改动发版。
> 提交标题、Pull Request 和合并消息继续遵守工程手册[第 4 节](README.zh-CN.md#4--提交说明)、[第 6 节](README.zh-CN.md#6--pull-request)和中央 [PR 模板](../../.github/pull_request_template.md)。本文只补手册第 8 节尚未展开的部分：何时打标签、版本号、CHANGELOG、附注标签，以及 GitHub Release 的标题与正文。

## 1. 🏷️ 何时打标签、何时建 Release

版本对维护者或使用者有意义时再打标签。错别字、私人笔记和未完成的试验不必发版。

- **标签（Tag）** 是核心。它把某个提交钉成一个可下载、可对照的版本。标签可以单独存在，不必同时建 GitHub Release。
- **GitHub Release** 是给使用者看的页面。使用者需要说明，或需要下载安装包、校验和时再创建。文档或脚本仓库也可以发一份很短的 Release，方便后来打开仓库的人看到固定版本。这不是必须的。
- 早期版本可以只发布源码。GitHub 会为每个标签自动提供源码 zip 和 tarball。对外提供的二进制放在 Release 资产上，生成的构建目录不进入源码历史。

## 2. 🔢 版本号

使用[语义化版本](https://semver.org/lang/zh-CN/) `MAJOR.MINOR.PATCH`。Git 标签写成 `vMAJOR.MINOR.PATCH`。不使用日历版本，例如 `v26.12.1`。

| 部分 | 何时增加 |
|---|---|
| MAJOR | 不兼容的变化 |
| MINOR | 向后兼容的新行为 |
| PATCH | 向后兼容的修复 |

先行版本在补丁号后加连字符，例如 `v0.2.0-beta.1`、`v1.1.0-rc.1`。对应的 GitHub Release 勾选 **This is a pre-release**。不要改写已经发布的标签，也不要用同一版本号覆盖已发布内容。需要修正时打新版本。

首个公开标签由维护者决定：

- 可以从 `v1.0.0` 起步，把它当作公开基线。[codex-agents-playbook v1.0.0](https://github.com/forgottenlab/codex-agents-playbook/releases/tag/v1.0.0) 即是如此。entity-model-generator 的现有标签已经在 `v1.2.x`。
- 仍在探索，或明确不想给出稳定保证时，继续使用 `0.y.z` 或带先行后缀的标签，例如 [RouteQuay v0.1.0](https://github.com/forgottenlab/RouteQuay/releases/tag/v0.1.0)、[LaunchFlow v0.2.0-beta.1](https://github.com/forgottenlab/launchflow/releases/tag/v0.2.0-beta.1)。`v0.1.0` 是常见起步方式，不是强制起点。
- 已发布的历史标签不改写。

语义化版本把 `0.y.z` 视为初始开发，把 `1.0.0` 视为公共接口的起点。文档或脚本仓库没有传统 API 时，以维护者的公开基线判断为准，不必为了显得更谦虚而改用 `0.1.0`。

## 3. 🔁 操作顺序

值得发布时按这个顺序，不要颠倒：

1. **运行相关检查。** 使用项目已有的检查；没有 GitHub Actions 时也一样。检查通过只说明这次运行里的命令成功了，不等于已经发版。
2. **若项目维护 CHANGELOG，先更新它。** 把 `[Unreleased]` 中准备随本版发布的条目移到新的 `## [X.Y.Z] - YYYY-MM-DD` 段，并在文件顶部保留空的 Unreleased 段。用 Pull Request 提交这一改动，标题例如 `docs: record X.Y.Z in changelog`。维护者合并该 PR 后再打标签。
3. **打附注标签。** 有 CHANGELOG 时，标签必须指向已经包含该版本段的提交，不要指向更早的提交。项目不维护 CHANGELOG 时，跳过上一步，把标签打在准备发布的提交上。
4. **创建 GitHub Release。** 基于刚推送的标签填写标题与正文。需要安装包时再上传资产和校验和。

不要在 CHANGELOG 尚未进入默认分支时打标签。不要先建 Release，再补 CHANGELOG。

## 4. 📝 CHANGELOG

有人会追随版本时，再维护 `CHANGELOG.md`。早期的私人项目用 Git 历史和 Release 说明就够。

项目已经维护 CHANGELOG 时，沿用 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 的写法，而不是把 git 日志直接堆进去：

- 文件顶部保留 `## [Unreleased]`。
- 已发布版本使用 `## [X.Y.Z] - YYYY-MM-DD`。日期用 ISO 格式，新版本在前。
- 按类型分组。常用名称是 `Added`、`Changed`、`Deprecated`、`Removed`、`Fixed`、`Security`。没有某类变动时省略该小节。
- 记录对使用者有意义的变更，不罗列合并提交，也不堆砌语焉不详的提交标题。
- 技术条目可以使用简洁英文，与现有 playbook CHANGELOG 一致。这不改变 PR、Issue 和 Release 正文的语言约定：CHANGELOG 是版本历史，Release 是给使用者看的说明。

发版准备只把已有的 Unreleased 条目记入版本段，不趁机混入尚未记录的功能改动。GitHub Release 不能代替仓库里的 CHANGELOG。

## 5. 📌 标签命名与类型

- 名称是 `vMAJOR.MINOR.PATCH`，不添加 Emoji。先行版本加后缀，例如 `v0.2.0-beta.1`。
- 此后优先创建**附注标签（annotated tag）**：

  ```bash
  git tag -a v1.0.0 -m "Codex AGENTS Playbook v1.0.0"
  git push origin v1.0.0
  ```

  标签说明使用 `项目显示名 v版本`，不添加 Emoji。上面是今后新建标签的写法，不是要求改写已经推送的标签。
- 在 GitHub Release 页面直接填写一个新标签名，常常会得到轻量标签（lightweight tag）。希望得到附注标签时，先用 `git tag -a` 创建并推送，再基于这个已有标签发布。
- RouteQuay `v0.1.0`、PathPilot `v0.2.2`、entity-model-generator `v1.2.1` 和 `v1.2.2` 是附注标签。已经发布的轻量标签保持原样，例如 playbook `v1.0.0` 和 LaunchFlow `v0.2.0-beta.1`。

## 6. 📣 GitHub Release 的标题与正文

### 标题

使用 `项目显示名 v版本`，与标签上的版本一致，默认不添加 Emoji。格式示例：Git 标签为 `v0.2.0`，附注标签说明为 `RouteQuay v0.2.0`，GitHub Release 标题为 `RouteQuay v0.2.0`。其他例子：

- `Codex AGENTS Playbook v1.0.0`
- `RouteQuay v0.1.0`
- `LaunchFlow v0.2.0-beta.1`

后续版本如果需要一句提示，可以在版本号后加短破折号说明，例如 `PathPilot v0.2.2 — Safer installer suggestions and isolated state`。新发布先把项目名和版本写清楚，不把标题写成只有 `v1.2.2 - …`。已经发出的标题按下方「历史 Release」规则处理。

### 正文语言

维护者撰写的 Release 正文默认简体中文在前。最后一个人工撰写的技术章节是 `## English Summary`。摘要应能脱离中文正文单独理解，说明这个版本是什么、重要边界，以及必要的安装或验证信息。

全英文正文可以删除英文摘要段。新的 Release 不再使用「英文在前、文末 `## 中文说明`」，也不把英文小节写成 `#### English`。已经发布的正文按下方「历史 Release」规则处理。

### 正文标题层级

GitHub Release 页面已经有独立标题，因此正文不要再重复项目名称及版本的 H1。正文直接从版本定位及简介开始。

主要章节使用 H2，可以使用现有语义 Emoji。子章节使用 H3。`## English Summary` 保持固定格式，不添加 Emoji。

上述正文标题层级要求不影响 README、独立技术文档和 CHANGELOG 的标题规范。

### 正文写什么

面向使用者，不要把 CHANGELOG 或 git 日志整段粘贴进去。通常包括：

1. 这个版本是什么：首个公开版本、修复版或先行版本。
2. 使用者需要知道的能力、变化或限制。
3. 安装或使用入口。文档或脚本仓库链到中文 README 即可。
4. 若有安装包：资产文件名、平台、校验和，以及这是不是预发布。

### 文档或脚本仓库与带安装包的仓库

| | 文档 / 脚本仓库 | 带可下载二进制或安装包的仓库 |
|---|---|---|
| 标签 | 建议有，作为固定版本 | 需要 |
| GitHub Release | 可选；有使用者阅读时建议发短说明 | 建议有，并附说明 |
| 资产 | 通常不需要；源码包由 GitHub 自动提供 | 需要上传安装包或运行包 |
| 校验和 | 无资产则不必 | 建议同时提供 `SHA256.txt` 或等价清单 |
| 预发布标记 | 仅在该版本本身是 beta 或 rc 时勾选 | 先行版本必须勾选 |
| 正文长度 | 可以很短 | 写清平台、范围、已知限制和安装步骤 |

### 历史 Release

历史 Release 默认不批量修改。对已发布 Release 做纯排版修正须单独授权，且不得改变版本事实、Tag 或发布资产。

## 7. 🤝 发版准备的 Pull Request

只把 CHANGELOG 记入版本段的 Pull Request，仍使用[中央 PR 模板](../../.github/pull_request_template.md)，并遵守手册[第 6 节](README.zh-CN.md#6--pull-request)。即使只改几行，也不省略这两项固定章节：

- `## 改动 / What changed`
- `## 检查 / How it was checked`

`## 范围与限制 / Scope and limitations` 仍是可选章节，没有重要边界就删除。以中文为主的维护者正文，以 `## English Summary` 作为最后一个人工撰写的技术章节。检查要区分本地结果和 GitHub CI。没有 Actions 时写明这一点，不要因此删掉这一节。

这个 Pull Request 只移动已经写在 `[Unreleased]` 里、准备随本版发布的条目。同一份差异里不夹带尚未记录的功能改动，也不在这个 Pull Request 里打标签或创建 Release。

提交标题、提交正文、合并方式和改写历史的授权，都以手册[第 4 节](README.zh-CN.md#4--提交说明)和[第 6 节](README.zh-CN.md#6--pull-request)为准，不在这里另定一套。标题使用简洁的英文 Conventional Commits，省去 `(#N)`，例如 `docs: record 1.0.0 in changelog`。

同一逻辑变更可以继续推到同一分支。需要单独保留的后续修正另开 Pull Request。

## 8. 📎 示例

### 8.1 文档仓库的首个公开 Release

标题：`Codex AGENTS Playbook v1.0.0`

```markdown
首个公开版本。提供 Codex 三档规则、ChatGPT 配套指令、Grok Build Strict 安装，以及 Grok Bot `playbook-strict` 技能导出。公开模板保留占位符，私人路径在安装时填写。

需要 Git 和 PowerShell 7.2 或更高版本。安装步骤见 [README.zh-CN.md](https://github.com/forgottenlab/codex-agents-playbook/blob/main/README.zh-CN.md)。

## English Summary

First public release. It packages Codex profile installers, the ChatGPT companion, Grok Build Strict installation, and the Grok Bot `playbook-strict` skill export. Public templates keep placeholders; private values are filled at install time. See the Chinese README for install commands.
```

对应的 CHANGELOG 段只需要先摆出版本位置：

```markdown
## [Unreleased]

## [1.0.0] - 2026-12-01
```

其后列出已从 Unreleased 移入的 `Added`、`Changed` 等条目。

### 8.2 后续修复版本

标题：`示例项目 v1.0.1`

```markdown
这是 `v1.0.0` 之后的修复版本，主要修正安装说明中的一处路径描述，并补上遗漏的检查说明。安装方式与上一个版本相同。

## English Summary

Patch release after v1.0.0. It corrects a path description in the install docs and records a missing verification note. Installation is unchanged.
```

如果这是带安装包的后续版本，在中文正文中写明下载内容和校验和，并在英文摘要中写明资产文件名与平台。先行版本还要写明它不是稳定版，并把 Release 标为 pre-release。

### 8.3 只改 CHANGELOG 的 Pull Request

标题：`docs: record 1.0.1 in changelog`

```markdown
## 改动 / What changed

将 `[Unreleased]` 中与 1.0.1 相关的条目记入 `## [1.0.1] - 2026-12-15`，并在文件顶部保留空的 Unreleased 段。本 PR 只改 `CHANGELOG.md`，不打标签、不发布 GitHub Release。

## 检查 / How it was checked

在 Linux 上运行 `pwsh -NoProfile -File .\scripts\Test-Repository.ps1` 已通过。仓库没有 GitHub Actions。

## English Summary

Move the Unreleased notes for 1.0.1 into a dated 1.0.1 section and leave an empty Unreleased section above it. This PR only updates CHANGELOG.md; it does not tag or publish a GitHub Release. Repository tests passed locally; there is no GitHub Actions workflow.
```

示例没有重要边界，所以不保留 `## 范围与限制 / Scope and limitations`。两项固定章节仍然在。

## 9. 📖 参考来源

- 工程手册第 4、6、8 节：[README.zh-CN.md](README.zh-CN.md)
- [Release 正文模板](../templates/release-notes.md)，供排版时参考。
- 中央 PR 模板：[.github/pull_request_template.md](../../.github/pull_request_template.md)
- 约定式提交 1.0.0：https://www.conventionalcommits.org/zh-hans/v1.0.0/
- 语义化版本 2.0.0：https://semver.org/lang/zh-CN/
- Keep a Changelog 1.1.0：https://keepachangelog.com/zh-CN/1.1.0/
- GitHub — About releases：https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
- GitHub — Managing releases：https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository
- Git 标签：https://git-scm.com/docs/git-tag
- GitHub CLI 的发版说明：https://github.com/cli/cli/blob/trunk/docs/release-process-deep-dive.md
