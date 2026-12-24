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
- `search?` (string) — busca de cadastros, só em clientes/fornecedores (`Entity`): parte do nome/razão social (sem acento), CPF/CNPJ (11 ou 14 dígitos, com ou sem pontuação; CPF só com dígito verificador válido, senão é tratado como telefone), e-mail (contém `@`) ou telefone (8+ dígitos, compara os 8 finais). Combina (E) com `where`. Em outras coleções devolve erro explícito: use `where`.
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
- `dryRun?` (bool, **default false**) — true só simula (prévia sem executar). O nome é `dryRun`, não `dry_run`.
- `confirmed?` (bool, **default false**) — obrigatório `true` para executar ação `destructive`; envie só depois que o usuário viu o efeito (`dryRun: true`) e aprovou.
- Ação **não destrutiva** executa direto. Ação `destructive` sem `confirmed: true` é recusada e descreve o efeito.
- Com o fluxo de prévia habilitado no servidor (`HOLDPRINT_PREVIEW_FLOW`), a ação destrutiva vai pela prévia + execução abaixo.
- Anotação MCP: `destructiveHint: true` (a marcação por ação vem do catálogo).

## holdprint_action_preview (opcional, `HOLDPRINT_PREVIEW_FLOW`)
- Só existe com o fluxo de prévia habilitado no servidor.
- `actionName` (string), `args?` (objeto) — os mesmos da execução.
- Não executa nada (`readOnlyHint: true`). Devolve método, rota, corpo, efeitos colaterais, aviso de cascata e `previewId`.
- Com o fluxo habilitado, é o caminho das ações `destructive`; opcional nas demais.

## holdprint_action_execute (opcional, `HOLDPRINT_PREVIEW_FLOW`)
- Só existe com o fluxo de prévia habilitado no servidor.
- `previewId` (string) — só ele. Executa exatamente o `actionName` + `args` da prévia.
- O `previewId` é de uso único, vale 10 minutos e só serve para a mesma conta, usuário e ação. Ausente, de outra conta,
  já usado, vencido ou de outra ação: erro, e nada é enviado ao ERP.

## holdprint_attach_document
- `budgetId` (string, 24 caracteres), `html` (string, até 1 MB), `fileName?` (vira `.html`; sem nome usa orçamento + data).
- Recusa, antes de qualquer chamada ao ERP: HTML vazio, > 1 MB, `<script>`, atributo `on...=`, `javascript:`, `iframe`,
  `object`, `embed`, `base`, `meta refresh`. Orçamento inexistente na conta ou importado: erro, sem arquivo novo.
- Devolve `accountFileId`, `fileName`, `budgetId`, `bytes`. O arquivo aparece na aba de anexos do orçamento.

## Importações em lote — `holdprint_import`, `holdprint_import_financials`, `holdprint_import_stock`, `holdprint_import_feedstock`
- `rows` (até 500 linhas, objetos coluna→valor) e `mapping` (coluna→campo); demais opções variam por tool.
- `dry_run?` (bool, **default true**) — true devolve a simulação e um `previewId`.
- `previewId?` — **obrigatório com `dry_run: false`**: o da simulação do mesmo conteúdo (mesmas linhas, mapeamento e
  opções). Uso único, 10 minutos. Sem ele, ou com conteúdo alterado, nada é criado.
- Em `holdprint_import_feedstock` cada lote (`lote`/`total_lotes`) tem a sua simulação e o seu `previewId`.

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
- `costs?` (objeto) — custos informados direto, sem IA: `{ supplierCost?, supplierCode?, supplierName?, laborLines?: [{ costCenterId, minutes, description? }], materialLines?: [{ description, quantity, unit?, unitCost, feedstockPublicId?, optionId?, variation?, supplierCode?, semCadastro? }] }`. Em brinde, só `supplierCost`. `supplierName` fica só na linha interna de custo.
  - **`materialLines` = material do cadastro do estoque.** Informe nome (`description`), cor/variação (`variation`) e código do fornecedor (`supplierCode`); `feedstockPublicId` e `optionId` quando já souber. O servidor vincula só com casamento certo. Recusa: "não é material" (referência/marcador: use `observation`) e "ambíguo" (pergunte ao usuário e reenvie com `feedstockPublicId`/`optionId`, ou `semCadastro: true` depois de ele confirmar que não existe). Sem achar no cadastro (ou com `semCadastro`), a linha é gravada sem vínculo e o retorno traz o aviso.
