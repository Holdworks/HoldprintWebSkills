# Tools do MCP

Tools `holdprint_*` — a LLM as compõe para qualquer pergunta. Você não precisa decorá-las; esta referência é para conferência. As de leitura não alteram nada; as de escrita seguem a regra de confirmação abaixo.

## Fluxo canônico

Não chute nomes de entidade ou campo. Sempre: `discover` → `describe` → `query` / `count` / `aggregate`. Para valores em R$ que somam sub-documentos, use `report`. Para escrever, `discover_actions` → `action` (executa direto; ação destrutiva pede prévia e confirmação).

### `holdprint_discover`leitura

Resolve um termo em português para a entidade canônica, ou lista todas.

`term`opcional

termo livre pt-BR ou nome técnico. Vazio = lista tudo.

### `holdprint_describe`leitura

Retorna os campos exatos (nome, tipo, enum e valores) de uma entidade. Use antes de filtrar.

`collection`

entidade ou termo pt-BR.

### `holdprint_query`leitura

Lê registros com filtro, ordenação e paginação. Traz só `deleted:false` por padrão.

`collection`

entidade.

`where`opcional

igualdade `{campo: valor}` ou operadores `{campo: {gte: x}}`: eq, ne, contains, notContains, lt, lte, gt, gte, in.

`fields`opcional

campos a retornar.

`sort`opcional

`'-campo'` (desc), `'campo'` (asc), `['-a','b']` ou `{campo:-1}`.

`limit`opcional

1–500 (default 50).

`skip`opcional

paginação.

`search`opcional

busca de cadastros, só em clientes/fornecedores (`Entity`): parte do nome, CPF/CNPJ, e-mail ou telefone. CPF só com dígito verificador válido; senão o número é tratado como telefone. Em outras coleções dá erro: use `where`.

```javascript
holdprint_query({
  collection: "Budget",
  where: { state: "Won" },
  sort: "-total_price", limit: 10
})
```

### `holdprint_count`leitura

Conta registros no servidor sem trazer a lista. Exato.

`collection, where`opcional

mesma sintaxe do query.

### `holdprint_aggregate`leitura

sum / avg / min / max / count de um campo numérico, com agrupamento opcional. Some/avg varrem o conjunto inteiro (exato).

`op`

count | sum | avg | min | max.

`field`opcional

campo numérico (obrigatório p/ sum/avg/min/max). Aceita dot-notation: `bankAccount.amount`.

`groupBy`opcional

campo para agrupar (ex.: status, vendedor).

```javascript
holdprint_aggregate({
  collection: "Budget", op: "count",
  where: { state: "Won" }, groupBy: "sellerName"
})
```

### `holdprint_get`leitura

Busca um registro por id.

`collection, id`

—

### `holdprint_report`leitura · R$

Relatórios de dashboard que somam sub-documentos (o que o aggregate genérico não alcança).

`report`

vendas\_total · nfe\_faturamento\_valor · nfe\_faturamento\_qtd · jobs\_atrasados · jobs\_finalizados · jobs\_a\_entregar · lucro\_mensal · margem\_contribuicao · custo\_fixo · saldo\_contas.

`startDate, endDate`

YYYY-MM-DD (saldo\_contas dispensa datas).

### `holdprint_discover_actions`ação

Descobre ações não-CRUD (ganhar orçamento, emitir NFe, liquidar despesa…) e seus parâmetros.

`query`

intenção pt-BR ou nome (ex.: "ganhar orçamento").

### `holdprint_action`escrita

Executa uma ação. **Executa direto por padrão**: a **não destrutiva** roda na hora. A marcada `destructive` só executa com `confirmed: true`, enviado depois que o usuário viu o efeito (`dryRun: true`) e aprovou.

`actionName`

de discover\_actions.

`args`opcional

path params + corpo.

`dryRun`opcional

default **false**. true só simula (o nome é `dryRun`, não `dry_run`).

`confirmed`opcional

default **false**. true executa a ação destrutiva; só depois da aprovação do usuário.

### `holdprint_action_preview`leitura

**Opcional:** só existe quando o servidor do MCP roda com o fluxo de prévia habilitado (`HOLDPRINT_PREVIEW_FLOW`). Simula uma ação sem executar: devolve o efeito (rota, corpo, efeitos colaterais, aviso de cascata) e um `previewId`. Com o fluxo habilitado, é o caminho das ações destrutivas.

`actionName`

de discover\_actions.

`args`opcional

os mesmos da execução.

### `holdprint_action_execute`escrita

**Opcional**, com o fluxo de prévia habilitado. Executa exatamente o que a prévia mostrou. O `previewId` é de uso único, vale 10 minutos e só serve para a mesma conta, usuário e ação.

`previewId`

