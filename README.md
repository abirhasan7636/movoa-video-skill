# movoa-video-skill

Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. This repository packages the `movoa-video` Agent Skill for connecting MCP-enabled coding and creative agents to the hosted Movoa Remote MCP endpoint (`https://movoa.ai/api/mcp`).

## Install

```bash
npx skills add abirhasan7636/movoa-video-skill
```

## What It Connects To

- **Endpoint**: `https://movoa.ai/api/mcp` (Streamable HTTP MCP)
- **Tools**: `credits`, `generate_video`, `check_status`
- **Supported Models**: `minimax-h3`, `seedance-2-5`, `veo-3-1-fast`, `seedance-2`, `seedance-2-fast`, `seedance-2-mini`

See [unlimited AI video pricing](https://movoa.ai/pricing) for current plan tiers and https://movoa.ai/mcp for client configuration snippets.

## License

MIT
