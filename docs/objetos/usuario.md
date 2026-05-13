# Objeto: Usuario

## Responsabilidade

Pessoa que faz login no sistema. Pertence a exatamente um tenant e tem exatamente um papel (`role`).

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| nome | string | sim | |
| email | string | sim | Único dentro do tenant; usado para login |
| senha_hash | string | sim | Hash forte (ex.: bcrypt/argon2); nunca a senha em claro |
| role | enum | sim | `admin` \| `vendedor` |
| ativo | boolean | sim | `false` bloqueia login |
| ultimo_login_em | timestamp | não | |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |
| deleted_at | timestamp | não | soft delete |

## Invariantes / Regras

- `(tenant_id, email)` é único — o mesmo e-mail pode existir em tenants diferentes.
- Senha sempre armazenada como hash. Nunca logada, nunca retornada por API.
- Mudar `role` é ação restrita a `admin`.
- Deletar (soft) um usuário invalida tokens ativos dele.

## Permissões por role

| Ação | admin | vendedor |
|------|:-----:|:--------:|
| Cadastrar/editar usuários | ✓ | — |
| Configurar integrações | ✓ | — |
| Ver relatórios consolidados | ✓ | ver só os próprios |
| Cadastrar cliente/produto | ✓ | ✓ |
| Executar venda | ✓ | ✓ |
| Cancelar venda | ✓ | apenas as próprias, em janela |

## Relacionamentos

- N:1 com [Tenant](tenant.md)
- 1:N com [Venda](venda.md) (como vendedor)

## Usado em

- [Auth multi-tenant](../features/auth-multi-tenant.md)
- [Executar Venda](../features/executar-venda.md) (registra `vendedor_id`)
