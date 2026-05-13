# Objeto: Produto

## Responsabilidade

Item vendável do tenant. Mantém preço atual e estoque básico.

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| codigo | string | sim | Código interno do produto (SKU). Único dentro do tenant. |
| nome | string | sim | |
| descricao | string | não | |
| preco | money | sim | Preço unitário atual (BRL) |
| estoque | integer | sim | Quantidade disponível. Pode ser negativo se `permite_negativo=true`. |
| permite_negativo | boolean | sim | Padrão `false` |
| unidade | string | sim | Ex.: `un`, `kg`, `cx` |
| ncm | string | não | Código NCM para emissão de NFe |
| ativo | boolean | sim | `false` esconde de novas vendas, mantém em históricos |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |
| deleted_at | timestamp | não | soft delete |

## Invariantes / Regras

- `(tenant_id, codigo)` é único.
- `preco` > 0. Alterar preço **não** altera vendas já realizadas (preço travado em [ItemVenda](item-venda.md)).
- `estoque` é ajustado **atomicamente** pelo caso de uso de venda. Ver [Executar Venda](../features/executar-venda.md).
- Para emitir NFe, `ncm` é **obrigatório**. Validação no caso de uso, não no cadastro.

## Relacionamentos

- N:1 com [Tenant](tenant.md)
- 1:N com [ItemVenda](item-venda.md)

## Usado em

- [Cadastro de Produtos](../features/cadastro-produtos.md)
- [Executar Venda](../features/executar-venda.md)
