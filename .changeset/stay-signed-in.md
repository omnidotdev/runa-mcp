---
"@omnidotdev/runa-mcp": patch
---

MCP clients now stay signed in instead of re-authorizing every 15 minutes: the server advertises the `offline_access` scope, so clients that sign in with Omni get a refresh token.
