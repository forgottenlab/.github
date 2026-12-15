# 📘 ForgottenLab Engineering Handbook

[English](README.md) | [简体中文](README.zh-CN.md)

Lightweight Git and GitHub defaults for a solo maintainer. External contributors can use the same rules later. The same defaults fit Java, Python, web, and public repositories. The process stays small: no required reviewer, no required CI, and no release for every change.

This handbook is guidance, not automatic configuration of CI, branch protection, releases, or repository permissions. This public `.github` repository supplies supported default community health files, including contribution guidelines and Issue / Pull Request templates, to repositories owned by the account that lack their own corresponding files. The handbook itself is not automatically copied into other repositories. See [GitHub default community health file rules](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

## 1. 📖 Terms

| Term | Meaning |
|---|---|
| Repository | The project files and their history |
| Commit | A recorded snapshot of a change |
| Branch | A line of work. `main` is the primary line |
| Issue | A tracked problem, request, or task |
| Pull request | A proposed change, ready to merge or discuss |
| Actions | Optional automation for one repository |
| Tag | A Git name for one commit, usually a version |
| Release | A GitHub page that presents a tagged version |
| Package | A published library or build, only when a project needs one |

## 2. 🛠️ Everyday Git

1. `git status`
2. `git diff`
3. Stage the intended files by path, for example `git add path/to/file`
4. `git diff --cached`
5. `git commit`
6. `git push` when that work is ready to share

Read the diff before committing. Secrets, local configuration, and unrelated edits stay out of the commit.

Low-risk owner work can go straight to `main`: documentation, a typo, or a small fix whose cause is already understood.

Use a branch for work that is large, experimental, easy to discard, or meant for someone else to read first.

## 3. 🌿 Branches

`main` is the primary branch and can receive direct low-risk commits.

Optional prefixes when a name helps:

- `feat/…`
- `fix/…`
- `docs/…`
- `refactor/…`

A clear name without a prefix is fine. Push a branch when you want a backup, another machine, or a pull request. A short experiment can stay local.

Versions are marked with tags. Long-lived release branches are not needed by default; individual projects may add them when necessary.

## 4. 🧾 Commits

Use a lightweight [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) subject:

```text
type: short description
```

| Type | Use |
|---|---|
| `feat` | User-visible behavior |
| `fix` | A defect fix |
| `docs` | Documentation only |
| `refactor` | Restructuring without an intended behavior change |
| `test` | Tests only |
| `chore` | Other maintenance |
| `build` | Build or packaging setup |
| `ci` | Automation setup |
| `style` | Formatting only |

`feat`, `fix`, and `docs` cover most commits. Add `build`, `ci`, or `style` only when they fit. Mark published versions with tags and keep release preparation under the type that describes the work. For new commits in ForgottenLab’s public technical projects, use a short, imperative English Conventional Commits subject from the first `git commit`. Each commit should capture one coherent change. Omit the PR suffix (#N) and unnecessary Issue or PR numbers from the subject. Keep accurate historical messages in their original language. This guidance applies to maintainers and development assistants, with project and upstream exceptions and no mandatory linting.

Ordinary commits and squash commits use the same body rules. Decide from the actual change, regardless of the type prefix.

- **Subject only.** Leave the body empty when the subject and diff explain the change and there is no lasting context to record. Common examples include typos, small documentation or UI changes, routine dependency updates, and fixes with an obvious cause.
- **Subject and body.** Add one to three short paragraphs, or a few bullets, for non-obvious behavior or root causes, design or architecture decisions, compatibility, security or permissions, migration, rollback, or essential verification. Write new technical bodies in concise English. Published history keeps its original messages. Apply the merge rules to any new squash prepared from older non-English text. Commit bodies have no fixed headings or translation requirement. Keep PR sections, repeated subjects, full test lists, handoffs, session records, and interim notes in their own records.
- Preserve real, verified Git trailers, including existing valid `Co-authored-by` entries. Keep required trailers even when the technical body is empty. Add attribution only when it is verified.

**Subject only.** `fix: keep the Basic sidebar brand title unclipped` was the final [LaunchFlow #4](https://github.com/forgottenlab/launchflow/pull/4) message. Its Extended description was empty.

**Technical body.** [RouteQuay #13’s original commit](https://github.com/forgottenlab/RouteQuay/commit/4a27e9dbebf90141d1330eeed203fe212d3f37f2) used this structure. The example paraphrases its body. The actual squash preserved the full original message and both verified trailers.

```text
feat: group issued clients in local metadata

Keep group membership on the operator’s machine and use it to select
members for export. Editing a group leaves remote clients unchanged.
```

## 5. 💬 Issues

Choose the project's maintenance communication language in this order. It guides the issue body.

1. Follow the language explicitly declared by the project. Project-specific conventions take precedence over the central defaults.
2. If there is no declaration, maintainers can use the project's main user documentation and contribution guide to make a judgment. An English README, bilingual READMEs, or the programming language alone cannot determine the maintenance language.
3. If the language is still unclear, use ForgottenLab's default of Simplified Chinese.

Maintainers apply this guidance when writing. GitHub does not automatically detect or switch the language for a project.

For maintainer issues in public technical projects, prefer a concise, descriptive English title. Follow any explicit project or upstream title policy. For example, a project primarily serving Chinese-speaking users can use Chinese titles. Describe the problem or request directly and omit category prefixes such as `bug:`, `enhancement:`, `feature:`, `docs:`, or `[Bug]`.

The title and body can use different languages. Maintainers can write the issue body in Simplified Chinese or English, using the project's maintenance language as a guide. For a Chinese body, include a brief English summary of the problem, request, test results, or main conclusion. Follow the placement rules for the writing mode below. Full translations are optional.

Accept external contributions in English or Simplified Chinese, including titles in either language. An English summary is optional for external contributors. Apply this guidance to new writing and retain existing issues in their original language. The preference adds no language checks.

Before opening a public issue or pull request, search the relevant open and closed issues, pull requests, enabled Discussions, and the upstream project's official feedback channels. Follow the target project's contribution guide and templates. When the same problem is already tracked, add evidence that changes what is known, such as another affected environment or version, logs, test results, a narrower cause, a boundary case, or a verified fix. Open a separate issue for a materially different problem, a regression after a fix, or when upstream guidance calls for a new thread.

Record the category with GitHub Issue Types. Prefer available native types such as Bug, Task, and Feature.

Use labels only for extra classification beyond the type and title. Avoid labels that duplicate native Issue Types. Prefer short, stable English names that are easy to understand across projects when adding or maintaining labels. Each project can keep its own label set, with exceptions for upstream compatibility or special workflows. Existing labels, including Chinese labels, can stay as they are. The central repository does not synchronize labels, and its issue forms do not assign them.

This repository includes short Bug, Feature, Task, and Test & Validation forms in `.github/ISSUE_TEMPLATE/`. Each form sets the issue type and leaves the title empty. Test & Validation uses the Task issue type. A blank issue stays available. Projects can specify their own conventions in dedicated templates. If a repository defines valid issue templates or template configuration in its own `.github/ISSUE_TEMPLATE/`, GitHub uses that local configuration instead of the entire default template folder.

- Attach bug evidence to the original Bug issue.
- Record task verification results in the original Task or in the PR that implements it.
- Use Test & Validation for standalone tests, compatibility experiments, or performance evaluations. A separate issue is optional for each test.

### Structured issues from a form

Use the relevant YAML form for ordinary structured issues. GitHub serializes the answers into a Markdown body and uses the input field's `label` as an H3 (`###`). The form schema exposes no heading-level setting. A `type: markdown` block provides instructions in the form and is excluded from the submitted body. [Issue Forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms) · [Form schema](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema)

Within a Markdown field, prefer paragraphs, lists, and bold text. Use H4 (`####`) if a subheading is needed. Reserve H1 through H3 for the surrounding structure.

For a maintainer's Chinese body, put a brief paragraph introduced by `**English Summary**` at the end of the last Markdown-capable textarea you fill. The summary belongs to that field. GitHub may place generated sections such as uploads after it.

**Task form submission (text fields)**

```markdown
### 要做的事 / Work

导出时自动创建缺失的输出目录。

#### 完成条件

- 输出目录不存在时，导出仍能完成。

### 测试或验证结果 / Test or verification results

本地验证时使用一个尚不存在的临时输出目录，文件成功写入。

**English Summary**

Create a missing output directory during export. A local check confirmed that the file was written to a previously absent directory.
```

### Free-form issues

Use a blank issue or `gh issue create --body-file` for substantial tasks, architecture designs, phased research, or technical reports that need a complete Markdown structure. Select the appropriate available native Issue Type. Write H2 headings for main sections and H3 for subsections as needed. For a maintainer's Chinese body, write `## English Summary` as the last human-written technical section, at the same level as the other main sections.

**Free-form architecture task**

```markdown
## 背景与目标

导出目录不存在时，批量任务会在写入前中断。

## 设计与边界

写入前创建缺失的输出目录。

### 错误处理

保留权限不足和目标路径为普通文件时的明确错误。

## 验证计划

- 覆盖目录不存在、目录已存在和无写入权限三种情况。

## English Summary

Create missing output directories before export and preserve explicit failures for unwritable locations or file conflicts. Verify the missing, existing, and unwritable directory cases.
```

### Issue lifecycle

- **Completed** applies when the issue is resolved or the work is finished and the necessary verification is complete. Link a fix commit, PR, or test record, or summarize what was done when useful. Report unverified results as such.
- **Duplicate** applies when the issues are materially the same. Explain the relationship and reference the original issue. Use GitHub's native duplicate closure where available. A similar title alone is insufficient. [GitHub CLI duplicate closure](https://cli.github.com/manual/gh_issue_close)
- **Not planned** records a decision to defer or decline work. Briefly explain the reason and keep it distinct from a resolution.
- **Reopen or report a regression** after checking the root cause, affected version, and earlier discussion. Decide whether to reopen the existing issue or file a new one, and cross-reference related work.
- **Open or inconclusive** is appropriate when the evidence does not establish a resolution. Leave it open as needed. Inactivity alone is insufficient grounds to close it.

Use GitHub's native state, close reasons, and issue references. Add a PR link when relevant. A custom status, lifecycle label, or automatic closure rule is unnecessary.

### Filing issues with GitHub CLI

The GitHub web interface renders YAML Issue Forms with fields, validation, and upload controls. With `gh`, prepare Markdown and pass it with `--body-file`. The `--template` flag supplies starting body text. To fill and validate YAML form fields, use the web form. [GitHub CLI issue reference](https://cli.github.com/manual/gh_issue)

Replace `OWNER/REPO` with the intended repository. Use the title and body conventions above, including a short English summary for a maintainer's Chinese body. Prefer the repository's native Issue Type and omit unnecessary labels. Search first, then review the actual repository, title, and complete text before any public write. For existing issues, verify the issue number and current contents. A search or preview grants no write authorization.

```powershell
$repo = 'OWNER/REPO'
$title = 'Export fails when the output directory is missing'
gh issue list --repo $repo --state all --search 'export "output directory"'
Get-Content -LiteralPath .\issue.md -Raw -Encoding utf8
```

For example, `issue.md` could be a short Chinese body with an English summary.

```markdown
## 问题

导出目录不存在时，导出会失败。预期自动创建目录并完成导出。

## English Summary
Export fails when the output directory is missing. It should create the directory and complete the export.
```

Once authorized to create the issue, run the create command. Use `--type Bug` only when that native type is available and appropriate.

```powershell
gh issue create --repo $repo --title $title --body-file .\issue.md --type Bug
```

To add evidence to an existing issue, preview `evidence.md` first and use the actual issue number. The following command posts a new comment.

```powershell
# Replace 123 with the issue number to update.
$issue = 123
gh issue comment $issue --repo $repo --body-file .\evidence.md
```

To edit an existing issue, set the revised title or use `--body-file` with the complete reviewed body. Use only the option you intend to change.

```powershell
gh issue edit $issue --repo $repo --title $title
# Body-only edit, using the complete reviewed replacement body
# gh issue edit $issue --repo $repo --body-file .\issue.md
```

Check the result with `gh issue view`. After creation, set `$issue` to the number shown in the new issue URL.

```powershell
gh issue view $issue --repo $repo --json url,title,body,state,issueType,labels
```

## 6. 🤝 Pull requests

A pull request is optional for ordinary solo work.

Open one for a substantial change, a checkpoint before merging, or an external contribution. No independent reviewer is required. The author may merge their own pull request. Describe what changed and how it was checked.

In ForgottenLab's public technical projects, maintainers use a concise English Conventional Commits PR title that describes the actual change. Use the type that fits and omit `(#N)`. An Issue records the problem or request, evidence, and acceptance criteria. A commit records one coherent change and its durable technical context. The PR records the proposed change, design reasons, verification, compatibility, and risk. The merge method determines which messages enter Git history.

Maintainers default to Simplified Chinese technical prose. An entirely English PR is also allowed. External contributors can use English or Simplified Chinese, with an optional English summary. Follow explicit project conventions and local templates. The central defaults require neither full translations nor automated language checks.

### Preparing the commit and pull request

Keep each PR to one coherent change. Prefer one complete commit for a small fix, self-contained feature, or work that fits one commit. Multiple commits are fine for complex work, staged verification, or independently useful changes. Get authorization before amending, rebasing, or force-pushing. Before opening a PR, check the actual commit messages, commit count, and standalone PR body against their respective rules.

Follow the [default PR template](../../.github/pull_request_template.md) or the project's local template.

- `## 改动 / What changed` is required. Describe the actual changes and their reasons when useful.
- `## 检查 / How it was checked` is required. Separate local results from GitHub CI. Report failures, skips, and unverified items accurately.
- `## 范围与限制 / Scope and limitations` is optional. Keep it for material compatibility, safety, unfinished work, or release boundaries.
- `## English Summary` is required for primarily Chinese maintainer PRs. Make it the last human-written technical section. A platform-generated provenance footer may follow. Remove it for entirely English PRs.

Write the English summary so it stands on its own. Cover the actual behavior, durable technical limits, and any essential verification supported by the diff and recorded evidence. Omit the full test list, unnecessary local paths, and sensitive environment details. Keep enough context for PR readers. A change that needs a commit body can reuse the summary text after review. A simple change can still have a title-only commit.

Small PRs can use one line per required section. Larger ones can use subheadings, lists, tables, and evidence. Remove unused headings and placeholders. When a PR targets the default branch and should close an Issue, put `Fixes #N` or `Closes #N` in its body. Use `Refs #N` in a commit body when useful.

### Merge methods and messages

| Method | Use and final message |
|---|---|
| Squash and merge | Prefer for one logical change. Use an English Conventional Commits subject for the whole change and remove a prefilled `(#N)`. Follow the body decision below. |
| Create a merge commit | Preserve distinct commits and branch topology when they matter. GitHub's native `Merge pull request #N from ...` is valid. Leave the merge body empty by default or add brief English integration context. Keep detailed technical notes in their original records. |
| Rebase and merge | Keep the individual logical messages. GitHub creates new commit SHAs and updates committer information. A rebase adds no separate squash body and remains subject to authorization, branch protection, and rulesets. |

Keep **Default message** as the recommended per-repository squash setting. With one commit it uses the original title and body. With multiple commits it uses the PR title and commit list. **Pull request title and description** uses the PR title and body. Review the final fields for the chosen method. Repositories can keep multiple merge methods enabled. See [GitHub's squash settings](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests) and [merge methods](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges).

1. Apply the [commit body rules](#4--commits) first. Leave the technical body empty when the subject and diff suffice. Preserve necessary verified trailers even with an empty technical body.
2. For a single commit with an accurate, sufficient English message, reuse it in full. If the original has only a subject but needs a body, start with the PR English Summary. For a Chinese original, prepare a concise English body from the original, summary, and diff. Carry across unique technical information from the original.
3. For multiple commits, review the relevant messages and the combined diff. Use the summary when it accurately covers the whole change and add missing rationale, limits, or essential verification. Correct stale claims.
4. When reusing a summary, copy its text alone. Keep the heading, full PR body, and generated commit list out of Git history. Preserve all necessary verified trailers without duplication.

### Attribution and authorized CLI use

PR creator, Git Author, and Committer are separate roles. `Co-authored-by` records a verified co-author. `Signed-off-by` is a personal attestation, so never invent or add someone else's sign-off. `Assisted-by: Codex` is optional when the participation is verified and worth recording. It is a text trailer with no GitHub co-author or contribution-count guarantee. Preserve verified existing attribution, including Cursor trailers. Preserve useful platform footers and HTML provenance markers after checking links and public information. Each assistant uses its own native markers where applicable. An AI statement is optional. Omit promotional copy and assistant-specific labels. Never invent a participant or email address, and leave existing Git authorship intact.

Before merging, verify the repository, PR number, base branch, exact head SHA, diff, checks, readiness, final message, and explicit user authorization. Previewing a message does not grant merge authorization. Use `gh pr view`, `gh pr diff`, and `gh pr checks` for read-only checks. Once authorized, for a squash with a reviewed body file, use:

```powershell
gh pr merge $number --repo $repo --squash --subject $subject --body-file $bodyFile --match-head-commit $headSha
```

Check `gh pr merge --help` for the installed version and honor the repository's queue, protection, and approval requirements. Review the final message in the merge dialog when a title-only message or the repository's workflow makes the CLI outcome uncertain. See the [GitHub CLI manual](https://cli.github.com/manual/gh_pr_merge).

### Guidance for development assistants

In ForgottenLab repositories, read applicable project instructions and [central commit rules](#4--commits) before the first commit, and reread this section before opening a PR or preparing a merge message. Use project or task links to make the handbook discoverable. For upstream work, read the target project's rules first.

GitHub serves [supported community defaults](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) when the project lacks its own. They do not appear in its clone. An assistant's native instruction discovery is separate. Put the handbook link in an instruction file the chosen assistant actually reads, or supply it explicitly in the task.

For handoff, provide one proposed version. Use **PR Title** and **PR Body** for a PR, and **Merge method**, **Commit message**, and **Extended description** for a squash. Say to leave the description empty when appropriate. For a regular merge or rebase, identify the chosen method and whether it creates a separate message.

### Contributing to other projects

When opening an issue or PR in a repository maintained by someone else, use this order.

1. Follow the target project's explicit contribution guide, issue or PR template, maintainer instructions, repository development rules, and applicable official guidance.
2. If the project is silent, look at several representative recent open and merged PRs. Compare titles, bodies, commit subjects, merge practices, language, and maintainer feedback before treating a pattern as an established convention.
3. If there is no clear pattern, use a clear English title and a body the target community can understand. Describe the work and its verification accurately.

The target project decides whether to use a title prefix, English summary, template, or squash merge. If its guidance conflicts or is unclear, flag the uncertainty and leave upstream rules to its maintainers.

## 7. 🧪 Checks and automation

Add GitHub Actions when a repository benefits from a repeatable check. A small or early repository can stay without CI. Before a meaningful release, run the checks the project already has, even when there is no Actions workflow.

A green check means those commands passed in that run. Tagging, publishing a Release, and deploying remain separate decisions. If a workflow publishes anything, start it from a tag or a manual run.

Start with one useful job. Add more only for a real need.

Keep raw CI logs and large build outputs in Actions artifacts or an appropriate report location. In the issue, summarize the outcome and link to the evidence. Remove secrets, tokens, private data, and sensitive internal configuration before uploading public attachments. Issue forms accept specific file formats and allow up to 10 MB per image and 25 MB per accepted document, text file, or archive. See [GitHub's issue form upload limits](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema#supported-file-types-and-size-limits).

### Test evidence and Job Summary

When one job runs tests in several stages that share a report directory, preserve each stage's reports before a later stage overwrites them. Keep the reports of failed stages as well. A green job conclusion shows that the commands passed in that run. It does not by itself show that the preserved evidence is complete. Judge evidence completeness against the reports the run was expected to produce.

By default, keep evidence collection separate from the test gate. The original test or check steps decide the job conclusion. Preserve that result even when evidence handling fails: a report copy, summary, or upload failure must not hide, replace, or rewrite the original test result. Do not add a hard gate for evidence completeness unless the project has an explicit acceptance requirement. A project may still add such a gate when its own acceptance needs call for one.

Use the Job Summary for a short, readable view of what the run actually covered: each stage's outcome, available counts, failed tests, skipped test cases, stages that were skipped or not run, and missing reports. Keep raw reports and large logs in Actions artifacts. When someone needs to reproduce the conclusion, link to the run and its artifacts from the issue or pull request. The Job Summary describes the preserved evidence. It does not by itself show that a release is ready or that compatibility is complete.

#### Job Summary example

This example is illustrative and works across test tools. It is not a required template, and its numbers are not results from an actual run.

```markdown
## CI evidence (example only)

These rows and numbers are illustrative, not results from an actual run.
Check completeness against the reports this run was expected to produce.

| Stage | Stage outcome | Evidence | Passed | Failed | Skipped test cases |
| --- | --- | --- | ---: | ---: | ---: |
| unit | success | present | 35 | 0 | 0 |
| integration | failure | present | 20 | 1 | 2 |
| platform | skipped | not expected | N/A | N/A | N/A |
| packaging | not run | missing | N/A | N/A | N/A |
```

A skipped stage did not run, so it has no test counts. A skipped test case belongs to a stage that did run. Use `N/A` or a dash for unknown or inapplicable counts, not zero.

## 8. 📦 Versions and releases

Tag a version when it is meaningful to you or to a user. Skip tags for typos, private notes, and unfinished work.

Use semantic versions, `MAJOR.MINOR.PATCH`. Write the Git tag as `vMAJOR.MINOR.PATCH`. Do not use calendar versions such as `v26.12.1`.

| Part | Change |
|---|---|
| MAJOR | A breaking change |
| MINOR | Compatible new behavior |
| PATCH | A compatible fix |

For example, `v0.2.0` adds compatible behavior, and a later fix is `v0.2.1`. A pre-release adds a hyphenated suffix, such as `v0.2.0-beta.1`, and the matching GitHub Release is marked as a pre-release. The first public tag may be `v1.0.0` or `0.y.z`, such as `v0.1.0`. Do not rewrite a tag that is already published.

Prefer annotated tags from here on. The tag message uses `project display name vversion`:

```bash
git tag -a v1.0.0 -m "Codex AGENTS Playbook v1.0.0"
git push origin v1.0.0
```

When a version is worth publishing, run the relevant checks, update the CHANGELOG if the project keeps one, create an annotated tag, then create the Release. If the project keeps a CHANGELOG, the tag points at the commit that already contains that version section.

Create a GitHub Release when users need notes or downloadable files. A tag can exist without a Release. Early versions can ship source first. Put published binaries on the Release, and keep generated build output out of source history.

Name the Release `project display name vversion`, for example `Codex AGENTS Playbook v1.0.0`. Maintainer-written notes start in Simplified Chinese and end the human-written text with a self-contained `## English Summary`. Write for users. Do not paste the whole CHANGELOG.

Keep a CHANGELOG once people follow versions. Record changes that matter to users. It is not a dump of the Git log, and a GitHub Release does not replace it. Early private work can rely on Git history and Release notes.

A pull request that only prepares the CHANGELOG still uses the central template, including `## 改动 / What changed` and `## 检查 / How it was checked`. Commit messages and merge methods stay with [section 4](#4--commits) and [section 6](#6--pull-requests).

Use GitHub Packages only when the project publishes a library or an installable build.

For tag form, CHANGELOG style, how docs or scripts repositories differ from repositories that ship installable assets, and Release body examples, see the [Tag and GitHub Release Standard](RELEASE.md).

## 9. 📝 Documentation

A public README should say what problem the project solves, what it does not do, how to use it, and which license applies. Add features, install steps, configuration, examples, tests, and a roadmap when they help. Explain a command before asking someone to run it.

See the [Documentation Design Standard](DOCUMENTATION.md) for bilingual filenames and navigation, badges, shared components, and optional AI reading indexes. Detailed notes can stay in one language.

Add `CONTRIBUTING` when other people send changes. It can point to this handbook.

A public repository should include a license file when the work is meant to be reused. See the [Licensing Standard](LICENSING.md) for how ForgottenLab chooses, declares, and reviews licenses. This `.github` repository does not license other projects.

## 10. 🔐 Security

- Keep tokens, passwords, private keys, and private machine configuration out of commits and issues.
- Leave `.env`, `secrets/`, and local credential files untracked.
- Read `git diff` before every commit.
- Back up before a change that is hard to undo, and give a restore step when you can.
- State a destructive action plainly. Do not stop or replace an existing service unless the user asks.
- A tool that writes configuration or restarts a service should be testable without touching the real environment.
- Treat publishing, force-push, history rewrite, and deletion of shared work as their own decisions.
- Leave unrelated work untouched.
- Passing tests, creating a tag, and deploying are three separate steps.

Do not disclose unpatched vulnerabilities or exposed secrets in public issues. A dedicated private reporting channel has not been configured.

## 11. 🧭 Defaults

- Primary branch: `main`, including direct low-risk commits
- Branches and pull requests for large or shared work
- No required reviewer
- CI only where a repeated check helps
- Versions when they mean something
- Descriptive issue titles, native issue types, few labels

Start from a real problem. Prefer the safer default. Explain a command before running it, back up before changing something hard to undo, and test before you publish. Document for your future self and improve through real feedback.

### Reuse-first development

Before starting a substantial feature or a standalone project, check what the current project, other ForgottenLab repositories, and the relevant open-source ecosystem already provide. Use official documentation and upstream components to verify fit and licensing. Start with what can be used directly. Consider extending or fixing an existing project, contributing upstream, or combining projects or reusing a module before starting a new repository.

A new project can have independent value as a learning experiment or because it needs a different architecture, safety boundary, compatibility target, or clear innovation. Keep the research proportional to the decision. A routine fix needs only a focused check.
