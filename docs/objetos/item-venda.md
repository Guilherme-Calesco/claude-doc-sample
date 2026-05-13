# Objeto: ItemVenda

## Responsabilidade

Linha de uma venda: um produto, uma quantidade, um preço unitário **travado no momento da venda**. Não existe fora da venda (composição).

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) (redundante mas obrigatório para isolamento) |
| venda_id | UUID | sim | FK → [Venda](venda.md) |
| produto_id | UUID | sim | FK → [Produto](produto.md) |
| quantidade | decimal | sim | Suporta fracionado (ex.: 1.5 kg) |
| preco_unitario | money | sim | **Travado** no momento da venda (cópia do preço do produto) |
| subtotal | money | sim | `quantidade * preco_unitario` |
| descricao_produto_snapshot | string | sim | Cópia do nome do produto (caso seja editado/excluído depois) |

## Invariantes / Regras

- `quantidade` > 0.
- `preco_unitario` é **imutável** após a venda passar para `aguardando_pagamento`.
- `subtotal` é sempre derivado de `quantidade * preco_unitario` — armazenado para evitar recálculo em relatórios, mas tem que bater.
- Itens são apagados (hard delete) somente se a venda inteira for apagada — soft delete não se aplica.

## Relacionamentos

- N:1 com [Venda](venda.md) (composição)
- N:1 com [Produto](produto.md)

## Usado em

- [Executar Venda](../features/executar-venda.md)
- [Nota Fiscal](../features/nota-fiscal.md) — vira linha do documento fiscal
- [Relatórios](../features/relatorios.md) — granularidade de "vendas por produto"
