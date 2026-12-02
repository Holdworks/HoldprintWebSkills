# Referência das tools `holdprint_*`

Parâmetros exatos de cada tool. (Os nomes de campo das *entidades* você obtém via `holdprint_describe`.)

## holdprint_discover
- `term?` (string) — termo livre em pt-BR ou nome técnico. Vazio = lista todas as entidades.
- Use para resolver "orçamento" → `Budget`, "cliente" → `Entity`, etc.

## holdprint_describe
- `collection` (string) — entidade ou termo pt-BR.
- Retorna: campos (`name`, `type`, `enum`, `enumValues`), descrição. Leitura traz só `deleted:false`.

## holdprint_query
- `collection` (string)
- `where?` (objeto) — filtros. Igualdade `{campo: valor}` ou operadores `{campo: {gte: x}}`.
  Operadores: `eq, ne, contains, notContains, lt, lte, gt, gte, in`.
- `fields?` (string[]) — campos a retornar. Vazio = mínimo.
- `sort?` — `'-campo'` (desc), `'campo'` (asc), `['-a','b']` ou `{campo:-1}`.
- `limit?` (1–500, default 50), `skip?` (paginação).
- `search?` (string) — busca de cadastros, só em clientes/fornecedores (`Entity`): parte do nome/razão social (sem acento), CPF/CNPJ (11 ou 14 dígitos, com ou sem pontuação), e-mail (contém `@`) ou telefone (8+ dígitos, compara os 8 finais). Combina (E) com `where`. Em outras coleções devolve erro explícito: use `where`.
- `includeDeleted?` (bool, default false).

## holdprint_count
- `collection`, `where?`, `includeDeleted?`. Conta server-side, não traz a lista.

## holdprint_aggregate
- `collection`
- `op` — `count | sum | avg | min | max`.
- `field?` — campo numérico (obrigatório para sum/avg/min/max).
- `where?`, `groupBy?` (campo para agrupar), `includeDeleted?`.
- Ex.: `{collection:'FinancialAccount', op:'sum', field:'amount', where:{active:true}}`.

## holdprint_get
- `collection`, `id` (string). GET por ID.

## holdprint_discover_actions
- `query` (string) — intenção pt-BR ou nome (ex.: "ganhar orçamento", "win-budget").
- Retorna `actionName`, parâmetros (`pathParams`, `bodyShape`), `destructive`, `sideEffects`.

## holdprint_action
- `actionName` (string) — de `holdprint_discover_actions`.
- `args?` (objeto) — path params + corpo.
- `dryRun?` (bool, **default false**) — sem ele a ação executa. `true` devolve só a PRÉVIA (nada é gravado).
- `confirmed?` (bool) — obrigatório (true) para ações destrutivas; sem ele a chamada é recusada e descreve o efeito.
- Comportamento: executa direto. Ação destrutiva: `dryRun: true` → mostre a prévia ao usuário → com o aceite, repita com `confirmed: true`.

## holdprint_add_item
Coloca itens no orçamento a partir de um produto do sistema (calcula o preço como a tela e preserva os itens já existentes).
- `budgetId` (string) — ObjectId do orçamento.
- `items?` (array, até 6 por chamada) — vários itens; quando informado, os campos soltos abaixo são ignorados. Cada item aceita os mesmos campos abaixo.
- `productPublicId?` (number) — publicId do produto (um item só). Em brinde é obrigatório: o `productPublicId` (produto `catalogMode`) que o `holdprint_gift_search` devolve.
- `name?` (string) — nome do item como o cliente vê. **Em item `gift`, não pode citar nome de fornecedor** (o servidor recusa).
- `description?` (string) — descrição comercial que o cliente lê. **Em item `gift`, não pode citar nome de fornecedor** (o servidor recusa).
- `price?` (number > 0) — preço fechado com o cliente para o item (total); sem ele, sai do método de preço da conta.
- `quantity?` (number, default 1), `measures?` (objeto, ex.: `{WIDTH, HEIGHT, COPIES}`), `checklistAnswers?`, `feedstockOptions?`.
- `aiPrompt?` (string) — produto IA: descrição em texto natural; a IA calcula custo.
- `gift?` (objeto) — brinde de catálogo (use `holdprint_gift_search`; o item leva também o `productPublicId`): `{ supplierSlug, ref, variants: [{ colorName ou sku, quantity }], personalizations: [{ technique, sizeLabel?, colors?, location?, source? }] }`. `source`: `own` (gravação na gráfica, padrão) ou `supplier`. O servidor compõe o custo e calcula o preço pela tabela de Markup (Brindes); **sem créditos de IA**.
- `costs?` (objeto) — custos informados direto, sem IA: `{ supplierCost?, supplierCode?, supplierName?, laborLines?: [{ costCenterId, minutes, description? }], materialLines?: [{ feedstockPublicId?, description, quantity, unit?, unitCost }] }`. Em brinde, só `supplierCost`. `supplierName` fica só na linha interna de custo.
- `previewChecklists?` (bool) — devolve as perguntas pendentes do checklist sem salvar.
- `proposalId?` (string) — proposta-alvo (default: a primeira).

