# Feature: Cadastro de Clientes

## Objetivo

Permitir que admin/vendedor cadastrem, editem, listem e desativem [Clientes](../objetos/cliente.md) do tenant.

## Atores

- Admin
- Vendedor

## Pré-condições

- Autenticado, com tenant ativo.

## Fluxo principal

### Criar

1. Cliente envia `POST /api/v1/clientes` com tipo, nome, documento, e (opcional) email, telefone, endereço.
2. Sistema valida documento (CPF se `tipo=pf`, CNPJ se `tipo=pj`).
3. Sistema verifica unicidade `(tenant_id, documento)`.
4. Persiste via [`IClienteRepository.salvar`](../05-contratos.md#iclienterepository).
5. Retorna `201` com o cliente criado.

### Editar

1. `PUT /api/v1/clientes/:id` — mesmas validações do criar.
2. Documento **não pode mudar** após criação (regra de negócio para evitar inconsistência com NFe históricas). Se necessário, criar novo cliente.

### Listar

1. `GET /api/v1/clientes?pagina=&tamanho=&filtro[nome]=&filtro[documento]=`.
2. Paginação e filtros conforme [../03-apis.md](../03-apis.md).

### Buscar por documento

1. `GET /api/v1/clientes/por-documento/:doc` — usado na tela de venda para auto-preencher.

### Excluir

1. `DELETE /api/v1/clientes/:id` — soft delete. Vendas históricas permanecem.

## Regras de negócio

- `documento` único por tenant.
- `documento` imutável após criação.
- Validação de CPF/CNPJ por algoritmo de dígito verificador antes de persistir.
- `endereco` opcional no cadastro, mas obrigatório no momento da venda (validado em [executar-venda](executar-venda.md)).

## Objetos envolvidos

- [Cliente](../objetos/cliente.md)

## Contratos consumidos

- [`IClienteRepository`](../05-contratos.md#iclienterepository)

## Endpoints relacionados

- `POST /api/v1/clientes`
- `GET /api/v1/clientes`
- `GET /api/v1/clientes/:id`
- `GET /api/v1/clientes/por-documento/:doc`
- `PUT /api/v1/clientes/:id`
- `DELETE /api/v1/clientes/:id`

Padrões gerais: [../03-apis.md](../03-apis.md).

## Telas relacionadas

- Lista, detalhe e formulário de clientes — ver [../04-frontend.md](../04-frontend.md).
