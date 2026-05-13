# Feature: E-mail (Contrato Genérico)

## Objetivo

Definir o contrato genérico para envio de e-mails transacionais (comprovantes, recuperação de senha, notificações). Adaptadores específicos ficam em arquivos separados.

## Atores

- Casos de uso que disparam e-mails ([executar-venda](executar-venda.md), [auth-multi-tenant](auth-multi-tenant.md))
- Provider de e-mail (sistema externo)
- Webhook do provider (entrega, bounce, etc.)

## Pré-condições

- Tenant tem provider de e-mail configurado, com domínio verificado.

## Fluxo principal

```
1. Caso de uso chama IEmailProvider.enviar() ou enviarComTemplate()
2. Adaptador valida campos mínimos, chama API do provider
3. Sistema persiste LogEmail status=enviado + id_externo
4. Provider envia o e-mail e dispara webhooks sobre o ciclo de vida
5. POST /api/v1/webhooks/<email-provider>
6. Adaptador valida e normaliza para EventoEmail
7. Sistema atualiza LogEmail.status (entregue, aberto, bounced, etc.)
```

## Tipos de e-mail

| Tipo | Disparador | Template |
|------|-----------|----------|
| Comprovante de venda | [executar-venda](executar-venda.md) ao confirmar pagamento | `comprovante_venda` |
| NFe emitida | [nota-fiscal](nota-fiscal.md) após `status=emitida` | `nfe_emitida` (anexa DANFE/XML ou linka) |
| Recuperação de senha | [auth-multi-tenant](auth-multi-tenant.md) | `redefinir_senha` |
| Boas-vindas usuário | Quando admin cria novo usuário | `boas_vindas_usuario` |

## Regras de negócio

- Envio é "best effort" — falha não invalida o fluxo de negócio que o disparou.
- Toda chamada é registrada em [LogEmail](../objetos/log-email.md), independente de sucesso.
- Conteúdo sensível (token de redefinição) é gerado pelo caso de uso, **não** pelo template — o template recebe um link já assinado e com TTL curto.
- Webhooks atualizam `LogEmail.status` (`enviado → entregue → aberto/clicado` ou `bounced`/`reclamacao`).
- Reenvio: caso de uso lê o `LogEmail` e dispara novamente com mesmos dados — gera **novo** `LogEmail` (não sobrescreve).

## Seleção de provider (factory)

`EmailProviderFactory.get(tenant)` resolve via `tenant.configuracoes.email_provider`.

Adicionar provider novo = criar adaptador + registrar na factory + adicionar à lista em [../05-contratos.md](../05-contratos.md#iemailprovider). **Nenhum caso de uso muda.**

## Objetos envolvidos

- [LogEmail](../objetos/log-email.md)

## Contratos consumidos

- [`IEmailProvider`](../05-contratos.md#iemailprovider)

## Implementações conhecidas

- [Resend](email-resend.md)

## Endpoints relacionados

- `POST /api/v1/webhooks/<email-provider>` — eventos de entrega/bounce/etc.

E-mails são **disparados internamente** pelos casos de uso; não há endpoint público para envio arbitrário.

## Telas relacionadas

- Configuração de provider (admin) — ver [../04-frontend.md](../04-frontend.md).
- Histórico de e-mails enviados de uma venda — ver detalhe da venda.
