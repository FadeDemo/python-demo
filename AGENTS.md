# Project Guidelines

## Commit Message Rules

These rules apply to all commit message generation in this repository.

### Language

- Commit messages must be written in English only (both subject and body).

### Format

- Subject: `<type>(<scope>): <short summary>`
- Summary uses imperative, present tense (`add`, not `added`/`adds`), lowercase
  first letter, no trailing period.
- Subject line should be ≤ 72 characters.
- Body (when present) is a bullet list using `-` followed by a space.
- Example:

```text
feat(storage-system): add round counter APIs for RandomEvent

- add per-event round map in StorageSystem (`randomEventId -> current round`)
- implement `IncrementRound(randomEventId)` to initialize at 1 and
  increment on each call
- add `CleanupRounds()` to clear all round-tracking records
```

- Body may be omitted for a single trivial change (e.g. a typo fix); subject
  alone is acceptable.

### Scope Rules

- Scope selection is module-first, directory-second, and must be lowercase
  kebab-case.
- Changes mainly in one module → use that module (e.g. `storage-system`,
  `rsu-app`).
- Changes spanning multiple modules serving one pipeline → use a functional
  scope (e.g. `rating-pipeline`).
- Changes spanning unrelated modules with no dominant theme → use `multi`.
- When no natural scope applies (global/repo-wide change), the scope may be
  omitted: `<type>: <summary>`.

### Type Rules

- Allowed primary types:
  - `feat`: new user-visible functionality or behavior expansion
  - `fix`: bug fix or regression fix
  - `refactor`: internal restructuring without behavior change
  - `perf`: performance improvement without semantic change
  - `test`: tests added or updated
  - `docs`: documentation-only changes
  - `build`: build system, dependency, or compilation config changes
  - `ci`: CI/CD workflow changes
  - `chore`: maintenance work not covered above, without product behavior change
  - `revert`: revert of a previous commit
- Always prefer the allowed primary types first; if none is a clean fit, default
  to `chore`.
- A type outside the list is allowed only when explicitly requested by the user,
  or already an established convention in this repo's history. If used, add one
  short rationale line in the body.
- Type-conflict tiebreak: if a change contains both behavior change and
  refactoring, choose by user-visible effect (`feat`/`fix`); use `refactor` only
  when the change is purely internal.

### Breaking Changes

- Mark breaking changes with `<type>(<scope>)!: <summary>`, and/or add a
  `BREAKING CHANGE: <description>` line in the body.

### Revert Format

- Use `revert: <subject of the reverted commit>` and reference the reverted
  commit hash in the body.

### Body Content Rules

- Describe only the change scope requested for that commit; if the user gives no
  scope, default to current changes (staged and unstaged).
- Each bullet describes a distinct change point; do not repeat the same idea.
- Body describes actual code/content changes only — never process/meta notes
  about conversation, review feedback, or "changes made because of user
  comments".

### Commit Granularity

- A single commit should cover one logically cohesive change, consistent with a
  single scope.

### Footer (optional)

- Link issues with `Refs #<id>` or `Closes #<id>` when applicable.

### Commit Command Quoting

- Preserve commit message literals exactly, including backticks.
- Never pass a message containing backticks via double-quoted `-m "..."` (shell
  command substitution risk).
- For messages containing backticks, use single-quoted `-m '...'` or
  `git commit -F`.

## Temporary File Hygiene

- Place any agent-created temporary files under `.agent-tmp/` in the repository
  root.
- Never stage or commit temporary files; verify none are included before
  committing.
- Deleting files outside `.agent-tmp/` requires explicit user approval.
- Do not delete files produced by normal program execution, builds, tests, or
  runtime workflows unless explicitly requested.

## Obsidian 笔记制作与知识库管理

本仓库的 Obsidian 知识库位于 `notes/`。
仅在为该库制作、整理或迁移笔记，或设计、维护其首页、索引、白板、关系图及相关样式时，
才在动手前读取并遵循 `~/.agents/rules/note-writing.md`。同一任务中已读取过的规范无需重复加载。

该规范仅适用于任务中的 Obsidian 部分。普通项目文档、代码工作和只读查阅均不触发。

### 恢复局部关系图布局与配色

先按完整路径确认打开的是本仓库的 `notes/`。首页和白板按主题配色，右侧局部关系图按笔记的 `用途` 分组。
导航页和没有 `用途` 属性的节点沿用默认颜色。

1. 如果局部图还在，只恢复缺少的颜色组，保留当前笔记、缩放和窗格位置。日常整理笔记时沿用现有布局。
2. 如果需要重建布局，在笔记右上角依次选择「更多选项」「打开当前笔记的…」「打开局部关系图」。
   左侧放正文，右侧放与正文联动的局部图，收起右侧大纲栏。深度设为 2，开启反向链接、正向链接和其他节点间的链接，关闭标签和附件。
3. 打开右侧局部图的设置，展开「分组」，按表中顺序添加查询并选色。每行是一组，同一行的 `OR` 条件写在同一个查询框里。

| 用途             | 分组查询                                    | 颜色      |
| ---------------- | ------------------------------------------- | --------- |
| 原理与源码       | `[用途:原理] OR [用途:源码]`                | `#407BCC` |
| 实验、计算与交互 | `[用途:实验] OR [用途:计算] OR [用途:交互]` | `#796CD4` |
| 速查             | `[用途:速查]`                               | `#1F9D89` |
| 排错             | `[用途:排错]`                               | `#DE8633` |
| 环境与包管理     | `[用途:环境] OR [用途:包管理]`              | `#CA5258` |

检查[Python首页](notes/Python.md)附近的正文节点，核对颜色与笔记属性。切换左侧笔记时，右侧图的中心应随之变化。
后台恢复时只更新目标 `localgraph` 的 `options.colorGroups`，由 Obsidian 保存布局。
可在 `notes/.obsidian/workspace.json` 中核对该窗格的分组，不要用全局图的 `graph.json` 覆盖局部图，也不要提交本机工作区。
