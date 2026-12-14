# Instalação detalhada

Consulta Veicular Completa é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_consulta-veicular-completa`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_consulta-veicular-completa` | nenhuma (grátis) |
| Cursor | `https://api.mcp.ai/p_consulta-veicular-completa` | nenhuma |
| VS Code (Copilot) | `https://api.mcp.ai/p_consulta-veicular-completa` | nenhuma |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.consultaveicularcompleta` (ou `servers.consultaveicularcompleta` no VS Code) do config do cliente e reinicie.
