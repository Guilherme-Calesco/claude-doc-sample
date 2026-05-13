# Objeto: Venda

## Responsabilidade

Cabeçalho da transação de venda. Agrega itens, pagamento(s) e (opcionalmente) nota fiscal.

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| numero | integer | sim | Sequencial dentro do tenant; gerado pelo sistema |
| cliente_id | UUID | sim | FK → [Cliente](cliente.md) |
| vendedor_id | UUID | sim | FK → [Usuario](usuario.md) com `role=vendedor` ou `admin` |
| status | enum | sim | `aberta` \| `aguardando_pagamento` \| `paga` \| `cancelada` |
| total | money | sim | Soma dos itens. Travado ao finalizar. |
| observacao | string | não | |
| created_at | timestamp | sim | Data da venda |
| updated_at | timestamp | sim | |
| cancelada_em | timestamp | não | |
| cancelada_por | UUID | não | FK → Usuario |
| motivo_cancelamento | string | não | |

## Invariantes / Regras

- `(tenant_id, numero)` é único.
- `total` = soma de `quantidade * preco_unitario` de todos os [ItemVenda](item-venda.md). Recalculado e travado na transição `aberta → aguardando_pagamento`.
- Transições de status válidas:
  - `aberta → aguardando_pagamento` (ao finalizar carrinho)
  - `aguardando_pagamento → paga` (webhook do gateway)
  - `aguardando_pagamento → cancelada` (timeout ou ação manual)
  - `paga → cancelada` (somente admin, estorna pagamento e cancela NFe)
- Estoque é decrementado na transição `aberta → aguardando_pagamento`. Em cancelamento, estornado.
- Cancelar venda paga: dispara reembolso via gateway + cancelamento de NFe (se houver).

## Relacionamentos

- N:1 com [Tenant](tenant.md), [Cliente](cliente.md), [Usuario](usuario.md) (vendedor)
- 1:N com [ItemVenda](item-venda.md) (composição — itens só existem dentro da venda)
- 1:N com [Pagamento](pagamento.md) (várias tentativas; uma final bem-sucedida)
- 1:0..1 com [NotaFiscal](nota-fiscal.md)

## Usado em

- [Executar Venda](../features/executar-venda.md) — fluxo principal
- [Relatórios](../features/relatorios.md) — fonte primária
- [Nota Fiscal](../features/nota-fiscal.md) — origem dos dados de emissão
