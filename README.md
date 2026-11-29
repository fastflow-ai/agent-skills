# FastFlow skill for AI assistants

A skill that teaches a coding assistant to draft, schedule and review social
posts through [FastFlow](https://fastflow.ai): YouTube, TikTok, Instagram,
Facebook Pages, Threads, LinkedIn and Bluesky, in your own brand voice.

Everything the assistant creates is a draft. Nothing is published until you
approve it.

## Install

**Claude Code**

```
/plugin marketplace add fastflow-ai/agent-skills
/plugin install fastflow@fastflow
```

This adds the skill and the FastFlow connector. Then type `/mcp`, choose
`fastflow` and sign in.

**Cursor, Codex, Gemini CLI and other assistants that read skills**

```
npx skills add fastflow-ai/agent-skills
```

Then add the connector as a remote MCP server in the assistant's settings:

```
https://api.fastflow.ai/api/mcp/skill/
```

It signs in with OAuth. There is no key to paste.

## Use

Ask for what you want:

- "Draft a Threads post about what we shipped this week and find a free slot."
- "Plan next week's posts for LinkedIn and Bluesky from my saved ideas."
- "Show me what is waiting for my approval."

The assistant reads your brand profile, reads each network's rules, drafts,
and shows the approval queue.

## What you need

A FastFlow account. It is free with no card, and the sign-in page offers one.
To publish, connect at least one social account; the assistant can give you
the link.

## What is in here

| Path | What it is |
| --- | --- |
| `skills/fastflow/SKILL.md` | The skill: five steps and the rules that go with them |
| `.claude-plugin/` | The manifest that makes this repository a Claude Code plugin and marketplace |
| `.mcp.json` | The connector the plugin adds |

Setup notes for every client: https://fastflow.ai/en/agents/

Support: support@fastflow.ai

## License

MIT
