---
name: holdprint-mcp
description: Use when working with a Holdprint ERP through the hosted Holdprint MCP (tools named holdprint_*) — reading orçamentos/budgets, clientes, produção/jobs, financeiro, estoque or NFe/fiscal, or building reports, integrations and automations on Holdprint data. Triggers when the holdprint MCP is connected or the user mentions Holdprint, orçamento, NF-e, ordem de produção.
---

# Holdprint ERP via MCP

## O que é

O MCP da Holdprint expõe tools genéricas (`holdprint_*`) de leitura, escrita e ações. Você fala uma linguagem
simples; o servidor traduz para o formato interno da API, converte enums (ex.: `state 'Open' → 1`)
e **injeta `deleted: false` automaticamente** (não traz registros excluídos a menos que você peça).

Você NÃO escreve query Mongo aqui — isso é a skill `holdprint-mongo`. Aqui você usa as tools.

## Regra de ouro: descubra antes de consultar

Sempre siga este fluxo — não adivinhe nomes de entidade ou de campo:

1. `holdprint_discover` — resolve um termo pt-BR para a entidade canônica (ex.: "orçamento" → `Budget`) ou lista todas.
2. `holdprint_describe` — retorna os **nomes exatos dos campos** e enums daquela entidade.
3. `holdprint_query` / `holdprint_count` / `holdprint_aggregate` — leitura com os campos certos.

Para tarefas comuns, antes de montar do zero: `holdprint_examples` (jornadas prontas).

## As tools

| Tool | Quando usar |
|---|---|
| `holdprint_discover` | Ponto de entrada de leitura: listar entidades ou resolver termo pt-BR → nome canônico |
| `holdprint_describe` | Ver campos/tipos/enums exatos de uma entidade antes de filtrar |
| `holdprint_query` | Listar registros com filtro simples, ordenação e paginação |
| `holdprint_count` | Contar registros sem trazer a lista ("quantos X") |
| `holdprint_aggregate` | sum/avg/min/max/count de um campo numérico, com `groupBy` opcional |
| `holdprint_get` | Buscar 1 registro por `id` |
| `holdprint_discover_actions` | Descobrir ações não-CRUD (ganhar orçamento, emitir NFe…) e seus parâmetros |
| `holdprint_action` | Executar uma ação. **Executa direto** (`dryRun` é false por padrão); destrutiva exige `confirmed: true` — veja abaixo |
| `holdprint_add_item` | Pôr item no orçamento a partir de um produto, inclusive brinde de catálogo (`gift`) e custos informados (`costs`) |
| `holdprint_gift_search` | Buscar brindes nos fornecedores integrados (estoque por cor, faixa de custo, personalizações) |
| `holdprint_upload_file` | Enviar arquivo (base64 ou URL https) e anexar a orçamento, imagem de item ou job |
| `holdprint_create_quote` | Montar a cotação inteira de uma vez (cliente, orçamento, itens, anexos, tarefa). Prévia por padrão |
| `holdprint_budget_link` | Gerar o link público do orçamento para enviar ao cliente |
| `holdprint_budget_approvals` | Listar orçamentos aprovados pelo cliente no link público desde uma data |
| `holdprint_report` | Relatórios em R$ que somam sub-documentos (vendas_total, nfe_faturamento…) |
| `holdprint_examples` | Exemplos prontos de jornadas comuns |

Parâmetros detalhados de cada tool: ver `tools-reference.md`.
Receitas completas (relatórios, custo de orçamento, etc.): ver `journeys.md`.

## Orçamento de brinde

Jornada resumida (detalhes em `journeys.md`):

1. `holdprint_gift_search` — acha o brinde (cores, estoque, técnicas de personalização). Anote `productPublicId`, `supplierSlug` e `ref`.
2. Criar o orçamento (ação `create-budget`; executa direto). Cliente sem contato: inclua o contato antes (`holdprint_discover_actions { query: "incluir contato em cliente" }`, informando `contactType`).
3. `holdprint_add_item` com `productPublicId` e `gift` — o preço vem da tabela de Markup (Brindes) do servidor, sem créditos de IA. `price` fecha o preço.
4. `holdprint_upload_file` — arte/imagem no orçamento ou na imagem do item.
5. `holdprint_budget_link` — link para o cliente.

Atalho: `holdprint_create_quote` faz tudo isso numa chamada (prévia por padrão). Para saber quem aprovou pelo link: `holdprint_budget_approvals` (aprovar pelo link não ganha o orçamento).

**Nome de fornecedor é de uso interno:** o servidor recusa nome de fornecedor em `name`/`description` de item de brinde (`gift`) e em qualquer item do `holdprint_create_quote`. Nos demais itens não há trava, mas também não o escreva em texto que o cliente lê.

## Filtros (`where`) — formato

```jsonc
// igualdade
{ "state": "Open" }
// operadores: eq, ne, contains, notContains, lt, lte, gt, gte, in
{ "code": { "gte": 100 }, "validityDate": { "lte": "2026-06-11" } }
```

- Datas em `YYYY-MM-DD`. Enums em **inglês** (`Open`, `Won`, `Lost`, `Approved`…), nunca em pt-BR nem números.
- `fields`: liste os campos que quer de volta (default traz o mínimo).
- `sort`: `'-campo'` (desc) ou `'campo'` (asc).
- `search` (texto livre) só funciona em clientes/fornecedores (`Entity`): parte do nome, CPF/CNPJ, e-mail ou telefone. Em outras coleções dá erro explícito: use `where`.

## Soft-delete e "somente ativos"

- Leitura traz só `deleted: false` por padrão. Para incluir a lixeira: `includeDeleted: true`.
- Coleções com flag `active` (ex.: Product, Entity, FinancialAccount): para "somente ativos",
  adicione `where: { active: true }`. Budget/Process/Equipment **não** têm `active` — use `state`.

## Ações: execução direta, confirmação nas destrutivas (segurança)

`holdprint_action` **executa direto**: `dryRun` é `false` por padrão. Antes de uma ação que grava, diga ao usuário o que vai fazer.
Ações **destrutivas** (`destructive: true` em `holdprint_discover_actions`: liquidar, estornar, emitir/cancelar NF-e, mover dinheiro…)
exigem `confirmed: true`; sem ele a chamada é recusada e descreve o efeito. Fluxo: `dryRun: true` para ver a PRÉVIA →
mostre ao usuário → com o aceite explícito dele, repita com `confirmed: true`. Nunca execute uma ação destrutiva sem esse aceite.
`dryRun: true` também serve para conferir o corpo de qualquer ação antes de executá-la.

`holdprint_create_quote` é o contrário: **prévia por padrão** (`dryRun: true`); `dryRun: false` executa.

## Erros comuns

| Erro | Correção |
|---|---|
| Inventar nome de entidade/campo | Use `holdprint_discover` + `holdprint_describe` primeiro |
| Enum em pt-BR ou número (`"Ganho"`, `1`) | Use o valor em inglês (`"Won"`) |
| Somar valor em R$ com `aggregate` e vir errado | Valores moram em sub-docs → use `holdprint_report` |
| Executar ação destrutiva sem o aceite do usuário | Rode com `dryRun: true`, mostre a prévia e só então repita com `confirmed: true` |
| Esperar prévia de `holdprint_action` | Ela executa direto; passe `dryRun: true` para só ver o que seria enviado |
| Achar que "não tem dados" | Pode estar filtrando excluídos; tente `includeDeleted: true` para conferir |
