# Feature: Cadastro de Produtos

## Objetivo

Permitir cadastrar, editar, listar e desativar [Produtos](../objetos/produto.md) do tenant, controlar preço e estoque básico.

## Atores

- Admin (criar, editar, excluir)
- Vendedor (apenas listar/buscar para usar em venda)

## Pré-condições

- Autenticado, com tenant ativo.
- Para criar/editar/excluir: role `admin`.

## Fluxo principal

### Criar

1. `POST /api/v1/produtos` com codigo, nome, descricao, preço, estoque inicial, unidade, NCM (opcional).
2. Sistema valida unicidade `(tenant_id, codigo)`.
3. Sistema valida `preco > 0` e `estoque >= 0` (ou aceita negativo se `permite_negativo=true`).
4. Persiste via [`IProdutoRepository.salvar`](../05-contratos.md#iprodutorepository).
5. Retorna `201`.

### Editar

1. `PUT /api/v1/produtos/:id` — pode alterar nome, descrição, preço, NCM, status `ativo`.
2. **Alterar preço não afeta vendas já realizadas** — o preço é congelado em [ItemVenda](../objetos/item-venda.md) no momento da venda.

### Ajustar estoque

1. `POST /api/v1/produtos/:id/ajustar-estoque` com `delta` (positivo entra, negativo sai) e `motivo`.
2. Persiste via [`IProdutoRepository.ajustarEstoque`](../05-contratos.md#iprodutorepository).
3. Operação atômica (transação).

### Listar / buscar

- `GET /api/v1/produtos?filtro[nome]=&filtro[codigo]=&filtro[ativo]=true`.
- `GET /api/v1/produtos/por-codigo/:codigo` — usado pela tela de venda (scanner).

### Excluir

- `DELETE /api/v1/produtos/:id` — soft delete. Vendas históricas mantêm `descricao_produto_snapshot`.

## Regras de negócio

- `codigo` único por tenant.
- `preco > 0` sempre.
- Estoque pode ficar negativo somente se `permite_negativo=true`.
- NCM é opcional no cadastro mas **obrigatório** para emitir NFe (checado em [nota-fiscal](nota-fiscal.md)).

## Objetos envolvidos

- [Produto](../objetos/produto.md)

## Contratos consumidos

- [`IProdutoRepository`](../05-contratos.md#iprodutorepository)

## Endpoints relacionados

- `POST /api/v1/produtos`
- `GET /api/v1/produtos`
- `GET /api/v1/produtos/:id`
- `GET /api/v1/produtos/por-codigo/:codigo`
- `PUT /api/v1/produtos/:id`
- `POST /api/v1/produtos/:id/ajustar-estoque`
- `DELETE /api/v1/produtos/:id`

Padrões gerais: [../03-apis.md](../03-apis.md).

## Telas relacionadas

- Lista e formulário de produtos; ajuste de estoque — ver [../04-frontend.md](../04-frontend.md).
