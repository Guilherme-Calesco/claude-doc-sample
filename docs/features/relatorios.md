# Feature: Relatórios

## Objetivo

Oferecer consultas agregadas sobre as vendas do tenant: por período, por vendedor, por produto, totais faturados. Consultas read-only, separadas das mutações.

## Atores

- Admin (vê tudo do tenant)
- Vendedor (vê apenas as próprias vendas)

## Pré-condições

- Autenticado, com tenant ativo.

## Fluxo principal

1. Cliente chama um endpoint de relatório com filtros (período obrigatório).
2. Sistema valida permissão (vendedor só pode consultar `vendedor_id = self`).
3. Sistema chama o método correspondente em [`IRelatorioQuery`](../05-contratos.md#irelatorioquery).
4. Retorna linhas agregadas conforme o relatório.

## Relatórios disponíveis

| Relatório | Endpoint | Linha de retorno |
|-----------|----------|------------------|
| Vendas por período | `GET /api/v1/relatorios/vendas-por-periodo` | data, qtde_vendas, total |
| Vendas por vendedor | `GET /api/v1/relatorios/vendas-por-vendedor` | vendedor, qtde_vendas, total |
| Vendas por produto | `GET /api/v1/relatorios/vendas-por-produto` | produto, qtde_unidades, total |
| Total faturado | `GET /api/v1/relatorios/total-faturado` | total |

Querystring comum:
- `inicio` e `fim` (datas, obrigatórios)
- `filtro[vendedor_id]`, `filtro[produto_id]`, `filtro[cliente_id]` (opcionais)
- `formato=json|csv`

## Regras de negócio

- Apenas vendas com `status=paga` entram nos totais. Canceladas e em aberto **não** contam.
- `inicio` e `fim` no fuso do tenant (configurável; default America/Sao_Paulo).
- Vendedor ignora `filtro[vendedor_id]` e usa o próprio `user_id` à força.
- Período máximo por consulta: 12 meses (proteção contra varredura).

## Export CSV

- `?formato=csv` retorna `text/csv` com BOM UTF-8 (Excel BR abre corretamente).
- Cabeçalho e linhas correspondem exatamente ao JSON.

## Objetos envolvidos

- [Venda](../objetos/venda.md) (fonte primária)
- [ItemVenda](../objetos/item-venda.md) (para granularidade por produto)
- [Usuario](../objetos/usuario.md) (vendedor)
- [Produto](../objetos/produto.md)

## Contratos consumidos

- [`IRelatorioQuery`](../05-contratos.md#irelatorioquery)

Por que **não** os repositórios de mutação? Performance e separação de responsabilidades — ver decisão em [../01-arquitetura.md](../01-arquitetura.md).

## Endpoints relacionados

Listados na tabela acima. Padrões gerais: [../03-apis.md](../03-apis.md).

## Telas relacionadas

- Dashboard com cards de totais; relatórios filtráveis com gráfico simples; botão exportar CSV — ver [../04-frontend.md](../04-frontend.md).
