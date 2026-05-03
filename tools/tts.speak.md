---
kind: tool
name: tts.speak
description: Optional. Synthesize speech audio for a Serafina response.
input_schema:
  type: object
  required: [text]
  properties:
    text:    { type: string }
    voiceId: { type: string }
output_schema:
  type: object
  properties:
    audioUrl: { type: string }
bindings:
  filesystem: |
    Not available via filesystem. Set `audioUrl` to null and treat the call
    as a no-op.
  mcp: serafina/tts.speak
  stub: { "audioUrl": null }
---

# tts.speak

Optional skill. If the harness has a TTS binding (e.g., ElevenLabs MCP),
synthesize. Otherwise return null and let the harness fall back to text.
