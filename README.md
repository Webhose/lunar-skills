# Lunar Agent Skills

Skills that teach an AI agent when and how to use the Lunar MCP tools: which tool fits the question, how to fill its
arguments, and how to read and cite the results. Each is one `SKILL.md` in the [Agent Skills](https://agentskills.io) format.

| Skill | Tool |
| --- | --- |
| [`lunar-dark-web-answers`](skills/lunar-dark-web-answers/SKILL.md) | `ask_dark_web` |
| [`lunar-pending-answer`](skills/lunar-pending-answer/SKILL.md) | `get_dark_web_answer` |
| [`lunar-credential-events`](skills/lunar-credential-events/SKILL.md) | `list_credential_events` |
| [`lunar-cookie-events`](skills/lunar-cookie-events/SKILL.md) | `list_cookie_events` |
| [`lunar-token-events`](skills/lunar-token-events/SKILL.md) | `list_token_events` |
| [`lunar-related-events`](skills/lunar-related-events/SKILL.md) | `get_related_events` |

## Install

```bash
npx skills add Webhose/lunar-skills
```

Or copy the folders under `skills/` into `.cursor/skills/`, `.claude/skills/` or `.agents/skills/`.

## Connect the tools

A skill only guides the agent. The tools come from the Lunar MCP server at `https://api.lunarcyber.com/mcp`, with your
Lunar API key sent as `Authorization: Bearer <key>`. A paid Lunar plan is required. Never put the key in a URL or in
source control.
