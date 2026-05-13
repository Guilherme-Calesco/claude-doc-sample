# APIs (Padrões)

Este documento define os **padrões REST** comuns a todos os endpoints. A lista de endpoints específicos de cada feature vive em [features/](features/).

## Convenções gerais

- Prefixo: `/api/v1`.
- Formato: JSON (request e response).
- Charset: UTF-8.
- Datas: ISO 8601 com timezone (`2026-05-13T10:30:00-03:00`).
- IDs: UUID v4 em string.
- Money: inteiro em centavos (`12345` = R$ 123,45) **OU** string decimal com 2 casas (`"123.45"`). Padrão do projeto: **inteiro em centavos** (evita arredondamento em ponto flutuante).

## Autenticação

Toda rota (exceto `/auth/login` e webhooks) exige header:

```
Authorization: Bearer <jwt>
```

Claims do JWT:

```json
{
  "sub": "<user_id>",
  "tenant_id": "<tenant_id>",
  "role": "admin" | "vendedor",
  "exp": <timestamp>,
  "iat": <timestamp>
}
```

`tenant_id` e `role` **nunca** vêm de query/body. Vêm sempre do token. Detalhes do fluxo em [features/auth-multi-tenant.md](features/auth-multi-tenant.md).

## Versionamento

- Mudanças retrocompatíveis: somar campos opcionais, novos endpoints — fica em `/v1`.
- Mudanças quebra-contrato: novo prefixo `/api/v2`. `/v1` mantida em paralelo por janela de descontinuação.

## Formato de resposta

### Sucesso simples (recurso único)

```json
{ "data": { ...recurso... } }
```

### Sucesso (lista paginada)

```json
{
  "data": [ ... ],
  "paginacao": {
    "pagina": 1,
    "tamanho": 20,
    "total": 137,
    "total_paginas": 7
  }
}
```

### Erro (RFC 7807 / Problem Details adaptado)

```json
{
  "tipo": "validacao_falhou",
  "titulo": "Dados inválidos",
  "status": 422,
  "detalhe": "O campo 'documento' não é um CPF válido.",
  "instancia": "/api/v1/clientes",
  "erros": [
    { "campo": "documento", "codigo": "cpf_invalido", "mensagem": "..." }
  ]
}
```

### Códigos HTTP usados

| Código | Significado |
|--------|-------------|
| 200 | OK |
| 201 | Recurso criado |
| 204 | Sucesso sem corpo (ex.: delete) |
| 400 | Requisição malformada |
| 401 | Sem autenticação |
| 403 | Autenticado mas sem permissão |
| 404 | Recurso não encontrado (sempre 404, nunca 403, para não vazar existência cross-tenant) |
| 409 | Conflito (ex.: duplicidade) |
| 422 | Validação falhou |
| 429 | Rate limit |
| 500 | Erro inesperado (sem detalhes vazados) |

## Paginação, ordenação e filtros

Querystring padrão:

```
?pagina=1&tamanho=20&ordenar=-created_at&filtro[nome]=joao
```

- `pagina` começa em 1.
- `tamanho` máximo: 100.
- `ordenar`: nome do campo (prefixo `-` = desc, múltiplos separados por vírgula).
- `filtro[campo]`: filtro de igualdade (cada feature pode declarar operadores específicos).

## Webhooks recebidos

Endpoint padrão: `POST /api/v1/webhooks/<provider>`.

Regras:

1. **Não exigem JWT.** Validação é por **assinatura HMAC** específica do provider (segredo guardado por tenant ou globalmente).
2. Cada adaptador (ex.: [pagamento-stripe](features/pagamento-stripe.md)) define como validar.
3. Resposta `200` apenas após persistir o evento (com idempotência por `id_externo`). Falha → `5xx` para que o provider tente de novo.
4. Sem efeitos colaterais antes da validação da assinatura.

## Rate limit

- Por `tenant_id` + `user_id`.
- Padrão: 60 requisições/minuto por usuário; webhooks isentos.
- Retorna `429` com header `Retry-After`.

## Endpoints (índice por feature)

A lista por feature está nos respectivos arquivos:

- [Auth](features/auth-multi-tenant.md)
- [Clientes](features/cadastro-clientes.md)
- [Produtos](features/cadastro-produtos.md)
- [Vendas](features/executar-venda.md)
- [Relatórios](features/relatorios.md)
- [Pagamento](features/pagamento.md)
- [Nota Fiscal](features/nota-fiscal.md)
- [E-mail](features/email.md)
