# Remote MCP integration

Preview: verify deployment first. Configure your client for Streamable HTTP at `https://zie.lt/mcp`. No local server process, API key or OAuth setup. [Example](client-config.json) uses the `mcpServers` layout; some clients use a different key or require `type: http`.

Start with `get_service_info` (`{}`) and `tools/list`. Use `shorten_url` (`url`) only with permission to publish a persistent link. `generate_qr_code` (`code`) returns PNG image content. `inspect_short_link` (`code`) returns untrusted destination data without visiting it. `report_abuse` (`code`, `reason`) creates a moderation report; require explicit confirmation. See the [skill](../skills/zie-lt/SKILL.md) for inputs and errors.

The endpoint is stateless: use JSON-RPC POST with `Content-Type: application/json` and `Accept: application/json, text/event-stream`. No standalone SSE GET is required. Never retry a write because the client failed to parse its result. A 403 may indicate an unsupported browser origin; use a native client, not cross-origin browser JavaScript.
