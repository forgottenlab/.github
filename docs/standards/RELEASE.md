# 📦 ForgottenLab Tag and GitHub Release Standard

[English](RELEASE.md) | [简体中文](RELEASE.zh-CN.md)

> Lightweight guidance for a solo maintainer. It is not a mandatory process, and it does not ask for a release on every change.
> Commit subjects, pull requests, and merge messages stay with handbook [section 4](README.md#4--commits), [section 6](README.md#6--pull-requests), and the central [PR template](../../.github/pull_request_template.md). This standard covers the release details that handbook section 8 only sketches: when to tag, version numbers, the CHANGELOG, annotated tags, and the title and body of a GitHub Release.

## 1. 🏷️ When to tag and when to publish a Release

Tag a version when it is meaningful to the maintainer or to a user. Skip typos, private notes, and unfinished experiments.

- A **tag** is the core record. It pins a commit as a version someone can download and compare. A tag can exist on its own, without a GitHub Release.
- A **GitHub Release** is the page users read. Create one when they need notes, or when they need an installer or a checksum. A docs or scripts repository may also publish a very short Release so a later visitor can see a fixed version. That Release is optional.
- Early versions can ship source only. GitHub attaches a source zip and tarball to every tag. Put published binaries in Release assets, and keep generated build output out of source history.

## 2. 🔢 Version numbers

Use [semantic versions](https://semver.org/spec/v2.0.0.html), `MAJOR.MINOR.PATCH`. Write the Git tag as `vMAJOR.MINOR.PATCH`. Do not use calendar versions such as `v26.12.1`.

| Part | When to increment |
|---|---|
| MAJOR | A breaking change |
| MINOR | Compatible new behavior |
| PATCH | A compatible fix |

A pre-release adds a hyphen after the patch number, as in `v0.2.0-beta.1` or `v1.1.0-rc.1`. Mark the matching GitHub Release with **This is a pre-release**. Do not rewrite a published tag, and do not reuse a version number to replace something already published. Ship a correction as a new version.

The maintainer chooses the first public tag:

- It may start at `v1.0.0` and treat that tag as the public baseline. [codex-agents-playbook v1.0.0](https://github.com/forgottenlab/codex-agents-playbook/releases/tag/v1.0.0) does this. entity-model-generator’s published tags are already in `v1.2.x`.
- Work that is still exploratory, or that should not promise a stable interface, stays on `0.y.z` or a pre-release suffix. Examples are [RouteQuay v0.1.0](https://github.com/forgottenlab/RouteQuay/releases/tag/v0.1.0) and [LaunchFlow v0.2.0-beta.1](https://github.com/forgottenlab/launchflow/releases/tag/v0.2.0-beta.1). `v0.1.0` is a common start, not a required one.
- Published tags stay as they are.

SemVer treats `0.y.z` as initial development and `1.0.0` as the start of a public API. A docs or scripts repository with no traditional API uses the maintainer’s public baseline. Do not switch to `0.1.0` only so the version looks more modest.

## 3. 🔁 Order of work

When a version is worth publishing, keep this order:

1. **Run the relevant checks.** Use the checks the project already has, including when it has no GitHub Actions. A passing run means those commands succeeded. It does not publish the version.
2. **Update the CHANGELOG first when the project keeps one.** Move the entries that belong in this version from `[Unreleased]` into a new `## [X.Y.Z] - YYYY-MM-DD` section, and leave an empty Unreleased section at the top. Open a pull request for that edit. A subject such as `docs: record X.Y.Z in changelog` fits. Tag after that pull request is merged.
3. **Create an annotated tag.** When there is a CHANGELOG, the tag has to point at the commit that already contains that version section, not an earlier commit. When the project does not keep a CHANGELOG, skip the previous step and tag the commit that is ready to publish.
4. **Create the GitHub Release** from the tag just pushed. Write the title and body. Upload assets and checksums when the project ships installable files.

Do not tag before the CHANGELOG is on the default branch. Do not create the Release and fill in the CHANGELOG afterward.

## 4. 📝 CHANGELOG

Keep a `CHANGELOG.md` once people follow versions. Early private work can rely on Git history and Release notes.

When a project already keeps a CHANGELOG, follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) instead of pasting the Git log:

- Leave `## [Unreleased]` at the top of the file.
- Publish a version as `## [X.Y.Z] - YYYY-MM-DD`. Use an ISO date, with newer versions first.
- Group entries by type. The usual names are `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, and `Security`. Omit a group that has no entries.
- Record changes a user would care about. Do not list merge commits or vague subjects.
- Technical entries may use concise English, as the playbook CHANGELOG already does. That does not change the language of pull request, Issue, or Release prose. The CHANGELOG is the version history. The Release is the note users read.

A release-preparation change only moves existing Unreleased entries into the version section. Do not fold unrecorded feature work into that diff. A GitHub Release does not replace the repository CHANGELOG.

## 5. 📌 Tag names and types

- The name is `vMAJOR.MINOR.PATCH`, with no emoji. A pre-release adds a suffix, such as `v0.2.0-beta.1`.
- Prefer an **annotated tag** from here on:

  ```bash
  git tag -a v1.0.0 -m "Codex AGENTS Playbook v1.0.0"
  git push origin v1.0.0
  ```

  The tag message is `project display name vversion`, with no emoji. The commands show how to create a new tag. They are not a request to rewrite a tag that is already pushed.
- Typing a new tag name into the GitHub Release form often creates a lightweight tag. For an annotated tag, create it with `git tag -a`, push it, and publish the Release from that existing tag.
- RouteQuay `v0.1.0`, PathPilot `v0.2.2`, and entity-model-generator `v1.2.1` and `v1.2.2` are annotated tags. Lightweight tags that are already published stay as they are, including playbook `v1.0.0` and LaunchFlow `v0.2.0-beta.1`.

## 6. 📣 Release title and body

### Title

Use `project display name vversion`, with the same version as the tag, and no emoji by default. As a format example, the Git tag is `v0.2.0`, the annotated tag message is `RouteQuay v0.2.0`, and the GitHub Release title is `RouteQuay v0.2.0`. Other examples:

- `Codex AGENTS Playbook v1.0.0`
- `RouteQuay v0.1.0`
- `LaunchFlow v0.2.0-beta.1`

A later version may add a short note after the version, for example `PathPilot v0.2.2 — Safer installer suggestions and isolated state`. A new Release should make the project name and version obvious, rather than using a title that is only `v1.2.2 - …`. Already published titles follow the Historical Releases rule below.

### Body language

Maintainer-written Release notes start in Simplified Chinese. The last human-written technical section is `## English Summary`. The summary should stand on its own: what this version is, the limits that matter, and any install or verification note a reader needs.

An entirely English body can omit the English summary. Do not write a new Release with English first and `## 中文说明` at the end, and do not label the English portion `#### English`. Already published notes follow the Historical Releases rule below.

### Body headings

The GitHub Release page already has its own title, so the body must not repeat the project name and version as an H1. Start the body with the version positioning and introduction.

Use H2 for main sections. Existing semantic emoji are allowed on those headings. Use H3 for subsections. Keep `## English Summary` in that fixed form, with no emoji.

These body-heading rules do not change the heading conventions of README files, standalone technical documents, or CHANGELOG files.

### What the body covers

Write for users. Do not paste the CHANGELOG or the Git log. A body usually includes:

1. What this version is: a first public version, a fix, or a pre-release.
2. The capabilities, changes, or limits a user needs to know.
3. Where to install or start. A docs or scripts repository can link to the Chinese README.
4. When there are installable assets: file names, platforms, checksums, and whether this is a pre-release.

### Docs or scripts, and installable assets

| | Docs or scripts repository | Repository with downloadable binaries or installers |
|---|---|---|
| Tag | Recommended, as a fixed version | Needed |
| GitHub Release | Optional; a short note helps when someone will read it | Recommended, with notes |
| Assets | Usually none; GitHub supplies the source archives | Upload the installer or runtime package |
| Checksums | Not needed when there are no assets | Provide `SHA256.txt` or an equivalent list |
| Pre-release checkbox | Only when that version is itself a beta or rc | Required for a pre-release |
| Body length | May be very short | State the platform, scope, known limits, and install steps |

### Historical Releases

Do not batch-edit historical Releases by default. A typography-only correction to an already published Release requires separate authorization. That correction must not change version facts, the tag, or release assets.

## 7. 🤝 The pull request that prepares a release

A pull request that only records a CHANGELOG section still uses the [central PR template](../../.github/pull_request_template.md) and handbook [section 6](README.md#6--pull-requests). Do not drop either required section when the diff is only a few lines:

- `## 改动 / What changed`
- `## 检查 / How it was checked`

`## 范围与限制 / Scope and limitations` stays optional. Remove it when there is no important boundary. For a maintainer writing primarily in Chinese, `## English Summary` is the last human-written technical section. Separate local results from GitHub CI. If the repository has no Actions, say so, and keep the checks section.

That pull request only moves entries already written under `[Unreleased]` into the version being published. Do not include unrecorded feature work in the same diff, and do not create the tag or the GitHub Release in that pull request.

Commit subjects, commit bodies, merge methods, and the authorization required before rewriting history stay with handbook [section 4](README.md#4--commits) and [section 6](README.md#6--pull-requests). This document does not add a second set of those rules. Use a concise English Conventional Commits subject and omit `(#N)`, for example `docs: record 1.0.0 in changelog`.

A follow-up that is still the same logical change can stay on the same branch. Open another pull request for a later correction that should stand on its own.

## 8. 📎 Examples

### 8.1 First public Release of a docs repository

Title: `Codex AGENTS Playbook v1.0.0`

```markdown
首个公开版本。提供 Codex 三档规则、ChatGPT 配套指令、Grok Build Strict 安装，以及 Grok Bot `playbook-strict` 技能导出。公开模板保留占位符，私人路径在安装时填写。

需要 Git 和 PowerShell 7.2 或更高版本。安装步骤见 [README.zh-CN.md](https://github.com/forgottenlab/codex-agents-playbook/blob/main/README.zh-CN.md)。

## English Summary

First public release. It packages Codex profile installers, the ChatGPT companion, Grok Build Strict installation, and the Grok Bot `playbook-strict` skill export. Public templates keep placeholders; private values are filled at install time. See the Chinese README for install commands.
```

The matching CHANGELOG only needs the version placed like this:

```markdown
## [Unreleased]

## [1.0.0] - 2026-12-01
```

List the `Added`, `Changed`, and other entries that moved out of Unreleased under that heading.

### 8.2 A later fix

Title: `示例项目 v1.0.1`

```markdown
这是 `v1.0.0` 之后的修复版本，主要修正安装说明中的一处路径描述，并补上遗漏的检查说明。安装方式与上一个版本相同。

## English Summary

Patch release after v1.0.0. It corrects a path description in the install docs and records a missing verification note. Installation is unchanged.
```

When the later version ships installable assets, name the downloads and checksums in the Chinese body, and name the asset files and platforms in the English summary. A pre-release also says that it is not a stable version, and the Release is marked as a pre-release.

### 8.3 A pull request that only changes the CHANGELOG

Title: `docs: record 1.0.1 in changelog`

```markdown
## 改动 / What changed

将 `[Unreleased]` 中与 1.0.1 相关的条目记入 `## [1.0.1] - 2026-12-15`，并在文件顶部保留空的 Unreleased 段。本 PR 只改 `CHANGELOG.md`，不打标签、不发布 GitHub Release。

## 检查 / How it was checked

在 Linux 上运行 `pwsh -NoProfile -File .\scripts\Test-Repository.ps1` 已通过。仓库没有 GitHub Actions。

## English Summary

Move the Unreleased notes for 1.0.1 into a dated 1.0.1 section and leave an empty Unreleased section above it. This PR only updates CHANGELOG.md; it does not tag or publish a GitHub Release. Repository tests passed locally; there is no GitHub Actions workflow.
```

The example has no important boundary, so it omits `## 范围与限制 / Scope and limitations`. Both required sections stay.

## 9. 📖 References

- Handbook sections 4, 6, and 8: [README.md](README.md)
- [Release notes template](../templates/release-notes.md) for the body layout.
- Central PR template: [.github/pull_request_template.md](../../.github/pull_request_template.md)
- Conventional Commits 1.0.0: https://www.conventionalcommits.org/en/v1.0.0/
- Semantic Versioning 2.0.0: https://semver.org/spec/v2.0.0.html
- Keep a Changelog 1.1.0: https://keepachangelog.com/en/1.1.0/
- GitHub — About releases: https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
- GitHub — Managing releases: https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository
- Git tags: https://git-scm.com/docs/git-tag
- GitHub CLI release notes: https://github.com/cli/cli/blob/trunk/docs/release-process-deep-dive.md
