# Adaptador: Stripe para Pagamento

## Contrato implementado

- [`IPagamentoGateway`](../05-contratos.md#ipagamentogateway)

Contrato genérico e ciclo de vida: [pagamento.md](pagamento.md).

## Visão

Integração com Stripe via API de **PaymentIntents** (cartão de crédito/débito internacional e local). Para Pix no Brasil, usar o adaptador [Pix direto](pagamento-pix.md) — este aqui é para cartão.

## Mapeamento contrato → provider

| Método do contrato | API / SDK Stripe | Observação |
|--------------------|------------------|------------|
| `cobrar(req)` | `POST /v1/payment_intents` com `amount`, `currency=brl`, `metadata.venda_id`, `automatic_payment_methods` | Usa **chave de idempotência** = `Pagamento.id`. |
| Confirmação | Stripe Elements/Checkout no frontend confirma o `PaymentIntent` | Backend não toca em dado de cartão. |
| `consultarStatus(idExterno)` | `GET /v1/payment_intents/{id}` | Mapear status (`requires_action→pendente`, `succeeded→pago`, `canceled→cancelado`, `requires_payment_method→falhou`). |
| `reembolsar(idExterno, valor?)` | `POST /v1/refunds` com `payment_intent`, `amount?` | Parcial passa `amount`; total omite. |
| `validarWebhook(payload, assinatura)` | Header `Stripe-Signature` + `STRIPE_WEBHOOK_SECRET` | SDK Stripe expõe `constructEvent`. |

## Configuração necessária

| Item | Onde |
|------|------|
| `STRIPE_SECRET_KEY` (chave da plataforma OU connected account) | Cofre/secret manager |
| `STRIPE_WEBHOOK_SECRET` | Cofre/secret manager |
| Modelo de conta (plataforma única vs Connect) | Configuração global do SaaS |
| URL de webhook registrada no painel Stripe | `https://<host>/api/v1/webhooks/stripe` |

> Se o SaaS usar **Stripe Connect**, cada tenant tem seu `stripe_account_id` em `tenant.configuracoes` e o adaptador anexa o header `Stripe-Account` em cada chamada. Se for plataforma única, há uma única chave para todos.

## Erros e fallback

| Erro Stripe | Erro padronizado do contrato |
|-------------|------------------------------|
| `StripeCardError` (cartão recusado) | `falhou` (status do Pagamento) |
| `StripeInvalidRequestError` | `falha_validacao` |
| `StripeRateLimitError` | `erro_temporario` (retry com backoff) |
| `StripeAPIError` / `StripeConnectionError` | `erro_temporario` |
| Assinatura de webhook inválida | `erro_seguranca` → não persistir |

## Particularidades

- **Idempotência obrigatória** em `cobrar`: chave = `Pagamento.id`. Stripe garante mesma resposta para chave repetida.
- Webhook **deve** ser processado o mais rápido possível (Stripe espera 200 em poucos segundos). Persistir evento e processar assíncrono se necessário.
- Eventos relevantes: `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded`.
- `metadata.venda_id` é incluso na criação — facilita reconciliação manual.
- Valores em **centavos** (`amount: 12345` = R$ 123,45), bate com a convenção do projeto ([../03-apis.md](../03-apis.md)).

## Como trocar de provider

Para usar outro processador de cartão: criar `features/pagamento-<novo>.md`, implementar o mesmo contrato, registrar na factory ([../01-arquitetura.md](../01-arquitetura.md)), adicionar à lista em [../05-contratos.md](../05-contratos.md#ipagamentogateway). **Nada mais muda.**
