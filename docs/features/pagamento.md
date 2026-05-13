# Feature: Pagamento (Contrato Genérico)

## Objetivo

Definir o ciclo de vida de um [Pagamento](../objetos/pagamento.md) e o contrato genérico que todo adaptador de gateway implementa. **Este arquivo não fala de nenhum gateway específico** — adaptadores ficam em arquivos separados.

## Atores

- [Executar Venda](executar-venda.md) (consumidor principal)
- Adaptadores de gateway (implementam o contrato)
- Webhook do provider (atualiza status)

## Pré-condições

- Venda em status `aguardando_pagamento`.
- Adaptador para o gateway escolhido configurado para o tenant.

## Fluxo principal

```
1. Caso de uso resolve adaptador via PagamentoGatewayFactory
2. Chama IPagamentoGateway.cobrar(req)
3. Adaptador retorna CobrancaResponse com id_externo + dados específicos
4. Sistema persiste Pagamento status=pendente
5. Cliente paga (Pix QR, checkout, etc.)
6. Provider envia webhook → POST /api/v1/webhooks/<gateway>
7. Adaptador valida assinatura e normaliza para EventoPagamento
8. Sistema atualiza Pagamento.status e (se "pago") atualiza Venda.status
```

## Ciclo de vida de Pagamento

```
       cobrar()
          │
          ▼
      pendente ───► autorizado ───► pago
          │              │            │
          │              └──► falhou  └──► estornado
          └──► cancelado
```

Transições inválidas (ex.: `pago → pendente`) são rejeitadas pelo domínio.

## Regras de negócio (válidas para qualquer gateway)

- **Status só muda por webhook validado** ou por consulta explícita (`IPagamentoGateway.consultarStatus`). Frontend não pode marcar como pago.
- **Idempotência**: webhook recebido duas vezes com mesmo `id_externo` resulta no mesmo estado — processamento é idempotente.
- **Reembolso**: só de pagamentos `pago`. Pode ser total ou parcial (parcial trata-se como nova linha de [Pagamento](../objetos/pagamento.md) negativa? — não; usa-se mesmo `Pagamento` com flag de estorno; ver implementação por gateway).
- **Falhas técnicas** (timeout, 5xx do provider) **não** alteram o status; ficam em retry. Falha de **negócio** (recusa de cartão) altera para `falhou`.
- **Sem dado sensível** persistido (PAN, CVV). Apenas tokens, brand, last4.

## Seleção de gateway (factory)

`PagamentoGatewayFactory.get(tenant, opcoes)` resolve o adaptador a partir de:

1. `opcoes.gateway` (preferência explícita do caso de uso).
2. `tenant.configuracoes.gateway_padrao`.
3. Constante de fallback do sistema.

Adicionar um gateway novo = criar um adaptador + registrar na factory + adicionar à lista em [../05-contratos.md](../05-contratos.md#ipagamentogateway). **Nenhum caso de uso muda.**

## Objetos envolvidos

- [Pagamento](../objetos/pagamento.md)
- [Venda](../objetos/venda.md)

## Contratos consumidos

- [`IPagamentoGateway`](../05-contratos.md#ipagamentogateway)

## Implementações conhecidas

- [Pix direto](pagamento-pix.md)
- [Stripe](pagamento-stripe.md)

## Endpoints relacionados

- `POST /api/v1/webhooks/pix` — webhook do banco/PSP de Pix (ver adaptador)
- `POST /api/v1/webhooks/stripe` — webhook Stripe
- Endpoints de cobrança e consulta são acionados **indiretamente** pelos endpoints de venda (ver [executar-venda.md](executar-venda.md)).

Padrões de webhook: [../03-apis.md](../03-apis.md#webhooks-recebidos).

## Telas relacionadas

- Após finalizar venda: tela exibe dados específicos do método (QR Code Pix, redirect Stripe) — ver [../04-frontend.md](../04-frontend.md).
