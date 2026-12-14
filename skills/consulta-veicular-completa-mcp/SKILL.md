---
name: consulta-veicular-completa-mcp
description: Consulta veicular completa por placa (laudo de compra de usado): use quando o usuário quiser checar um carro antes de comprar.
---

# Consulta Veicular Completa — REST API skill

Você tem acesso à **Consulta Veicular Completa** REST API na MCP.AI.

> **Consulta veicular completa por placa** para a sua IA, antes de comprar um carro usado. Num laudo só: proprietário atual, proprietários anteriores, gravame (financiamento), roubo e furto, restrições judiciais (Renajud), multas e infrações no país inteiro (Renainf) e recall, com histórico de leilão opcional. Cada item diz se consultou, se não há registro ou se a fonte não respondeu. Paga só o que retornar: até R$ 40,35 pelo laudo e até R$ 76,35 com leilão.

## Base URL

```
https://api.mcp.ai/api/laudo_veicular
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/laudo_veicular/emitir \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"placa":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/laudo_veicular/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `laudo_veicular_emitir`

Laudo de compra de veículo usado a partir da PLACA, num relatório só: proprietário atual e dados do registro, histórico de proprietários, gravame (financiamento), roubo e furto, restrições judiciais ( _(POST /api/laudo_veicular/emitir)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `placa` | string | Sim | Placa do veículo, formato antigo (ABC1234) ou Mercosul (ABC1D23). Com ou sem hífen. |
| `chassi` | string | Não | Opcional. Chassi do veículo. Sem ele, o laudo usa o chassi do registro atual da placa nas consultas que também o leem. |
| `incluir_leilao` | boolean | Não | Opcional (padrão false). Inclui o histórico de leilão do veículo, que encarece o pacote. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_consulta-veicular-completa` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
