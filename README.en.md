# Análise de Crédito PF Completa

### Análise de Crédito PF Completa for Claude, ChatGPT and AI agents

Full consumer credit analysis from a CPF: registration data, score, delinquencies, and history. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Portuguese version](README.md) · [Full docs (PT-BR)](docs/)

---

## One-click install

### Claude (Web and Desktop)

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → name `Análise de Crédito PF Completa`, URL `https://api.mcp.ai/p_credito_pf_completo`.

### Cursor

[➕ Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=credito_pf_completo&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jcmVkaXRvX3BmX2NvbXBsZXRvIn0=)

### VS Code (Copilot Chat)

[➕ Install in VS Code](vscode:mcp/install?name=credito_pf_completo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_credito_pf_completo%22%7D)

### Any other MCP-over-HTTP client

```
https://api.mcp.ai/p_credito_pf_completo
```

---

## 1 tool

| Tool | Description |
|---|---|
| `credito_pf_completo_consultar` | Análise completa de crédito de uma pessoa física a partir do CPF: dados cadastrais, score, pendências e histórico. |

---

## Pricing

See [docs/precos.md](docs/precos.md) (PT-BR).

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_credito_pf_completo` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
