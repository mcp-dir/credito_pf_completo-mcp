# Instalação detalhada

Análise de Crédito PF Completa é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_credito_pf_completo`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_credito_pf_completo` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_credito_pf_completo` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_credito_pf_completo` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.credito_pf_completo` (ou `servers.credito_pf_completo` no VS Code) do config do cliente e reinicie.
