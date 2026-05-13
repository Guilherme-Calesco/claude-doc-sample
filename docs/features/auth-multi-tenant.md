# Feature: Autenticação Multi-tenant

## Objetivo

Permitir login de [Usuários](../objetos/usuario.md) de um [Tenant](../objetos/tenant.md), emitir JWT contendo `tenant_id` e `role`, e garantir que toda requisição autenticada opere isoladamente dentro do tenant.

## Atores

- Usuário (admin ou vendedor)
- Sistema (middleware de autenticação)

## Pré-condições

- Tenant existe e está `ativo=true`.
- Usuário existe, está `ativo=true` e pertence ao tenant.

## Fluxo principal

1. Cliente envia `POST /api/v1/auth/login` com `tenant_slug`, `email`, `senha`.
2. Sistema resolve o tenant pelo slug.
3. Sistema busca o usuário pelo email **dentro daquele tenant**.
4. Sistema verifica a senha contra `senha_hash`.
5. Sistema chama [`IAuthProvider.autenticar`](../05-contratos.md#iauthprovider) e retorna `{ token, refresh_token, expira_em }`.
6. Atualiza `usuarios.ultimo_login_em`.
7. Cliente envia o token em `Authorization: Bearer ...` em chamadas subsequentes.
8. Middleware decodifica o token via `IAuthProvider.validarToken`, popula contexto da requisição (`tenant_id`, `user_id`, `role`).

## Regras de negócio

- Falha de senha: resposta genérica `401` "credenciais inválidas" (não diferencia "usuário não existe" de "senha errada").
- 5 falhas consecutivas num intervalo curto: bloqueio temporário do usuário (rate limit por email).
- Tenant inativo: `401`.
- Usuário inativo ou soft-deleted: `401`.
- Token expira em 1h. `refresh_token` em 7 dias.
- Permissões por role: ver matriz em [../objetos/usuario.md](../objetos/usuario.md).
- **Toda** verificação de permissão acontece no backend, mesmo que o frontend já esconda o botão.

## Objetos envolvidos

- [Tenant](../objetos/tenant.md)
- [Usuario](../objetos/usuario.md)

## Contratos consumidos

- [`IAuthProvider`](../05-contratos.md#iauthprovider)
- [`IUsuarioRepository`](../05-contratos.md#iusuariorepository)
- [`ITenantRepository`](../05-contratos.md#itenantrepository)

## Endpoints relacionados

- `POST /api/v1/auth/login` — autenticar
- `POST /api/v1/auth/refresh` — renovar token
- `POST /api/v1/auth/logout` — revoga token atual
- `GET /api/v1/auth/me` — retorna `usuario_atual` + `tenant`
- `POST /api/v1/auth/esqueci-senha` — dispara e-mail (usa [email](email.md))
- `POST /api/v1/auth/redefinir-senha` — consome token de redefinição

Padrões gerais: ver [../03-apis.md](../03-apis.md).

## Telas relacionadas

- Login, perfil, esqueci/redefinir senha → ver [../04-frontend.md](../04-frontend.md).
