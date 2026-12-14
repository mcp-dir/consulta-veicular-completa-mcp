# Consulta Veicular Completa

### Full vehicle check by plate before buying a used car in Brazil

**Full vehicle check by plate** for your AI, before buying a used car in Brazil. One report: current owner, previous owners, lien (financing), theft, court restrictions (Renajud), nationwide fines and violations (Renainf) and recalls, with optional auction history. Each item says whether it was checked, has no record, or the source did not answer. Pay only for what comes back: up to R$ 40.35 for the report and up to R$ 76.35 with auctions.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- ⚡ **No login, no credentials**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Consulta Veicular Completa` and **URL** `https://api.mcp.ai/p_consulta-veicular-completa`.

### Cursor

[➕ Install Consulta Veicular Completa in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=consultaveicularcompleta&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jb25zdWx0YS12ZWljdWxhci1jb21wbGV0YSJ9)

### VS Code (Copilot Chat)

[➕ Install Consulta Veicular Completa in VS Code](vscode:mcp/install?name=consultaveicularcompleta&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_consulta-veicular-completa%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_consulta-veicular-completa
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
I'm buying the car with plate ABC1D23: run the full vehicle check
Full check with auction history for plate ABC1D23 before I close the deal
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `laudo_veicular_emitir` | Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), infraçõ… |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Quanto custa?**
Até R$ 40,35 pelo laudo e até R$ 76,35 com o histórico de leilão. Só as consultas que voltam são cobradas; sem registro ou sem resposta da fonte sai de graça.

**Precisa de login?**
Não. É hospedado pela plataforma e pago com crédito pré-pago.

**Substitui a vistoria?**
Não. O laudo traz o que consta nos registros; a vistoria física do veículo continua necessária.


---

## Support

- 📧 [consultaveicularcompleta@mcp.ai](mailto:consultaveicularcompleta@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/consulta-veicular-completa-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_consulta-veicular-completa` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
