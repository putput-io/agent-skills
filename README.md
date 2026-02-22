# PutPut Agent Skills

Agent skills for [PutPut](https://putput.io) — dead-simple file uploads with $0 egress.

## Install

```bash
npx skills add putput-io/agent-skills
```

Works with Claude Code, Cursor, Copilot, Codex, and [40+ other agents](https://github.com/vercel-labs/skills).

## Available Skills

| Skill | Description |
|-------|-------------|
| `putput-upload` | Add file uploads, image hosting, and CDN URLs to any project |

## What this does

After installing, your AI coding agent knows how to integrate PutPut when you say things like:

- "Add file uploads using putput"
- "Use putput.io for image hosting"
- "Upload user avatars to a CDN"

The agent will `npm install putput` and write correct integration code using the SDK.

## Other ways to use PutPut with AI agents

- **MCP server**: `claude mcp add putput -- npx putput-mcp` (native tool calling)
- **SDK**: `npm install putput` (the agent reads TypeScript types)
- **CLI**: `npx putput-cli upload photo.jpg`

## Links

- Website: https://putput.io
- SDK: https://www.npmjs.com/package/putput
- CLI: https://www.npmjs.com/package/putput-cli
- MCP: https://www.npmjs.com/package/putput-mcp
- GitHub: https://github.com/putput-io
