# Objeto: Tenant

## Responsabilidade

Empresa/cliente do SaaS. Raiz do isolamento — toda informação no sistema pertence a exatamente um tenant.

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| nome | string | sim | Razão social ou nome fantasia |
| slug | string | sim | Identificador URL-safe único; usado em subdomínios/links |
| documento | string | sim | CNPJ |
| email_contato | string | sim | Para notificações administrativas |
| ativo | boolean | sim | `false` bloqueia login de todos os usuários do tenant |
| configuracoes | json | não | Preferências (gateway padrão, provider de NFe, etc.) |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |

## Invariantes / Regras

- `slug` é único globalmente.
- `documento` (CNPJ) é único globalmente.
- Desativar tenant impede login mas **não** deleta dados.
- Configurações específicas (qual gateway, qual provider de e-mail) ficam em `configuracoes` — ver factories em [../01-arquitetura.md](../01-arquitetura.md).

## Relacionamentos

- 1:N com [Usuario](usuario.md)
- 1:N com [Cliente](cliente.md)
- 1:N com [Produto](produto.md)
- 1:N com [Venda](venda.md)

## Usado em

- [Auth multi-tenant](../features/auth-multi-tenant.md) — toda requisição autenticada carrega `tenant_id`.
- Todos os fluxos do sistema — é a fronteira de isolamento.
