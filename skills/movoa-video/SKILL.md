---
name: movoa-video
description: "Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. Use this skill to generate text-to-video or photo-to-video clips with native audio via the Movoa Remote MCP server."
---

# Movoa Video Skill

Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. This skill connects Claude Code, Cursor, Codex, and other MCP-compatible agents to Movoa's hosted Remote MCP server (`https://movoa.ai/api/mcp`) for text-to-video and image-to-video generation with synchronized sound.

## When to Use

- Generate a short AI video clip with native sound from a text prompt.
- Animate a still photo into a video clip by passing a public HTTPS `image_url`.
- Check available Movoa account credits before submitting a render job, or poll an in-progress run until the downloadable MP4 URL is ready.

## Remote MCP Endpoint

Connect directly over Streamable HTTP (no local Node/Python server required):

```json
{
  "mcpServers": {
    "movoa": {
      "url": "https://movoa.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MOVOA_API_KEY"
      }
    }
  }
}
```

Full client setup instructions (Claude, ChatGPT, Claude Code, Cursor): https://movoa.ai/mcp

## Available Tools

1. **`credits`** (free, read-only)
   - Returns the remaining balance on the Movoa account associated with the API key.
   - Always call `credits` first before starting a generation job so the user knows their balance.
2. **`generate_video`**
   - Parameters:
     - `prompt` (string, required): Scene description covering subject, motion, camera movement, and sound/audio cues.
     - `model` (string, optional, default `minimax-h3`): `minimax-h3`, `seedance-2-5`, `veo-3-1-fast`, `seedance-2`, `seedance-2-fast`, `seedance-2-mini`.
     - `image_url` (string, optional): Public HTTPS URL of a still photo to use as the opening frame.
     - `duration` (integer, optional): Seconds (`minimax-h3`: `4/5/6/8/10/15`; `seedance-2-5`: `5-30` in steps of 5; `seedance-2` family: `4/6/8/10`; `veo-3-1-fast`: `8`).
     - `resolution` (string, optional): `480p` or `768p` on `minimax-h3`; `480p` or `720p` on Seedance; `720p` on Veo.
     - `aspect_ratio` (string, optional): `16:9` (default), `9:16`, or `1:1` (`veo-3-1-fast`: `16:9` or `9:16`).
   - Returns a `run_id` immediately.
3. **`check_status`** (read-only)
   - Pass `run_id` to poll render progress and retrieve the final video URL once complete.

## Workflow Discipline

1. Call `credits` first to confirm account readiness.
2. Confirm the chosen model, duration, resolution, and prompt with the user before invoking `generate_video` (check current [unlimited AI video pricing](https://movoa.ai/pricing) for model tier details).
3. Submit `generate_video`, save the returned `run_id`, and poll `check_status` every 15-30 seconds until completed.

## Links

- Website: https://movoa.ai/
- MCP Setup Guide: https://movoa.ai/mcp
- Plans & Models: [unlimited AI video pricing](https://movoa.ai/pricing)
