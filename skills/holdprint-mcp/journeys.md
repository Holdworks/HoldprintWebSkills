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

## Executar uma ação não destrutiva (ex.: ganhar orçamento)
1. Descobrir (confira `destructive` no resultado):
```
holdprint_discover_actions { query: "ganhar orçamento" }
```
2. Executar direto (`dryRun` é false por padrão; diga ao usuário o que vai fazer):
```
holdprint_action { actionName: "win-budget", args: { budgetId: "..." } }
```
`dryRun: true` só se quiser simular. Se a ação vier com `destructive: true`, siga a jornada abaixo.

## Executar uma ação destrutiva (apagar, liquidar, estornar…)
1. Simular (não executa; mostra o efeito):
```
holdprint_action { actionName: "delete-customer", args: { id: "..." }, dryRun: true }
```
2. Mostrar o efeito ao usuário e esperar a confirmação dele.
3. Executar com os mesmos `actionName` e `args`, confirmado:
```
holdprint_action { actionName: "delete-customer", args: { id: "..." }, confirmed: true }
```
Sem `confirmed: true`, `holdprint_action` não executa ação destrutiva. Se o servidor tiver o fluxo de prévia habilitado
(`HOLDPRINT_PREVIEW_FLOW`), o caminho passa a ser `holdprint_action_preview` (devolve um `previewId` de uso único, 10 minutos)
e depois `holdprint_action_execute { previewId }`.

## Importar uma planilha em lote
1. Simular (padrão `dry_run: true`), mostrar o resumo ao usuário e guardar o `previewId`:
```
holdprint_import { rows: [...], mapping: [{ coluna: "Razão Social", campo: "nome" }] }
```
2. Gravar com **o mesmo conteúdo** e o `previewId` da simulação:
```
holdprint_import { rows: [...], mapping: [...], dry_run: false, previewId: "..." }
```
Sem `previewId`, ou com linhas/mapeamento diferentes, nada é criado. Vale também para `holdprint_import_financials`,
`holdprint_import_stock` e `holdprint_import_feedstock`.

## Anexar uma proposta em HTML a um orçamento
1. Achar o orçamento: `holdprint_query { collection: "Budget", where: { state: "Open" }, fields: ["code","budget_title"] }`.
2. Gerar o HTML estático da proposta (sem `<script>`, eventos `on...=`, `javascript:`, `iframe`, `object`, `embed`, `base`
   nem `meta refresh`; até 1 MB) e anexar:
```
holdprint_attach_document { budgetId: "...", html: "<!doctype html>...", fileName: "proposta-cliente" }
```
O arquivo aparece na aba de anexos do orçamento. Orçamento importado (somente leitura) não aceita anexo.

## Orçamento de brinde (do catálogo do fornecedor ao link do cliente)
Dados abaixo são fictícios.
1. Achar o brinde (a quantidade traz a faixa de custo certa):
```
holdprint_gift_search { query: "garrafa térmica", quantity: 100 }
```
Anote `productPublicId`, `supplierSlug` e `ref` (ex.: ref "12345"). O nome do fornecedor é interno: o servidor o recusa em nome/descrição de item de brinde.
2. Criar o orçamento com a ação `create-budget` (executa direto). Cliente sem contato cadastrado: inclua o contato antes com a ação `manage-contacts-2` (`holdprint_discover_actions { query: "incluir contato em cliente" }`), sempre com `contactType` explícito (1 ou 99).
```
holdprint_action { actionName: "create-budget", args: { ... } }
```
3. Colocar o item com `gift` (preço pela tabela de Markup, sem créditos de IA; `price` fecha o preço):
```
holdprint_add_item { budgetId: "...", productPublicId: "<productPublicId do gift_search>",
  name: "Garrafa térmica 500ml personalizada",
  gift: { supplierSlug: "fornecedor-exemplo", ref: "12345",
          variants: [{ colorName: "Azul", quantity: 100 }],
          personalizations: [{ technique: "Laser", sizeLabel: "5x5 cm" }] } }
```
4. Anexar a arte (imagem ou PDF; aqui na imagem do item, via `publicIdentification`):
```
holdprint_upload_file { fileName: "arte.png", url: "https://exemplo.com/arte.png",
  attachTo: { budgetId: "...", itemPublicIdentification: 1 } }
```
5. Gerar o link para o cliente:
```
holdprint_budget_link { budgetId: "..." }
```

### Atalho: tudo numa chamada
`holdprint_create_quote` cria cliente (se novo), orçamento, itens (até 12), anexos e tarefa. Roda em prévia por padrão; confira o plano e o preço de cada brinde, depois repita com `dryRun: false`. Repetir a mesma chamada não duplica. Nome de fornecedor é recusado em nome/descrição de qualquer item.
```
holdprint_create_quote { customer: { name: "Cliente Exemplo", contact: { name: "Maria Exemplo", email: "maria@exemplo.com" } },
  budget: { title: "Brindes Cliente Exemplo" },
  items: [ { productPublicId: "<productPublicId do gift_search>", gift: { supplierSlug: "fornecedor-exemplo", ref: "12345", variants: [{ colorName: "Azul", quantity: 100 }], personalizations: [] } } ] }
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
`search` só vale para clientes/fornecedores; em outras coleções use `where`. CPF só é reconhecido com dígito verificador válido; senão o número é tratado como telefone.