- `observation?` (string) — observação do item (referências, número de pedido, "custo a confirmar"): vai para a aba "Observações de produção" do item e sai na ficha técnica do job. Todos os tipos de item.
- `previewChecklists?` (bool) — devolve as perguntas pendentes do checklist sem salvar.
- `proposalId?` (string) — proposta-alvo (default: a primeira).

## holdprint_win_budget
Marca o orçamento como ganho e cria o job. Escrita. Use quando o usuário disser que a venda foi fechada.
- `budgetId` (string) — orçamento.
- `proposalId?` (string) — só quando há mais de uma proposta ativa.
- `title?` (string) — título do orçamento e do job.
- `materialChoices?` (array) — escolha do usuário para cada material sem vínculo: `[{ key, action: "create" | "link" | "keep", description, feedstockPublicId?, optionId?, comercialId?, name? }]`. `create` cria o material no cadastro do estoque (`name` opcional; padrão a descrição da linha), `link` vincula a um existente, `keep` segue sem vínculo.
- Com material sem vínculo e sem a escolha de cada um, a chamada é **recusada com a lista** (`key`, item, descrição, quantidade, parecidos): pergunte ao usuário material por material e chame de novo com `materialChoices`.
- Retorna o job criado e `materiais: { criados, vinculados, semVinculo }`.

## holdprint_stock_movement
Cria uma movimentação de estoque de um insumo, pelo caminho auditado (`POST /api/stock-movements`). Escrita; move saldo real.
- `type?` (string) — tipo por nome. Entrada: `pedido_compra`, `reposicao_produto_acabado`, `retorno_beneficiamento`, `devolucao`, `emprestimo`, `ajuste`, `diversos`. Saída: `beneficiamento`, `devolucao`, `emprestimo`, `uso_interno`, `venda`, `job`, `extra_job`, `ajuste`, `diversos`. Aceita sem acento ou caixa.
- `direction?` (`in` | `out` | `adjust`) — desambigua `devolucao`, `emprestimo`, `ajuste` e `diversos`, que existem nos dois lados. `adjust` é legado (uma entrada de ajuste de `amount`).
- `feedstockPublicId?` (number) — insumo; obrigatório, exceto na entrada de pedido de compra.
- `stockCentralId?` (string) — depósito; obrigatório, exceto em pedido de compra e saída por job.
- `amount?` (number > 0) — quantidade na unidade de uso do insumo.
- `optionId?` — variação (cor, tamanho, modelo); obrigatório se o insumo tiver opções (o erro lista).
- `countedBalance?` (number ≥ 0) — ajusta o saldo do depósito para o contado: lança só a diferença como Ajuste de Estoque e devolve saldo antes e depois; igual, nada.
- `entityName?` / `entityId?` — cliente ou fornecedor; vira a descrição "`<Tipo> · Fornecedor|Cliente: <nome>`".
- `date?` (string) — `YYYY-MM-DD` ou ISO; padrão hoje; no máximo 1 dia no futuro.
- `jobId?` / `jobCode?` — saída por job (conta como usado e libera o empenho do job).
- `purchaseOrderId?` / `purchaseOrderCode?` — entrada de pedido de compra (sem outros parâmetros); `generateExpenses?` (bool) também gera as despesas.
- `price?`, `comments?`, `updateFeedstockPrice?`; `incomingType?` / `exitType?` (número) só para sobrepor o tipo — prefira `type`.
- `holdprint_import_stock` aceita os mesmos tipos por nome na coluna `tipo`, o cliente/fornecedor em `entidade` ou `entidade_id` e a `data` por linha.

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
Envia um arquivo e anexa. Escrita. Aceita só imagem (png, jpeg, webp, gif) e PDF, até 15 MiB.
- `fileName` (string) — com extensão.
- `contentType?` (string) — MIME; com `url`, vem do cabeçalho se omitido.
- `base64?` / `url?` — passe **exatamente um**. `url` deve ser https pública (endereços internos são recusados).
- `attachTo` (objeto) — `{ budgetId }` (anexo do orçamento), `{ budgetId, itemPublicIdentification }` (imagem do item) ou `{ jobId }` (anexo do job).
- Retorna `{ accountFileIds, attachedTo }`.

