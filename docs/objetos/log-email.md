# Objeto: LogEmail

## Responsabilidade

Histórico de e-mails enviados pelo sistema. Serve para auditoria, reenvio e diagnóstico.

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| provider | string | sim | Identificador do adaptador: `resend`, etc. |
| id_externo | string | não | ID retornado pelo provider |
| de | string | sim | Endereço remetente |
| para | string[] | sim | Lista de destinatários |
| assunto | string | sim | |
| template_id | string | não | Se enviado via template |
| variaveis | json | não | Variáveis do template |
| corpo_texto | string | não | Snapshot do corpo enviado (se não usou template) |
| corpo_html | string | não | Snapshot do corpo enviado |
| referencia_tipo | string | não | Ex.: `venda`, `nota_fiscal` |
| referencia_id | UUID | não | ID do objeto relacionado |
| status | enum | sim | `enfileirado` \| `enviado` \| `entregue` \| `aberto` \| `clicado` \| `bounced` \| `reclamacao` |
| erro | string | não | Mensagem se falhou |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |

## Invariantes / Regras

- Snapshot do corpo é armazenado **apenas** para e-mails operacionais relevantes (comprovante, NFe). Para volume grande/marketing, armazenar só metadados.
- `status` evolui exclusivamente via webhook validado do provider.
- Dados sensíveis (senhas, tokens) nunca podem ser logados aqui — checagem no caso de uso.

## Relacionamentos

- N:1 com [Tenant](tenant.md)
- Referência opcional (polimórfica) a [Venda](venda.md) ou [NotaFiscal](nota-fiscal.md) via `referencia_tipo` + `referencia_id`.

## Usado em

- [E-mail (contrato)](../features/email.md)
- Adaptador: [Resend](../features/email-resend.md)
- [Executar Venda](../features/executar-venda.md) — comprovante enviado ao cliente
