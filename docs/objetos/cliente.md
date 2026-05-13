# Objeto: Cliente

## Responsabilidade

Comprador final (do tenant). Não loga no sistema. Existe principalmente para vincular vendas e permitir emissão de NFe.

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| tipo | enum | sim | `pf` (pessoa física) \| `pj` (pessoa jurídica) |
| nome | string | sim | Nome completo ou razão social |
| documento | string | sim | CPF (se `pf`) ou CNPJ (se `pj`) |
| email | string | não | Para envio de NFe e comprovantes |
| telefone | string | não | |
| endereco | json | não | Logradouro, número, complemento, bairro, cidade, UF, CEP |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |
| deleted_at | timestamp | não | soft delete |

## Invariantes / Regras

- `(tenant_id, documento)` é único.
- `documento` validado por algoritmo de dígito verificador (CPF ou CNPJ).
- Para emitir NFe, `endereco` é **obrigatório**. Validação acontece no caso de uso de venda, não no cadastro.
- Excluir cliente é soft delete; vendas históricas permanecem.

## Relacionamentos

- N:1 com [Tenant](tenant.md)
- 1:N com [Venda](venda.md)

## Usado em

- [Cadastro de Clientes](../features/cadastro-clientes.md)
- [Executar Venda](../features/executar-venda.md)
- [Nota Fiscal](../features/nota-fiscal.md) — dados do destinatário