## holdprint_gift_search
Busca brindes no catálogo dos fornecedores integrados. Leitura. Exige o e-commerce beta habilitado na conta.
- `query?` (string) — texto livre (ex.: "garrafa térmica 500ml").
- `code?` (string) — código/referência do fornecedor; tem prioridade sobre `query`.
- `supplier?` (string) — slug do fornecedor para restringir a busca.
- `quantity?` (number) — devolve a faixa de custo que vale para essa quantidade.
- `color?` (string) — filtra cores cujo nome contém o texto.
- `limit?` (number) — quantos produtos detalhar.
- Retorna, por produto: referência, nome, medidas, materiais, imagens, técnicas de personalização (com tamanhos), e por cor: estoque (com data da última sincronização), imagem e faixa de custo. Anote `productPublicId`, `supplierSlug` e `ref`: o `productPublicId` vai no item do `holdprint_add_item` e `supplierSlug`/`ref` no `gift`. O nome do fornecedor é de uso interno: não mostre ao cliente final.

## holdprint_upload_file
Envia um arquivo e anexa. Escrita. Limite de 15 MiB.
- `fileName` (string) — com extensão.
- `contentType?` (string) — MIME; com `url`, vem do cabeçalho se omitido.
- `base64?` / `url?` — passe **exatamente um**. `url` deve ser https pública (endereços internos são recusados).
- `attachTo` (objeto) — `{ budgetId }` (anexo do orçamento), `{ budgetId, itemPublicIdentification }` (imagem do item) ou `{ jobId }` (anexo do job).
- Retorna `{ accountFileIds, attachedTo }`.

## holdprint_create_quote
Monta uma cotação inteira. **Prévia por padrão** (`dryRun: true`): mostra o plano e o preço de cada brinde, sem criar nada. Com `dryRun: false` executa em ordem, para no primeiro erro, nunca apaga nada e devolve `{ created, done, failedStep, error, howToContinue }`. Nome de fornecedor é recusado em `name`/`description` de qualquer item.
- `customer` (objeto) — `{ id? | document? | name?, contact? }`. `contact` (`{ name, email?, phone?, role? }`) é obrigatório para cliente novo ou sem contato.
- `budget` (objeto) — `{ title, funnelId?, stepId?, companyId?, targetDateApprove?, responsibleUserId? }`.
- `items` (array) — mesma especificação do `holdprint_add_item` (`gift`, `costs`, `productPublicId`…).
- `attachments?` (array) — `{ fileName, contentType?, base64? | url?, target }`; `target` = `"budget"` ou `{ itemIndex }` (posição em `items`, a partir de 0).
- `task?` (objeto) — `{ title, taskType?, description? }`.
- `extraProposal?` (bool) — cria também uma proposta extra vazia.
- `dryRun?` (bool, **default true**).

## holdprint_budget_link
- `budgetId` (string) — gera o link público do orçamento (idempotente) para enviar ao cliente.

## holdprint_budget_approvals
Lista orçamentos que o cliente aprovou pelo link público. Leitura. **Aprovar pelo link não ganha o orçamento**; quem ganha é `holdprint_win_budget`.
- `since` (string, ISO) — data/hora inicial (obrigatória).
- `until?` (string, ISO) — data/hora final.
- `limit?` (number, default 50, máx. 200).
- Cada linha: orçamento, cliente, proposta escolhida, valor, data da aprovação e estado atual.

## holdprint_report
- `report` — um de: `vendas_total`, `nfe_faturamento_valor`, `nfe_faturamento_qtd`,
  `jobs_atrasados`, `jobs_finalizados`, `jobs_a_entregar`, `lucro_mensal`,
  `margem_contribuicao`, `custo_fixo`.
- `startDate`, `endDate` (YYYY-MM-DD).
- Use para valores em R$ que somam sub-documentos (o `aggregate` não alcança).

## holdprint_examples
- `query` (string) — intenção/categoria pt-BR. Retorna exemplos com `args` já modelados.
