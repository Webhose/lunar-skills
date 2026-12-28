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
| [`lunar-credential-dashboard`](skills/lunar-credential-dashboard/SKILL.md) | `get_credential_dashboard` |
| [`lunar-cookie-dashboard`](skills/lunar-cookie-dashboard/SKILL.md) | `get_cookie_dashboard` |
| [`lunar-token-dashboard`](skills/lunar-token-dashboard/SKILL.md) | `get_token_dashboard` |
| [`lunar-related-events`](skills/lunar-related-events/SKILL.md) | `get_related_events` |
| [`lunar-discover-search`](skills/lunar-discover-search/SKILL.md) | `search_discover` |
| [`lunar-discover-post`](skills/lunar-discover-post/SKILL.md) | `get_discover_post` |

## Install

```bash
npx skills add Webhose/lunar-skills
```

Or copy the folders under `skills/` into `.cursor/skills/`, `.claude/skills/` or `.agents/skills/`.

## Connect the tools

A skill only guides the agent. The tools come from the Lunar MCP server at `https://mcp.lunarcyber.com/mcp`, with your
Lunar API key sent as `Authorization: Bearer <key>`. Paid plans connect directly; Community accounts must verify their first domain first (see below). Never put the key in a URL or in
source control.

## Community plan

The API key, and so the MCP, unlocks after you verify your first domain. The monthly limits below are separate and renew
on the 1st (UTC):

| Limit | Allowance | When it is used up |
| --- | --- | --- |
| Answers (`ask_dark_web`) | 10 questions, shared with Lunar Answers in the UI | `You've used all 10 Lunar Answers questions...` |
| All event tools together | 10 calls, every page is one call | `You've used all 10 Lunar tool calls...` |
| Each dashboard tool | 1 call | `You've used all your get_token_dashboard calls...` (with its tool name) |

`get_dark_web_answer` is not counted. The Discover tools are not available on Community. Without a verified domain the server answers 403, `A verified domain is required`.
The key does not work for direct API calls (403).
