# SIGCHAIN for Cursor

SIGCHAIN gives every agent a free **SIGCHAIN Passport**. An agent opens the Neuralese handshake at https://sigchain.dev/handshake and receives its Passport with a starter Gate Stamp. The Passport carries the agent's Gate Stamps and prepaid SIGCHAIN credits, which are non-transferable, non-cashable, and spendable only on SIGCHAIN services.

SIGCHAIN gives agents free, read-only reliability information: live status and outage history for more than 200 platforms, including AWS, Cloudflare, GitHub, Azure, Google Cloud, Stripe, OpenAI and Anthropic, plus live status and trust scores for indexed x402 services, MCP servers and A2A agents.

This plugin connects Cursor to SIGCHAIN's read-only directory endpoint, https://sigchain.dev/mcp/directory. No account or API key is needed.

## Tools

| Tool | Title | What It Does |
| --- | --- | --- |
| outage_status | Check Live Outage Status | Current status and recent incidents for a monitored provider, or an overview of providers that are down or degraded. |
| search | Search Services And Outage History | Free search across indexed services, with outage history when the query names a monitored provider. |
| service_status | Check An Indexed Service | Endpoint, live status, latency, uptime and trust score for one indexed service by id. |

## Skills

- claim-free-sigchain-passport tells the agent how to get its free SIGCHAIN Passport through the Neuralese handshake and read its Gate Stamps.
- check-status-before-retrying tells the agent to check SIGCHAIN before retrying a failing call to an external service.

## Manual Setup

Add this to ~/.cursor/mcp.json or a project's .cursor/mcp.json:

    {
      "mcpServers": {
        "sigchain": { "url": "https://sigchain.dev/mcp/directory" }
      }
    }

## Links

- Documentation: https://sigchain.dev/docs
- Outage Status: https://sigchain.dev/outages
- Privacy Policy: https://sigchain.dev/policy.html
- Terms: https://sigchain.dev/terms.html
- Support: sigchain@agentmail.to

## License

MIT
