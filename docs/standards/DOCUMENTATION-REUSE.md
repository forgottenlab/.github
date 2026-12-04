# Reusing documentation across repositories

## Decision

Use the existing component catalog at a reviewed Git commit. Copy the smallest useful fragment into native Markdown, substitute verified project facts, then review the resulting diff in the consuming repository. Use ordinary relative links for maintained detail. The README, including its rendered header, travels with a clone. This workflow works offline once both revisions are available locally. [Component catalog](../templates/COMPONENTS.md) · [Documentation standard](DOCUMENTATION.md) · [中文规范](DOCUMENTATION.zh-CN.md)

The layout used in the pilot is available at [the pinned central revision](https://github.com/forgottenlab/.github/blob/fec0da7fc920e7deea76bd3c7abb932c20429817/docs/templates/COMPONENTS.md). Record the central SHA, consumer base SHA, selected components and exceptions in the change description or review record. This identifies the inputs without adding a per-project manifest. Translators maintain the two reader-facing files together. Preserve the project's actual default language, filenames, title anchors and independently maintained sections.

## Updating a consumer

1. Compare the adopted and proposed revisions with `git diff OLD NEW -- docs/templates/COMPONENTS.md` in the central checkout. Inspect the source at the chosen revision with `git show REV:docs/templates/COMPONENTS.md`.
2. Check the recipient's branch, target files, staged changes and other worktrees. Prefer an up-to-date clean target or isolate the change at its exact base. Record intentional exceptions such as a Chinese-first entry or a gallery without software badges.
3. Adapt only the chosen header, navigation or other named section. Review the diff against authoritative local sources. Withhold a component if its source, meaning, translation or link cannot be confirmed. Keep existing body text and its anchors available.
4. For a reviewed patch, inspect `git apply --stat change.patch` and `git apply --check change.patch` from the recipient root. Apply explicitly with `git apply change.patch` only to the reviewed preimage. For an exact replay, compare all target blobs to the recorded postimages and skip if all match. Stop on mixed state, stale input or an edited target. A reverse applicability check alone cannot prove full-file identity.
5. Verify the resulting files, links, body outside the approved hunks, and `git diff --check`. Review per repository. Before publication a clean postimage can be reversed using a reviewed reverse patch (`git apply -R --check` first). After publication, review an ordinary follow-up or revert in the consumer. Central changes reach readers when the consumer publishes its own update.

## Why this scope

| Mechanism | Fit |
| --- | --- |
| Central guidance and links | Default for engineering policies, task indexes and facts with a better home. GitHub supplies supported community defaults when absent. |
| Versioned snippets | Adopted for the few repeated presentation elements. The existing Git history versions them. Local prose, badges and file choices are explicit review decisions. |
| Managed blocks / Markdown Magic | Can produce ordinary Markdown inside markers. Our consumers have different headers, badge sources and language layouts. A transformer adds marker ownership, manual-edit detection, conflict tests and an executable dependency for little reusable text. Deferred. |
| Full rendering / Copier | Useful for a new scaffold with template versions and recorded answers. Updating populated projects introduces merge conflicts and a second description of their structure. An unnecessary cost for these READMEs. |
| Pages with Jekyll or MkDocs | Suitable for a project that already owns a site. Templates, navigation and includes are resolved at build time. The repository still needs a usable source README. |
| Reviewed native Git patch | Optional transport for one exact consumer base. Provides preview, localized hunks and reversal. Keep the patch local to the task or review, with no permanent sync process. |

Reconsider automation after recording repeated changes to the *same* fragment across releases, conflict frequency and review effort. Evaluate a checker before a writer. Timing and model-retrieval benefits need measurements.

## Who maintains the fact?

| Reader question | Authority | Navigation or exception |
| --- | --- | --- |
| Where do I start and how do I use/configure it? | Getting Started and Usage, supported entry points, build manifest and configuration schema | README links to one runnable path. Guides explain choices and defaults. |
| How does the system work, and why? | Architecture plus the implementing source. An ADR preserves a dated decision and alternatives. | Keep proposed designs labeled and link to the roadmap. |
| What was tested, on which versions, and what risks remain? | Testing records with SHA, environment and outcome. Compatibility scopes the evidenced combinations. Safety documents limits and operator responsibilities. | CI badges link to actual workflows. A configured matrix alone supplies no test result. |
| What shipped or changed? | Tag and Release for publication and assets, package registry for distribution, CHANGELOG for versioned changes | A development manifest or release checklist is insufficient evidence of publication. |
| What is planned or historical? | Roadmap for future direction, a dated public progress log if the project maintains one | Historical observations need a revision. Keep local handoffs private. |
| Which instructions or terms apply? | Project AGENTS.md for contributors, actual license for reuse | Public reading indexes point to public sources. Preserve license exceptions and third-party notices. |

GitHub Docs uses its own renderer to expand Liquid, Markdown reusables and YAML variables. Its content linter also checks site-specific conventions. Ordinary READMEs use GitHub Markdown, relative links and a heading outline. GitHub Actions workflow templates initialize files, reusable workflows share jobs and composite actions share steps. None supplies a README include. [Community defaults](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) · [README navigation](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) · [GitHub Docs reusables](https://docs.github.com/en/contributing/writing-for-github-docs/creating-reusable-content) · [Liquid renderer](https://docs.github.com/en/contributing/writing-for-github-docs/using-markdown-and-liquid-in-github-docs) · [Content linting](https://docs.github.com/en/contributing/collaborating-on-github-docs/using-the-content-linter) · [Workflow reuse](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations)
