# Kokoro Narrator MCP

A small, authenticated MCP gateway for using Kokoro TTS as a narrator voice tool from Claude.

## Planned tools

- `list_voices`: list available Kokoro voices.
- `generate_narration`: generate speech from text and return an audio download URL.

## Security

Do not expose Kokoro's built-in unauthenticated MCP endpoint directly to the public internet. The deployment must put authentication in front of MCP requests.

## Status

Project scaffold. Deployment and live endpoint are not yet configured or tested.