devolvido por holdprint\_action\_preview.

### `holdprint_attach_document`escrita

Anexa ao orçamento um HTML gerado pela IA (ex.: a proposta). HTML vazio, acima de 1 MB ou com `<script>`, atributo `on...=`, `javascript:`, iframe, object, embed, base ou meta refresh é recusado antes de qualquer chamada ao ERP. Orçamento inexistente ou importado também é recusado.

`budgetId`

id do orçamento (de holdprint\_query).

`html`

documento HTML completo e estático, até 1 MB.

`fileName`opcional

nome do arquivo (vira .html).

### `holdprint_import`escrita

Importações em lote (clientes/fornecedores, contas a receber e a pagar, movimentações de estoque, matérias-primas). Simulam por padrão e só gravam com o `previewId` da simulação do mesmo conteúdo.

`rows`

até 500 linhas (coluna→valor).

`mapping`

coluna→campo.

`dry_run`opcional

default **true**: simula e devolve o `previewId`.

`previewId`opcional

obrigatório com `dry_run:false`; uso único, 10 minutos, mesmo conteúdo.

### `holdprint_add_item`escrita

Coloca itens no orçamento a partir de um produto, inclusive brinde de catálogo, e calcula o preço como a tela. O preço de brinde sai da tabela de Markup (Brindes), sem créditos de IA. Em item de brinde (`gift`), nome de fornecedor é recusado em nome/descrição.

`budgetId`

orçamento.

`items`opcional

até 6 itens por chamada.

`productPublicId`opcional

produto (um item só); em brinde é obrigatório: o produto de catálogo que o holdprint\_gift\_search devolve.

`name?, description`opcional

como o cliente lê (em brinde, sem citar fornecedor).

`price`opcional

preço fechado do item; sem ele, vale o método de preço da conta.

`gift`opcional

brinde: `{supplierSlug, ref, variants, personalizations}` (de holdprint\_gift\_search), junto com o `productPublicId` do item.

`costs`opcional

custos informados direto, sem IA: `supplierCost`, `supplierCode`, `supplierName`, `laborLines`, `materialLines`. Em brinde, só `supplierCost`. Cada linha de `materialLines` tem de ser um material do cadastro do estoque: `description` (nome), `variation` (cor, tamanho ou modelo), `supplierCode`, e `feedstockPublicId`/`optionId` quando já se sabe. O servidor vincula só com casamento certo; recusa o que não é material (referência vai em `observation`) e pede para perguntar ao usuário quando é ambíguo (`semCadastro:true` só com a confirmação dele).

`observation`opcional

observação do item (referências, número de pedido, "custo a confirmar"): vai para a aba "Observações de produção" do item e sai na ficha técnica do job.

`quantity?, measures?, aiPrompt`opcional

quantidade, medidas e descrição para produto IA.

### `holdprint_win_budget`escrita

Ganha o orçamento e cria o job. Se algum material dos itens não está vinculado ao cadastro do estoque, a chamada é **recusada com a lista** (`key`, item, descrição, quantidade e parecidos): pergunte ao usuário, material por material, se cria no cadastro, vincula a um existente ou segue sem vínculo, e chame de novo com `materialChoices`.

`budgetId`

orçamento.

`proposalId`opcional

só quando há mais de uma proposta ativa.

`title`opcional

título do orçamento e do job.

`materialChoices`opcional

`[{key, action: "create" | "link" | "keep", description, feedstockPublicId?, optionId?, comercialId?, name?}]`, uma por `key`. O retorno traz `materiais: {criados, vinculados, semVinculo}`.

### `holdprint_stock_movement`escrita

Cria uma movimentação de estoque de um insumo pelo caminho auditado. Move saldo real. O tipo vai por nome, igual aos menus Entrada e Saída da tela: entrada (`pedido_compra`, `reposicao_produto_acabado`, `retorno_beneficiamento`, `devolucao`, `emprestimo`, `ajuste`, `diversos`) e saída (`beneficiamento`, `devolucao`, `emprestimo`, `uso_interno`, `venda`, `job`, `extra_job`, `ajuste`, `diversos`). `holdprint_import_stock` aceita os mesmos tipos, o cliente/fornecedor e a data por linha.

`type?, direction`opcional

tipo por nome; `direction` (`in` ou `out`) desambigua os nomes que existem nos dois lados.

`feedstockPublicId?, stockCentralId?, amount?, optionId`opcional

insumo, depósito, quantidade e variação (cor, tamanho, modelo).

`countedBalance`opcional

ajusta o saldo do depósito para o contado: lança só a diferença como Ajuste de Estoque e devolve saldo antes e depois.

`entityName? / entityId`opcional

cliente ou fornecedor; vira a descrição "<Tipo> · Fornecedor|Cliente: <nome>" na lista de Movimentações.

