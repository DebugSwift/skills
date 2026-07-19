# DebugSwift Skills

Agent skills for DebugSwift tools and workflows. Compatible with **Claude Code**, **Cursor**, **OpenCode**, **Codex**, **Pi**, and [60+ other agents](https://skills.sh) via the [skills CLI](https://github.com/vercel-labs/skills).

## Install

Install all skills globally (recommended):

```bash
npx skills add DebugSwift/skills --all -g
```

Install one skill:

```bash
npx skills add DebugSwift/skills --skill swift-agent-debug-log -g -y
```

Install to specific agents:

```bash
npx skills add DebugSwift/skills \
  -a claude-code,cursor,opencode,codex,pi \
  -g -y
```

List available skills:

```bash
npx skills add DebugSwift/skills --list
```

## Skills

| Skill | Description |
|-------|-------------|
| [swift-agent-debug-log](./skills/swift-agent-debug-log/) | Instrument Swift/iOS apps for Cursor DEBUG MODE with NDJSON hypothesis logs |

## Repository layout

```text
skills/
  swift-agent-debug-log/
    SKILL.md
```

Each skill is a folder with a required `SKILL.md` (YAML frontmatter + instructions). The [skills CLI](https://github.com/vercel-labs/skills) discovers skills under `skills/` and installs them to the correct directory for each agent.

## Manual install

| Agent | Global path |
|-------|-------------|
| Claude Code | `~/.claude/skills/<skill-name>/` |
| Cursor | `~/.cursor/skills/<skill-name>/` |
| OpenCode | `~/.config/opencode/skills/<skill-name>/` |
| Codex | `~/.codex/skills/<skill-name>/` |
| Pi | `~/.pi/agent/skills/<skill-name>/` |

Copy or symlink a skill folder from `skills/` into the path for your agent.
