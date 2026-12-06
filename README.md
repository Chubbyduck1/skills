# Skills

Reusable Agent Skills following the [`SKILL.md`](https://agentskills.io) standard for developer workflows.

## Available Skills

| Skill | Description | Path |
| --- | --- | --- |
| [`quick-changelog`](./skills/quick-changelog/SKILL.md) | Generate minimal, copy-pasteable changelogs in a plain fenced codeblock | `skills/quick-changelog/SKILL.md` |

## Installation

### Skills CLI

Install all skills:

```bash
npx skills add Chubbyduck1/skills
```

Install globally across your providers:

```bash
npx skills add Chubbyduck1/skills -g
```

Install a specific skill:

```bash
npx skills add Chubbyduck1/skills --skill quick-changelog
```

### Manual

Copy or symlink any skill directory under `skills/<name>` into your agent's skills directory:

- **Project-local**: `.agents/skills/<name>` (or `.claude/skills/<name>`)
- **Global**: `~/.agents/skills/<name>` (or your agent's global skills directory)

## License

Licensed under the [Apache License 2.0](./LICENSE).