## holdprint_create_quote
Monta uma cotação inteira. **Prévia por padrão** (`dryRun: true`): mostra o plano e o preço de cada brinde, sem criar nada. Com `dryRun: false` executa em ordem, para no primeiro erro, nunca apaga nada e devolve `{ created, done, failedStep, error, howToContinue }`. Até 12 itens por chamada; repetir a mesma chamada não duplica a cotação. Nome de fornecedor é recusado em `name`/`description` de qualquer item.
- `customer` (objeto) — `{ id? | document? | name?, contact? }`. `contact` (`{ name, email?, phone?, role? }`) é obrigatório para cliente novo ou sem contato.
- `budget` (objeto) — `{ title, funnelId?, stepId?, companyId?, targetDateApprove?, responsibleUserId? }`.
- `items` (array, até 12) — mesma especificação do `holdprint_add_item` (`gift`, `costs`, `productPublicId`…).
- `attachments?` (array) — `{ fileName, contentType?, base64? | url?, target }`; `target` = `"budget"` ou `{ itemIndex }` (posição em `items`, a partir de 0). Mesmos tipos e limite do `holdprint_upload_file`.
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

## Outras tools
- `holdprint_whoami` — sem parâmetros. Conta, usuário e empresa padrão.
- `holdprint_job_slim` — `id` do Job. Resumo da ordem de produção.
- `holdprint_checkup` — `year`, `months?`, `kpis?`. Raio-X gerencial mês a mês.
- `holdprint_breakeven` — `year`, `month?`, `withRanking?`. Ponto de equilíbrio.
- `holdprint_stock_transfer`, `holdprint_set_feedstock_price` — transferência entre depósitos e preço de matéria-prima (movimentação: veja `holdprint_stock_movement`).
- `holdprint_lookup_cnpj` (`cnpj`), `holdprint_lookup_cep` (`cep`) — dados públicos (fonte externa).

## Anotações MCP
Todas as tools trazem `readOnlyHint`; as de escrita trazem `destructiveHint` explícito. São de leitura todas as `holdprint_*`
de consulta (inclusive `holdprint_gift_search` e `holdprint_budget_approvals`) e, com o fluxo de prévia, `holdprint_action_preview`. Destrutivas: `holdprint_action`, `holdprint_action_execute` (fluxo de prévia),
`holdprint_import_financials`, `holdprint_import_stock`. Escrita não destrutiva: `holdprint_attach_document`,
`holdprint_import`, `holdprint_import_feedstock`, `holdprint_budget_link`, `holdprint_add_item`, `holdprint_upload_file`,
`holdprint_create_quote` e as de estoque.

## holdprint_report
- `report` — um de: `vendas_total`, `nfe_faturamento_valor`, `nfe_faturamento_qtd`,
  `jobs_atrasados`, `jobs_finalizados`, `jobs_a_entregar`, `lucro_mensal`,
  `margem_contribuicao`, `custo_fixo`.
- `startDate`, `endDate` (YYYY-MM-DD).
- Use para valores em R$ que somam sub-documentos (o `aggregate` não alcança).

## holdprint_examples
- `query` (string) — intenção/categoria pt-BR. Retorna exemplos com `args` já modelados.
