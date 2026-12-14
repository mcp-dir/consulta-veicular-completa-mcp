# Consulta Veicular Completa

### Consulta veicular completa por placa antes de comprar um carro usado

**Consulta veicular completa por placa** para a sua IA, antes de comprar um carro usado. Num laudo só: proprietário atual, proprietários anteriores, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), multas e infrações no país inteiro (Renainf) e recall, com histórico de leilão opcional. Cada item diz se consultou, se não há registro ou se a fonte não respondeu. Paga só o que retornar: até R$ 40,35 pelo laudo e até R$ 76,35 com leilão.

- 🚗 **Dono atual e donos anteriores** a partir da placa
- 🏦 **Gravame**: financiamento ou alienação ativa
- 🚨 **Roubo e furto**, **Renajud** e **Renainf**
- 🔧 **Recall** do fabricante
- 🔨 **Leilão** opcional no mesmo laudo
- 💸 **Paga só o que retornar**: até R$ 40,35 (até R$ 76,35 com leilão), crédito pré-pago
- 💬 **Funciona com qualquer cliente MCP**: Claude, ChatGPT, Cursor, VS Code

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Consulta Veicular Completa` e **URL** `https://api.mcp.ai/p_consulta-veicular-completa`.

### Cursor

[➕ Instalar Consulta Veicular Completa no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=consultaveicularcompleta&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9jb25zdWx0YS12ZWljdWxhci1jb21wbGV0YSJ9)

### VS Code (Copilot Chat)

[➕ Instalar Consulta Veicular Completa no VS Code](vscode:mcp/install?name=consultaveicularcompleta&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_consulta-veicular-completa%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_consulta-veicular-completa
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Vou comprar o carro de placa ABC1D23: faça a consulta veicular completa
Consulta completa com leilão da placa ABC1D23 antes de eu fechar negócio
```

---

## 1 ferramenta disponível

| Tool | Descrição |
|---|---|
| `laudo_veicular_emitir` | Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), infraçõ… |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Pré-pago (carteira de créditos), paga por uso. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**Quanto custa?**
Até R$ 40,35 pelo laudo e até R$ 76,35 com o histórico de leilão. Só as consultas que voltam são cobradas; sem registro ou sem resposta da fonte sai de graça.

**Precisa de login?**
Não. É hospedado pela plataforma e pago com crédito pré-pago.

**Substitui a vistoria?**
Não. O laudo traz o que consta nos registros; a vistoria física do veículo continua necessária.


---

## Suporte

- 📧 [consultaveicularcompleta@mcp.ai](mailto:consultaveicularcompleta@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/consulta-veicular-completa-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_consulta-veicular-completa` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
