# Banco de Dados

Este documento descreve **estratégia** de persistência. Detalhes de campos de cada entidade vivem em [objetos/](objetos/).

## Estratégia multi-tenant

**Escolhida**: *shared database, shared schema, com `tenant_id` em todas as tabelas.*

| Critério | Por que essa opção |
|----------|-------------------|
| Operação | Uma única instância de BD, migrações simples |
| Custo | Mais barato no início |
| Risco | Vazamento entre tenants se filtro `tenant_id` for esquecido — mitigado via row-level security e/ou filtro forçado no repositório |
| Migração futura | Possível mover para schema-por-tenant ou DB-por-tenant sem alterar domínio (a fronteira é o [IxxxRepository](05-contratos.md)) |

## Convenções (valem para TODAS as tabelas)

| Coluna | Tipo | Regra |
|--------|------|-------|
| `id` | UUID | PK, gerado pela aplicação (não pelo BD) |
| `tenant_id` | UUID | NOT NULL, FK → `tenants(id)`, em **toda** tabela exceto `tenants` |
| `created_at` | timestamp | NOT NULL, default now() |
| `updated_at` | timestamp | NOT NULL, atualizado via trigger ou repositório |
| `deleted_at` | timestamp | NULL — soft delete onde aplicável |

## Índices obrigatórios

- Todo índice de consulta começa com `tenant_id` (`(tenant_id, ...)`).
- Chaves naturais únicas dentro do tenant ficam como `UNIQUE (tenant_id, <campo>)`.
- Exemplos:
  - `UNIQUE (tenant_id, email)` em `usuarios`
  - `UNIQUE (tenant_id, documento)` em `clientes`
  - `UNIQUE (tenant_id, codigo)` em `produtos`
  - `UNIQUE (tenant_id, numero)` em `vendas`

## Mapa tabela ↔ objeto

| Tabela | Objeto | Notas |
|--------|--------|-------|
| `tenants` | [Tenant](objetos/tenant.md) | A única sem `tenant_id` |
| `usuarios` | [Usuario](objetos/usuario.md) | |
| `clientes` | [Cliente](objetos/cliente.md) | |
| `produtos` | [Produto](objetos/produto.md) | |
| `vendas` | [Venda](objetos/venda.md) | |
| `itens_venda` | [ItemVenda](objetos/item-venda.md) | Composição com `vendas` (CASCADE) |
| `pagamentos` | [Pagamento](objetos/pagamento.md) | |
| `notas_fiscais` | [NotaFiscal](objetos/nota-fiscal.md) | |
| `logs_email` | [LogEmail](objetos/log-email.md) | |

> Campos por tabela: ver o arquivo do objeto correspondente. Não repetimos aqui.

## Regras transacionais críticas

- **Venda finalizada**: transição `aberta → aguardando_pagamento` + decremento de estoque + criação dos `itens_venda` ocorrem em **uma única transação**. Ver [features/executar-venda.md](features/executar-venda.md).
- **Pagamento confirmado via webhook**: atualização de `pagamentos.status` + transição de `vendas.status` em uma única transação.
- **Cancelamento de venda paga**: orquestrado pelo caso de uso, mas a alteração local de estado é transacional. Chamada ao gateway/NFe é externa e tem reconciliação.

## Auditoria e exclusão

- Soft delete onde houver utilidade histórica (clientes, produtos, usuários, tenants).
- Hard delete só em entidades técnicas (sessões expiradas, jobs concluídos).
- Itens de venda, pagamentos e notas fiscais **nunca** são excluídos — eventos de auditoria.

## Estratégia de leitura para relatórios

Relatórios não usam os mesmos repositórios das mutações. Eles passam por [IRelatorioQuery](05-contratos.md#irelatorioquery), o que permite:

- Usar SQL otimizado/agregado.
- Migrar para read replicas.
- Eventualmente, materializar views sem alterar o domínio.

Detalhes em [features/relatorios.md](features/relatorios.md).
