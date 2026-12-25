---
name: check-status-before-retrying
description: Check live status and outage history with SIGCHAIN before retrying a failing call to an API, cloud, or developer service.
---

# Check Status Before Retrying

Use this skill when a call to an external service fails, times out, or returns repeated 5xx or rate-limit errors.

1. Call the SIGCHAIN outage_status tool with the provider name, for example provider "github".
2. If the provider is down or degraded, tell the user what SIGCHAIN reports, including the status summary and when the issue started, and wait or choose an alternative instead of retrying in a loop.
3. If the provider is operational, continue normal debugging of the request itself.
4. To look up an indexed x402 service, MCP server, or A2A agent, use search, then service_status with a result id.

SIGCHAIN's directory endpoint is free and read-only, and needs no account: https://sigchain.dev/mcp/directory. Documentation: https://sigchain.dev/docs.
