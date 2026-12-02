# Jornadas comuns (via MCP)

Receitas testadas. Sempre confirme nomes de campo com `holdprint_describe` antes de filtrar.

## Quanto faturei no período?
Valores em R$ moram em sub-documentos → use o relatório, não o aggregate.
```
holdprint_report { report: "vendas_total", startDate: "2026-01-01", endDate: "2026-06-30" }
```

## Orçamentos abertos / ganhos / perdidos
```
holdprint_count { collection: "Budget", where: { state: "Open" } }
holdprint_count { collection: "Budget", where: { state: "Won" } }
```
Enum `state` em inglês. Para a lista:
```
holdprint_query { collection: "Budget", where: { state: "Open" },
                  fields: ["code","budget_title","customer","state"], sort: "-creation_time", limit: 50 }
```

## Ganhos por vendedor
```
holdprint_aggregate { collection: "Budget", op: "count", where: { state: "Won" }, groupBy: "sellerName" }
```
(Confirme o nome real do campo de vendedor com `holdprint_describe`.)

## Clientes ativos
```
holdprint_query { collection: "Entity", where: { active: true }, fields: ["name","document"], limit: 100 }
```

## Saldo total das contas
```
holdprint_aggregate { collection: "FinancialAccount", op: "sum", field: "amount", where: { active: true } }
```

## NF-e do mês
```
holdprint_report { report: "nfe_faturamento_valor", startDate: "2026-06-01", endDate: "2026-06-30" }
```

## Jobs atrasados
```
holdprint_report { report: "jobs_atrasados", startDate: "2026-06-01", endDate: "2026-06-30" }
```

## Executar uma ação (ex.: ganhar orçamento)
1. Descobrir:
```
holdprint_discover_actions { query: "ganhar orçamento" }
```
2. Prévia (dry-run, default):
```
holdprint_action { actionName: "win-budget", args: { budgetId: "..." } }
```
3. Mostrar a prévia ao usuário. Só então efetivar:
```
holdprint_action { actionName: "win-budget", args: { budgetId: "..." }, dryRun: false }
```
Ações destrutivas exigem também `confirmed: true`.

## Orçamento de brinde (do catálogo do fornecedor ao link do cliente)
Dados abaixo são fictícios.
1. Achar o brinde (a quantidade traz a faixa de custo certa):
```
holdprint_gift_search { query: "garrafa térmica", quantity: 100 }
```
Anote `supplierSlug` e `ref` (ex.: ref "12345"). O nome do fornecedor é interno: nunca o escreva em nome/descrição do item.
2. Criar o orçamento com a ação `create-budget` (prévia primeiro). Cliente sem contato cadastrado: inclua o contato antes.
```
holdprint_action { actionName: "create-budget", args: { ... } }
```
3. Colocar o item com `gift` (preço pela tabela de Markup, sem créditos de IA; `price` fecha o preço):
```
holdprint_add_item { budgetId: "...", productPublicId: 1,
  name: "Garrafa térmica 500ml personalizada",
  gift: { supplierSlug: "fornecedor-exemplo", ref: "12345",
          variants: [{ colorName: "Azul", quantity: 100 }],
          personalizations: [{ technique: "Laser", sizeLabel: "5x5 cm" }] } }
```
4. Anexar a arte (na imagem do item, via `publicIdentification`):
```
holdprint_upload_file { fileName: "arte.png", url: "https://exemplo.com/arte.png",
  attachTo: { budgetId: "...", itemPublicIdentification: 1 } }
```
5. Gerar o link para o cliente:
```
holdprint_budget_link { budgetId: "..." }
```

### Atalho: tudo numa chamada
`holdprint_create_quote` cria cliente (se novo), orçamento, itens, anexos e tarefa. Roda em prévia por padrão; confira o plano e o preço de cada brinde, depois repita com `dryRun: false`.
```
holdprint_create_quote { customer: { name: "Cliente Exemplo", contact: { name: "Maria Exemplo", email: "maria@exemplo.com" } },
  budget: { title: "Brindes Cliente Exemplo" },
  items: [ { productPublicId: 1, gift: { supplierSlug: "fornecedor-exemplo", ref: "12345", variants: [{ colorName: "Azul", quantity: 100 }], personalizations: [] } } ] }
```

## Quem aprovou pelo link?
```
holdprint_budget_approvals { since: "2026-12-01" }
```
Aprovar pelo link **não ganha** o orçamento: ele segue no estado atual até alguém ganhá-lo (`holdprint_win_budget`).

## Buscar cliente por nome, documento, e-mail ou telefone
```
holdprint_query { collection: "Entity", search: "12.345.678/0001-90" }
```
`search` só vale para clientes/fornecedores; em outras coleções use `where`.
