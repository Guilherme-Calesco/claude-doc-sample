# Feature: Executar Venda

## Objetivo

Caso de uso central do sistema. Orquestra: montagem do carrinho → finalização → pagamento → emissão de NFe → envio de comprovante por e-mail. **Único arquivo** que coordena múltiplos contratos externos.

## Atores

- Vendedor (executor padrão)
- Admin (pode executar também)
- Cliente final (recebe e-mail, paga via QR Code/checkout)
- Gateway de pagamento e provider de NFe (sistemas externos)

## Pré-condições

- Autenticado, com tenant ativo.
- Existem [Cliente](../objetos/cliente.md) e [Produtos](../objetos/produto.md) cadastrados.
- Para emissão de NFe: cliente com `endereco` completo e produtos com `ncm`.

## Fluxo principal

### 1) Montagem do carrinho (Venda em status `aberta`)

1. `POST /api/v1/vendas` → cria venda com `status=aberta`, `cliente_id`, `vendedor_id` (do token).
2. `POST /api/v1/vendas/:id/itens` → adiciona [ItemVenda](../objetos/item-venda.md). Sistema copia `preco_unitario` e `descricao_produto_snapshot` do produto **agora**.
3. `DELETE /api/v1/vendas/:id/itens/:itemId` ou `PATCH` para ajustar quantidade.
4. Total da venda é recalculado a cada alteração.

### 2) Finalização (transição `aberta → aguardando_pagamento`)

`POST /api/v1/vendas/:id/finalizar` com `metodo_pagamento` (pix | cartao_credito | …) e (opcional) `gateway_preferido`.

Em **uma transação local**:

1. Recalcula e trava `total`.
2. Decrementa `estoque` de cada produto (respeita `permite_negativo`). Falha aqui = erro `422` "estoque insuficiente" e venda fica `aberta`.
3. Atualiza `vendas.status = aguardando_pagamento`.

Em seguida (fora da transação local):

4. Resolve adaptador via [`PagamentoGatewayFactory`](../01-arquitetura.md) (configuração do tenant + parâmetros).
5. Chama [`IPagamentoGateway.cobrar`](../05-contratos.md#ipagamentogateway).
6. Cria [Pagamento](../objetos/pagamento.md) com `status=pendente`, `id_externo`, `dados_metodo`.
7. Retorna ao cliente os dados para pagar: QR Code (Pix) ou URL de checkout (Stripe).

### 3) Confirmação do pagamento (webhook)

1. Provider chama `POST /api/v1/webhooks/<provider>` (ver [../03-apis.md](../03-apis.md#webhooks-recebidos)).
2. Adaptador valida assinatura e normaliza para `EventoPagamento`.
3. Sistema localiza `Pagamento` por `(gateway, id_externo)`.
4. Em transação: atualiza `Pagamento.status`, atualiza `Venda.status = paga`.
5. Dispara **assincronamente**: emissão de NFe + envio de comprovante.

### 4) Emissão da NFe

Ver fluxo detalhado em [nota-fiscal.md](nota-fiscal.md). Resumo: chama [`INotaFiscalProvider.emitir`](../05-contratos.md#inotafiscalprovider), persiste [NotaFiscal](../objetos/nota-fiscal.md) com `status=processando`. Webhook do provider atualiza para `emitida` ou `rejeitada`.

### 5) Envio de comprovante

Ver [email.md](email.md). Resumo: chama [`IEmailProvider.enviarComTemplate`](../05-contratos.md#iemailprovider) com template `comprovante_venda` e variáveis (link do DANFE, total, itens). Registra [LogEmail](../objetos/log-email.md).

### Cancelamento

`POST /api/v1/vendas/:id/cancelar` com motivo.

- Se `status=aberta` → simplesmente vira `cancelada`. Estoque ainda não foi mexido.
- Se `status=aguardando_pagamento` → estorna estoque, marca `cancelada`, tenta cancelar cobrança via gateway.
- Se `status=paga` → exige role `admin`, dispara [`IPagamentoGateway.reembolsar`](../05-contratos.md#ipagamentogateway) e [`INotaFiscalProvider.cancelar`](../05-contratos.md#inotafiscalprovider) (se NFe foi emitida e está na janela legal).

## Regras de negócio

- Vendas dentro do tenant têm `numero` sequencial e único.
- `preco_unitario` dos itens **nunca muda** depois de finalizada a venda.
- Estoque mexido só em `finalizar` e `cancelar`. Mudanças manuais via cadastro de produtos passam por outro fluxo.
- Pagamento confirmado vem **sempre** por webhook validado, não por chamada do frontend.
- Falhas em NFe **não** invalidam a venda; ela permanece `paga`. NFe pode ser reemitida.
- E-mail de comprovante é "best effort" — falha não invalida nada.

## Objetos envolvidos

- [Venda](../objetos/venda.md)
- [ItemVenda](../objetos/item-venda.md)
- [Cliente](../objetos/cliente.md)
- [Produto](../objetos/produto.md)
- [Pagamento](../objetos/pagamento.md)
- [NotaFiscal](../objetos/nota-fiscal.md)
- [LogEmail](../objetos/log-email.md)

## Contratos consumidos

- [`IVendaRepository`](../05-contratos.md#ivendarepository)
- [`IProdutoRepository`](../05-contratos.md#iprodutorepository) (para travar preço e ajustar estoque)
- [`IClienteRepository`](../05-contratos.md#iclienterepository)
- [`IPagamentoGateway`](../05-contratos.md#ipagamentogateway)
- [`INotaFiscalProvider`](../05-contratos.md#inotafiscalprovider)
- [`IEmailProvider`](../05-contratos.md#iemailprovider)

## Endpoints relacionados

- `POST /api/v1/vendas` — abrir
- `POST /api/v1/vendas/:id/itens` — adicionar item
- `PATCH /api/v1/vendas/:id/itens/:itemId` — ajustar
- `DELETE /api/v1/vendas/:id/itens/:itemId` — remover
- `POST /api/v1/vendas/:id/finalizar` — finalizar e gerar cobrança
- `GET /api/v1/vendas/:id` — detalhe (inclui pagamentos e NF)
- `GET /api/v1/vendas` — lista (vendedor vê só as próprias)
- `POST /api/v1/vendas/:id/cancelar`

## Telas relacionadas

- "Nova Venda" (busca produto, busca cliente, finalizar), "Detalhe da Venda" (status, QR Code, link DANFE) — ver [../04-frontend.md](../04-frontend.md).
