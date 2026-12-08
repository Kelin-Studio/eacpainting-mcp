# Install the EAC Painting MCP server

This is a remote server. Nothing to clone or configure, and no API key.

- URL: `https://www.eacpainting.com/api/mcp`
- Transport: Streamable HTTP
- Authentication: none

Cline: MCP Servers > Remote Servers, name `eacpainting`, URL `https://www.eacpainting.com/api/mcp`, transport Streamable HTTP. Or add to `cline_mcp_settings.json`:

```json
{ "mcpServers": { "eacpainting": { "type": "streamableHttp", "url": "https://www.eacpainting.com/api/mcp" } } }
```

Check it works by calling `get_company_info`.
