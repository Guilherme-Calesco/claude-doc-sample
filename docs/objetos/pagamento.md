# Objeto: Pagamento

## Responsabilidade

Tentativa/concretização de pagamento de uma venda. Uma venda pode ter várias linhas de pagamento (tentativas que falharam + a final bem-sucedida).

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| venda_id | UUID | sim | FK → [Venda](venda.md) |
| gateway | string | sim | Identificador do adaptador: `pix`, `stripe`, etc. |
| id_externo | string | sim | ID retornado pelo gateway (ex.: PaymentIntent do Stripe) |
| metodo | enum | sim | `pix` \| `cartao_credito` \| `cartao_debito` \| `boleto` |
| valor | money | sim | Valor desta tentativa |
| status | enum | sim | `pendente` \| `autorizado` \| `pago` \| `falhou` \| `estornado` \| `cancelado` |
| motivo_falha | string | não | Mensagem normalizada quando `status=falhou` |
| dados_metodo | json | não | Específico do método (ex.: QR Code Pix, brand do cartão) |
| pago_em | timestamp | não | Preenchido na transição para `pago` |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |

## Invariantes / Regras

- `id_externo` é único por `gateway` (mesmo gateway nunca emite o mesmo ID duas vezes).
- Atualização de status vem **sempre** de webhook validado, nunca de cliente HTTP confiável.
- Transições válidas: `pendente → autorizado → pago`, `pendente → falhou`, `pago → estornado`.
- Quando um Pagamento entra em `pago`, a [Venda](venda.md) associada transita para `paga` (se ainda não estava).
- `dados_metodo` nunca armazena dado sensível (PAN completo, CVV). Apenas tokens/brand/last4.

## Relacionamentos

- N:1 com [Venda](venda.md)

## Usado em

- [Executar Venda](../features/executar-venda.md)
- [Pagamento (contrato)](../features/pagamento.md)
- Adaptadores: [Pix](../features/pagamento-pix.md), [Stripe](../features/pagamento-stripe.md)