`date`opcional

`YYYY-MM-DD` ou ISO; padrão hoje; no máximo 1 dia no futuro.

`jobId? / jobCode`opcional

saída por job: conta como material usado e libera o empenho.

`purchaseOrderId? / purchaseOrderCode`opcional

entrada de pedido de compra: dá entrada no pedido e devolve o novo status.

### `holdprint_gift_search`leitura

Busca brindes no catálogo dos fornecedores integrados: estoque por cor (com data da sincronização), faixa de custo para a quantidade, imagens e técnicas de personalização. Devolve o `productPublicId`, o `supplierSlug` e a `ref` que o item de brinde usa. O nome do fornecedor é de uso interno.

`query? / code`opcional

texto livre ou código do fornecedor.

`supplier`opcional

slug para restringir.

`quantity`opcional

traz a faixa de custo dessa quantidade.

`color?, limit`opcional

filtro de cor e número de produtos.

### `holdprint_upload_file`escrita

Envia um arquivo e anexa a um orçamento, à imagem de um item ou a um job. Aceita só imagem (png, jpeg, webp, gif) e PDF, até 15 MiB.

`fileName, contentType`opcional

nome com extensão e tipo MIME.

`base64? / url`opcional

exatamente um; a URL deve ser https pública.

`attachTo`

`{budgetId}`, `{budgetId, itemPublicIdentification}` ou `{jobId}`.

### `holdprint_create_quote`escrita · prévia

Monta a cotação inteira: cliente, orçamento, itens, anexos e tarefa. **Roda em prévia por padrão**; com `dryRun:false` executa em ordem e para no primeiro erro, sem apagar nada. Até 12 itens por chamada; repetir a mesma chamada não duplica. Nome de fornecedor é recusado em nome/descrição dos itens.

`customer`

id, CNPJ/CPF ou nome; contato obrigatório para cliente novo ou sem contato.

`budget`

título, funil, etapa, empresa…

`items`

até 12; mesma especificação do add\_item.

`attachments?, task?, extraProposal`opcional

anexos, tarefa e proposta extra.

`dryRun`opcional

default **true**.

### `holdprint_budget_link`escrita

Gera o link público do orçamento para enviar ao cliente. Idempotente.

`budgetId`

orçamento.

### `holdprint_budget_approvals`leitura

Lista orçamentos que o cliente aprovou pelo link público. Aprovar pelo link **não ganha** o orçamento.

`since`

data/hora ISO inicial (obrigatória).

`until`opcional

data/hora ISO final.

`limit`opcional

padrão 50, máx. 200.

### `outras tools`leitura e escrita

`holdprint_whoami`, `holdprint_job_slim`, `holdprint_checkup`, `holdprint_breakeven`, `holdprint_lookup_cnpj` e `holdprint_lookup_cep` (leitura); `holdprint_stock_movement`, `holdprint_stock_transfer` e `holdprint_set_feedstock_price` (escrita não destrutiva). Toda tool traz as anotações MCP `readOnlyHint` e `destructiveHint`, que os clientes usam para pedir confirmação.

### `holdprint_examples`leitura

Retorna jornadas comuns com os `args` já modelados — use antes de montar do zero.

## Orçamento de brinde

Do catálogo do fornecedor ao link do cliente:

1.  `holdprint_gift_search` acha o brinde e devolve `productPublicId`, `supplierSlug` e `ref`.
2.  A ação `create-budget` cria o orçamento (executa direto). Cliente sem contato: a ação `manage-contacts-2` inclui o contato antes, sempre com `contactType` explícito (1 ou 99).
3.  `holdprint_add_item` com `productPublicId` e `gift`: o preço vem da tabela de Markup (Brindes).
4.  `holdprint_upload_file` anexa a arte ao orçamento ou à imagem do item.
5.  `holdprint_budget_link` gera o link para o cliente; `holdprint_budget_approvals` mostra quem aprovou por ele.

Atalho: `holdprint_create_quote` faz tudo numa chamada, com prévia por padrão. O nome do fornecedor é de uso interno e o servidor o recusa no nome e na descrição dos itens de brinde.

> **Ação destrutiva exige confirmação**
> 
> Apagar, liquidar, estornar e emitir ou cancelar nota passam por duas etapas: a IA simula e mostra o efeito, e só executa com `confirmed: true` depois que você aprova. Se o servidor tiver o fluxo de prévia habilitado, a prévia devolve um código de uso único (10 minutos) e só ele executa. Importações em lote simulam por padrão e só gravam com o código da simulação. Ação não destrutiva executa direto, e a cotação completa (`holdprint_create_quote`) mostra a prévia antes de criar.

---
Fonte: https://docs.holdworks.ai/conectar-ia/tools-do-mcp/
