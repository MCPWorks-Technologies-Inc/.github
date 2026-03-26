## MCPWorks

**Open-source infrastructure that reduces AI agent token consumption by 70-98%.**

Your AI writes code in a secure [nsjail](https://nsjail.dev/) sandbox instead of loading tool schemas into the context window. Data stays in the sandbox, never enters context. Fewer tokens, same results.

Self-host the full platform free forever. Released under [BSL 1.1](https://mariadb.com/bsl11/) — converts irrevocably to Apache 2.0 in 2030.

### Repositories

| Repository | Description | License |
|-----------|-------------|---------|
| **[mcpworks-api](https://github.com/MCPWorks-Technologies-Inc/mcpworks-api)** | Core platform — FastAPI backend, nsjail code sandbox, agent runtime, namespace hosting | BSL 1.1 |
| **[linkedin-pages-mcp](https://github.com/MCPWorks-Technologies-Inc/linkedin-pages-mcp)** | MCP server for LinkedIn Company Page management via the official Community Management API | MIT |
| **[mcpworks-runner](https://github.com/MCPWorks-Technologies-Inc/mcpworks-runner)** | LLM chat interface for MCPWorks MCP services | Apache 2.0 |

### Quick Start

```bash
git clone https://github.com/MCPWorks-Technologies-Inc/mcpworks-api.git
cd mcpworks-api
cp .env.self-hosted.example .env
docker compose -f docker-compose.self-hosted.yml up -d
```

Add to your AI assistant's `.mcp.json`:

```json
{
  "mcpServers": {
    "myns-create": {
      "type": "http",
      "url": "https://myns.create.mcpworks.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Links

- [Website](https://www.mcpworks.io) &#8226; [Blog](https://www.mcpworks.io/blog/) &#8226; [Docs](https://www.mcpworks.io/docs/) &#8226; [Bluesky](https://bsky.app/profile/mcpworks.io)

Built in Vancouver, Canada by MCPWorks Technologies Inc.
