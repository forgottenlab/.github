# 📝 ForgottenLab Documentation and Discovery Standard

🌐 **English** · [简体中文](DOCUMENTATION.zh-CN.md)

> Use a consistent, restrained visual language for readers and stable, parseable structures for tools. Facts, evidence, and project boundaries take precedence over presentation.

## 🎯 1. Scope and precedence

Apply these defaults to new and normally maintained public documentation in ForgottenLab-owned projects. Preserve useful existing structure and project identity. Follow upstream conventions for external contributions. This documentation layer does not change existing engineering governance:

- Git, issues, PRs, commits, squash, safety, and testing: [Engineering handbook](README.md).
- Versions, tags, release language, and assets: [Release standard](RELEASE.md).
- Licensing and publication boundaries: [Licensing standard](LICENSING.md).
- Explicit project conventions, parser compatibility, and external standards take precedence over visual preferences.

Maintainers copy and fill templates using project facts. GitHub separately supplies supported default community files, such as contribution guidance and issue or PR templates, when the target repository lacks its own. Project READMEs and Release bodies are filled separately. Do not change application behavior, versions, published history, or release assets merely to align appearance.

## 🧭 2. README structure

Center the top of a reader-facing public project README on GitHub. Use the project display name as the single H1, followed by a standalone one-sentence description, bilingual navigation when both versions exist, and any essential badges. A project logo is optional. Use simple HTML (`<h1 align="center">` and separate `<p align="center">` blocks) as shown in the [shared components](../templates/COMPONENTS.md).

Keep the body, section headings, tables, lists, and code blocks in native Markdown with default left alignment. This layout applies only to the project README header. CHANGELOG, `llms.txt`, `AGENTS.md`, fixed engineering headings, and machine-parsed files retain their own formats.

