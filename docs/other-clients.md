# EAC Painting in other MCP apps

Any app that takes a remote (Streamable HTTP) MCP server works: URL `https://www.eacpainting.com/api/mcp`, no authentication.

- VS Code and GitHub Copilot, `.vscode/mcp.json`: `{"servers":{"eacpainting":{"type":"http","url":"https://www.eacpainting.com/api/mcp"}}}`
- Copilot Studio: Add a tool > Model Context Protocol, server URL `https://www.eacpainting.com/api/mcp`, authentication None.
- Cline: see [llms-install.md](../llms-install.md).
