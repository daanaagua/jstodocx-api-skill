# jstodocx-api Agent Skill

This repository publishes a portable Agent Skill for calling the jstodocx.com DOCX generation API.

Skill path:

```text
skills/jstodocx-api
```

The skill teaches compatible agents such as Codex, Claude Code, and other SKILL.md clients how to generate Word `.docx` files from:

- basic HTML
- JavaScript source text as a readable Word archive
- controlled template fields

It also includes safety guidance: do not execute arbitrary JavaScript, do not log API keys, and do not store user document content in agent logs.

## Install

Copy `skills/jstodocx-api` into your agent's skills directory.

For Codex-style local installs:

```bash
mkdir -p ~/.codex/skills
cp -R skills/jstodocx-api ~/.codex/skills/
```

For Claude Code-style local installs:

```bash
mkdir -p ~/.claude/skills
cp -R skills/jstodocx-api ~/.claude/skills/
```

Restart the agent session after installation.

## License

MIT