When the README has several frequently used entry points, consider a separate `<p align="center">` block for quick links after language navigation and badges, before the body. Use plain text links separated by `·`, typically 3–6, and prioritize tasks such as installation, quick start, downloads, usage, configuration, and finding docs. Omit a separate navigation heading, badge-style buttons, and table layouts. List only high-value entries and keep important risk notices visible in the body. Match link purposes and order across both languages. See the [navigation components](../templates/COMPONENTS.md#document-navigation--文档导航).

For readers or tools that do not support HTML, or when a project has an explicit layout convention, use the [plain Markdown fallback](../templates/COMPONENTS.md#plain-markdown-fallback--普通-markdown-回退). Use a Markdown H1, a plain description, Markdown language links, and linked badge images. If using quick links, put plain inline Markdown links separated by `·` in the same position. Verify the native GitHub Outline and existing heading links when changing a header, and check light and dark modes when adding a logo or badges.

Explain the problem, audience, current capabilities, and material limits near the top.

Choose relevant sections: capabilities, minimal example, requirements, installation, configuration, architecture, testing, documentation, roadmap, safety, contribution, and license. Small projects need not include every section. Mature libraries may retain detailed API, migration, and compatibility material. Link to authoritative details rather than duplicate them or remove valuable existing content.

Libraries, desktop tools, CLIs, documentation/rules projects, and demo sites share visual conventions, not a mandatory section order. Desktop tools prioritize real screenshots and downloads; libraries prioritize dependencies, minimal examples, and compatibility; CLIs prioritize requirements and a safe minimal example; demo sites prioritize demos and scope.

## 🌐 3. Bilingual navigation

For new bilingual projects, default to English `README.md` and Simplified Chinese `README.zh-CN.md`. Preserve existing default languages and filenames. Do not rename files or change the default language just for visual uniformity.

Use semantic navigation: one 🌐, bold unlinked current language, relative link to the other, `·` as separator, English first. Copyable snippets are in [Shared components](../templates/COMPONENTS.md).

Keep core facts, important limits, badges, and corresponding heading semantics aligned. Detailed documents may begin in one language; label other-language links and never invent translations. Full line-by-line translation or two duplicated knowledge bases are not required.

## 🎨 4. Visual language and badges

Use **brand-colored two-tone Shields.io `flat-square` badges** for technology and platform attributes. Put the technology name and its verified logo on the neutral dark-gray left segment. Use the right segment for a meaningful version or attribute on a brand color or a readable shade of that color. When no brand color is established, use the coordinated color in the [component catalog](../templates/COMPONENTS.md). Keep a consistent height and compact spacing.

Start with the target technology’s Simple Icons slug and check that the delivered Shields SVG includes the correct icon. Check the brand’s usage terms as well. If a slug is unavailable, consider official artwork under the applicable conditions. If the match, rendering, or permission remains unclear, keep the badge text and color and omit the logo. Java and OpenJDK have distinct identities, as do Spring, Spring Boot, and Spring AI. Keep CI, tests, releases, licenses, and lifecycle badges in the classic engineering style with status or category colors. Typically choose 3–6 essential badges. Smaller projects may use fewer.

Select technology/platform, real CI, version when useful, and license in that order. Dynamic CI and release links must refer to actual workflows and releases; do not hard-code passing status. Distinguish minimum, tested, and current dependency versions. Do not claim unverified compatibility. Licensing follows the actual LICENSE and grant. Include plain text for technology, requirements, licensing, and state; images are not the sole source. Use meaningful alt text and valid links. Avoid redundant or promotional badges.

Reader-facing main headings may use one semantic emoji in READMEs, releases, guides, architecture, testing, and future roadmaps. Use [Shared components](../templates/COMPONENTS.md) for the reference vocabulary and palette. Keep lower-level headings and prose restrained. Corresponding translations use the same emoji. Check TOCs, anchors, and cross-document links before renaming headings.

Do not decorate fixed issue/PR headings, `English Summary`, commits, tags, LICENSE, machine-read configuration, or CHANGELOG version/category headings. Keep the Release page title under the release standard. The Release body must not repeat that title as an H1; major body sections may use emoji. GitHub Alerts are for meaningful risks, notes, and limitations.

## 📚 5. Navigation and sources of truth

Start with a clear Markdown heading hierarchy and the native GitHub Outline. Choose or combine navigation patterns based on each document’s purpose, reader lookup needs, and maintenance cost. Documents in the same repository can use different patterns.

| Flexible guideline | Navigation to consider |
| --- | --- |
| Up to roughly 100 lines and at most 5 main sections | Native GitHub Outline |
| About 100–250 lines, or several frequently used entry points | README quick links |
| Around 250 lines or more, or more than 8 main sections | Explicit TOC |
| About 5–10 or more independently maintained public documents | Multi-document index |
| Extensive guides, API and versioned material, and complex search needs | Standalone documentation site |

These conditions can overlap. Treat the figures as guidance and keep them out of mandatory thresholds, maturity levels, automatic document splitting, and CI checks.

- **Explicit TOC.** Use for long research reports, guides, and reference docs that readers frequently navigate across sections. Put it after a short introduction and before the main content in most cases. Use the plain bold label `**Table of contents**` or `**目录**` and omit an H2 label. Keep it left-aligned and use an unordered Markdown list of main H2 sections by default, with H3 entries where useful. Use numbering when steps follow a clear sequence. Keep it expanded by default and consider collapsing it only if the TOC itself takes up too much space. Quick links and a TOC can coexist. Avoid listing the same links in both. See the [navigation components](../templates/COMPONENTS.md#document-navigation--文档导航).
- **Multi-document index.** Reuse existing README documentation navigation and indexes first. If the README cannot clearly organize multiple standalone documents, link from it to `docs/README.md` or an existing equivalent and provide a translation when useful. Group links by reader task, using clear link names and brief descriptions of their purpose. Avoid mirroring the directory tree or copying full authoritative content.
- **Standalone documentation site.** Consider one when repository Markdown cannot meet complex categorization, versioning, and search needs and the project can maintain a site. Keep the essential project introduction and usage entry points in the repository README.

Build each language’s TOC from its actual sections. Anchor strings may differ. Label the target language for links to single-language detail and follow the translation guidance in section 3. Use real relative paths for internal links and explicit HTTPS URLs for external links. When changing headings, paths, or the order of repeated headings, check existing TOCs, anchors, cross-file links, and known external references. Keep compatibility anchors when needed and verify their uniqueness and rendering. Preserve the default language, existing filenames, and fixed machine-parsed structures when aligning visual presentation.

- README owns the introduction and usage entry point. Build manifests, code, usage and compatibility documents own actual requirements, dependencies, and interfaces.
- Testing docs or existing public reports own test commands and evidence. Record environment, version/commit, result, and scope; mark unverified items.
- Tags, Releases, and checksums establish published artifacts. CHANGELOG records version changes; Release explains them to users.
- Roadmaps record planned work. Progress logs record dated events, not substitutes for current implementation or acceptance evidence.
- AGENTS.md is a development instruction entry point. Public reading indexes grant no authority. Keep private `.ai/` history and local configuration out of public indexes.

Use searchable Markdown headings, language-tagged fences, real paths, and explicit links. Give important images alt text and understandable prose. Use tables for comparison, not large HTML structures in place of text. Distinguish implemented, verified, experimental, planned, and limited; implemented does not mean verified.

## 🤖 6. AI reading index (pilot)

Markdown is suitable for reading but does not guarantee discovery, correct retrieval, or verification. Improve native navigation first, then pilot a repository-root `llms.txt` in a complex project such as SmartORM. This is an adaptation of the [llms.txt v2.1 proposal](https://llmstxt.org/), not a mandatory standard, ranking guarantee, or access authorization.

Use the [llms.txt template](../templates/llms.txt): H1 project name, a short blockquote, necessary context, and H2 sections of Markdown links. Prefer publicly readable Markdown source; verify raw HTTPS repository URLs. Use the default branch for current docs, a version tag or pinned SHA for fixed-version docs, and the exact SHA or dated public report for historical verification evidence. A GitHub Pages project may separately deploy llms.txt at its actual site path; a repository-root file alone does not publish a website endpoint. Verify hosting before adopting the v2.1 Base URL or HTML/HTTP link relations; the repository pilot does not depend on these mechanisms.

Curate useful real documents with link descriptions. Do not duplicate a full README, API, or log. Exclude private material, secrets, local paths, and unpublished reports. Distinguish releases from development and plans from facts. Do not use llms.txt as AGENTS.md or include behavior-control instructions or marketing claims.

Compare A: README; B: README + documentation index; C: B + llms.txt, with the same project, fixed SHA, questions, model, and access permissions. Record factual accuracy, valid evidence links, false implementation claims, version confusion, and retrieval cost (calls/time/observable tokens). Separate explicit index use from unprompted discovery. Do not claim improvement without measurements or roll out based on one result.

Separate internet project discovery from retrieval inside a known repository. Discovery concerns whether an unknown reader can find the project through repository metadata, the public README, and crawlable pages; metadata rules are in section 7. Retrieval inside a known repository concerns locating authoritative facts after the repository is known. Do not treat a third-party indexing request as evidence of search ranking.

Native navigation comes first and remains authoritative. Keep the README and, where needed, the documentation index complete, with working relative links and clear sources of truth. External generated content must not replace project source, README, `docs/`, CHANGELOG, LICENSE, or release records.

Keep repository-root `llms.txt` an optional pilot. Continue it only where the documentation set is complex enough to benefit from a curated index, native navigation already exists, and the maintainer will keep the links current. Do not require it for every project, and do not present it as a ranking mechanism.

Treat wikis, summaries, and answers generated by an external service as third-party explanations, not authoritative project facts. If public documentation mentions such an entry, identify it as external and auxiliary, and keep the link to the native documentation. Do not copy generated prose into authoritative documents without human verification and a source label.

DeepWiki is not a mandatory documentation entry and does not replace authoritative project material. It may be offered as an optional external auxiliary knowledge entry. Before optional adoption, verify the indexed revision or an equivalent version identifier, spot-check accuracy and evidence links against a fixed question set, and confirm that native navigation still lets a reader finish the task if the external entry is removed. Creating or refreshing an external index, connecting an account, or using a paid service requires separate authorization.

By default, place an optional external auxiliary entry as a plain text link in the documentation navigation, not among the README badges. After actual verification and separate approval, an official badge may be adopted; the badge form is not permanently prohibited. Leave the existing badge row unchanged unless a badge change is separately approved. Badge rules remain in section 4.

Review image-badge rendering and automatic refresh as separate acceptance items. Successful image rendering does not prove automatic refresh, and a rendering failure does not by itself establish refresh behavior. If the official image badge does not render on the target host, do not add it. A plain text link may keep the entry reachable, but it is not evidence of automatic refresh and must not be described as triggering refresh.

Defer a third-party documentation service until its use meets that service's eligibility requirements and has separate authorization. Deferral is not acceptance. Keep current pricing, account policy, refresh thresholds, and specific service failures in research records rather than in this standard.

Record the project revision, question set, answering system, tool permissions, and explicit versus automatic discovery when reporting a retrieval experiment. Disclose missing raw output and any restoration from execution records. Do not treat scores from different answering systems or contexts as a strict performance comparison. Do not estimate unmeasured cost. Do not turn one result into an organization-wide requirement.

Use project-scale suggestions only as qualitative references. Do not describe them as completed cross-project scale measurements.

## 🔎 7. GitHub metadata

Default to a concise English repository description, optionally followed by Chinese when space permits. Explain real purpose and key technology without unverified promises. Select relevant, factual Topics without duplication; no fixed count. Homepage points to a maintained site or documentation. Align metadata with the README without changing project facts for style.

Review metadata per owned public repository and propose changes. Remote writes require separate authorization. Do not batch-edit forks, private repositories, or upstream projects publicly.

## 🧩 8. CSS-like reuse without duplicated authority

Use the [documentation reuse decision](DOCUMENTATION-REUSE.md) when adapting an existing repository. It records the component revision, project exceptions, review and rollback procedure, and the authoritative sources for deeper documentation.

The central standard defines rules, [Shared components](../templates/COMPONENTS.md) owns reusable symbols and badge snippets, and the [template catalog](../templates/README.md) owns document skeletons. Individual repositories own project facts. Ordinary GitHub Markdown has no general shared CSS, cross-repository include, or runtime variable-substitution mechanism. Materialize templates with verified values; central edits do not update every README automatically.

Read templates on demand at the chosen revision. Obtain facts directly from pom.xml, pyproject.toml, package.json, workflows, licenses and publication records. Reconsider generation when repeated maintenance costs justify the dependency. A candidate must support preview, scoped updates, idempotence and protection of handwritten content.

Roadmaps describe plans, progress logs record dated events, CHANGELOG records versioned changes, and README is the current entry point. Link each reader to the maintained source. Keep internal handoffs private.

## ✅ 9. Review and rollout

The central standard and templates are the first step. Later phases require separate authorization.

- Phase 2 pilots SmartORM. Verify build, license, and CI facts, align bilingual navigation, and test the optional index. Check GitHub light and dark rendering and links.
- Phase 3 aligns README, badges, language navigation, descriptions, and Topics in approved public owned repositories.
- Phase 4 reviews roadmaps, progress logs, CHANGELOG, architecture, testing, and internal context.
- Phase 5 evaluates component generation or documentation checks if recurring maintenance costs justify them.

Acceptance: accurate facts, language alignment, working badges and links, no unresolved placeholders, preserved useful content and anchors, intact strict formats, no private information, and reviewed scope. Check release text against actual assets, versions, and evidence. Do not alter published commits, tags, assets, project configuration, or global agent rules without authorization.

References: [GitHub README](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) · [GitHub default community files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) · [Shields.io](https://shields.io/badges/static-badge) · [llms.txt](https://llmstxt.org/)
