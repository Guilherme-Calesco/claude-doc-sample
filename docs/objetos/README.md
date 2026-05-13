# Objetos do Domínio

Cada arquivo descreve uma entidade do domínio: atributos, invariantes, relacionamentos e onde é usada. **Os atributos vivem aqui e em mais lugar nenhum** — outros documentos linkam para cá.

## Inventário

| Arquivo | Responsabilidade |
|---------|------------------|
| [tenant.md](tenant.md) | Empresa/cliente do SaaS. Raiz do isolamento. |
| [usuario.md](usuario.md) | Pessoa que loga. Tem role e pertence a um tenant. |
| [cliente.md](cliente.md) | Comprador final (do tenant). |
| [produto.md](produto.md) | Item vendável. |
| [venda.md](venda.md) | Cabeçalho da transação de venda. |
| [item-venda.md](item-venda.md) | Linha da venda (produto + quantidade + preço travado). |
| [pagamento.md](pagamento.md) | Tentativa/concretização de pagamento. |
| [nota-fiscal.md](nota-fiscal.md) | Documento fiscal vinculado à venda. |
| [log-email.md](log-email.md) | Histórico de envio (auditoria e reenvio). |

## Diagrama de relacionamentos (textual)

```
Tenant (1) ──< Usuario          (N usuários por tenant)
Tenant (1) ──< Cliente          (N clientes por tenant)
Tenant (1) ──< Produto          (N produtos por tenant)
Tenant (1) ──< Venda            (N vendas por tenant)

Usuario (1, role=vendedor) ──< Venda
Cliente (1) ──< Venda
Venda   (1) ──< ItemVenda       (composição)
Produto (1) ──< ItemVenda

Venda   (1) ──< Pagamento       (uma venda pode ter várias tentativas)
Venda   (1) ──── NotaFiscal     (0..1)
Venda   (1) ──< LogEmail        (envios relacionados à venda)
```

## Convenções comuns a TODOS os objetos

- **PK**: `id` (UUID).
- **Isolamento**: `tenant_id` (UUID, NOT NULL, FK → Tenant) em todos exceto `Tenant`.
- **Timestamps**: `created_at`, `updated_at`, `deleted_at?` (soft delete).
- **Audit mínimo**: `created_by` (UUID, FK → Usuario) quando aplicável.

Detalhes de persistência: [../02-banco-de-dados.md](../02-banco-de-dados.md).
