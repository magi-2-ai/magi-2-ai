# MAGI-2 AI Web Studio

We maintain an open prompt cookbook and production workflows for Sand.ai’s 480B MAGI-2, covering 4–30-second clips, 1080p output, native audio-video synchronization, and up to 20 multimodal references. Our directing guide shows how to turn scripts of up to 20,000 characters into timed shot plans.

- [Try MAGI-2 in your browser without a local GPU](https://magi-2-ai.com)
- [Browse the prompt cookbook, workflows, and local job validator](https://github.com/magi-2-ai/awesome-magi-2)

magi-2-ai.com is an independent third-party web workspace and community resource for Sand.ai MAGI-2 and is not officially affiliated with Sand.ai.

## Setup in Cline

The MAGI-2 AI Studio MCP Server is a zero-auth remote Streamable HTTP MCP server — no API key or local install needed. Add it to Cline's MCP settings:

```json
{
  "mcpServers": {
    "magi-2-ai-studio": {
      "url": "https://magi-2-ai.com/mcp",
      "transportType": "streamableHttp"
    }
  }
}
```

The server exposes 4 tools:

- `build_magi2_six_field_prompt` — builds a canonical six-field MAGI-2 prompt (Subject, Scene, Action, Light, Camera, Audio) for 4–30 second clips.
- `estimate_magi2_clip_cost` — estimates the credit and pack cost of a clip (14 credits/second).
- `plan_magi2_20_ref_budget` — plans up to 20 multimodal reference slots (up to 10 images, 5 videos, 5 audio).
- `compare_magi2_models` — compares MAGI-2 with other video models on quality and API cost.

More documentation: https://magi-2-ai.com
