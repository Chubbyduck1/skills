---
name: quick-changelog
description: >-
  Generate minimal, copy-pasteable developer changelogs inside a plain fenced
  codeblock. Use when the user asks for a quick changelog, short patch notes,
  release snippet, or a concise copy-pasteable summary of recent work,
  staged/unstaged diffs, branch changes, or commits.
license: Apache-2.0
---

# Quick Changelog

Produce minimal, human-readable changelog entries formatted for instant one-click copy-paste.

## 1. Identify Changes

Determine what changed using the first applicable source:

1. **User-provided context**: Changes described in the prompt, a specified commit range/PR, or edits just made in the current session.
2. **Uncommitted git changes**: Check `git status`, `git diff --staged`, and `git diff` if the working tree has changes.
3. **Recent commits**: If the working tree is clean, check commits on the current branch ahead of the default branch (`git log <default-branch>..HEAD`), or fall back to the latest commit (`git show --stat` / `git log -1`).

Only ask the user for input if no changes can be found from any source.

## 2. Output Format

- Return **only** a single **plain** fenced codeblock (` ``` ` with no language tag).
- Do not include intro text, explanations, or closing remarks outside the codeblock unless clarification is genuinely required.
- **Always** prefix every entry with `- ` (dash bullet), even when there is only a single change.
- Keep the list flat by default. Only group under headings (e.g., `Added`, `Fixed`) when the user explicitly asks for grouped sections.

## 3. Writing Rules

- Start each line with a capitalized past-tense verb: `Added`, `Fixed`, `Updated`, `Improved`, `Removed`, `Replaced`, `Renamed`, `Refactored`.
- Keep each entry to a single short phrase (~5-12 words) with no trailing period.
- Describe the net outcome at the feature, component, or endpoint level rather than low-level implementation details.
- Collapse noisy or intermediate commits (`wip`, `fix typo`, `lint`, `merge`) into the meaningful net change.
- Exclude commit hashes, PR numbers, file paths, and internal variable/function names unless the user asks for technical detail.
- Exclude purely cosmetic or non-functional noise (formatting, lockfile churn) unless it was the sole change.

## Examples

### Good

Single change:

````
```
- Fixed Package Endpoint serving incorrect data
```
````

Multiple changes:

````
```
- Fixed Package Endpoint serving incorrect data
- Added rate limiting to authentication routes
- Removed deprecated legacy billing webhook
```
````

### Avoid

- Adding prose before or after the codeblock ("Here is your changelog:").
- Adding a language tag to the fence (use plain ` ``` `, not ` ```md `).
- Omitting the `- ` dash prefix.
- Including noisy implementation trivia (`- Fixed null check in src/routes/package.ts line 42 (abc1234).`).
