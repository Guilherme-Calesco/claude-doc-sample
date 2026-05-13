# Adaptador: Resend para E-mail

## Contrato implementado

- [`IEmailProvider`](../05-contratos.md#iemailprovider)

Contrato genérico: [email.md](email.md).

## Visão

Integração com a API REST da [Resend](https://resend.com). Envio transacional simples, com suporte a templates e webhooks de ciclo de vida (delivered, opened, bounced, complained).

## Mapeamento contrato → provider

| Método do contrato | Endpoint Resend | Observação |
|--------------------|-----------------|------------|
| `enviar(req)` | `POST /emails` com `from`, `to`, `subject`, `html`/`text`, `attachments?` | Retorna `id` — guardar em `LogEmail.id_externo`. |
| `enviarComTemplate(req)` | Renderiza template localmente (ou usa Resend React Email) e chama `POST /emails` | Resend não tem "template id" no estilo SendGrid — render é responsabilidade do adaptador. |
| `validarWebhook(payload, assinatura)` | Header `svix-id` + `svix-signature` validados com webhook secret | Resend usa Svix para webhooks. |

### Eventos recebidos via webhook

| Evento Resend | `EventoEmail` normalizado |
|---------------|---------------------------|
| `email.sent` | `enviado` |
| `email.delivered` | `entregue` |
| `email.opened` | `aberto` |
| `email.clicked` | `clicado` |
| `email.bounced` | `bounced` |
| `email.complained` | `reclamacao` |

## Configuração necessária

| Item | Onde |
|------|------|
| `RESEND_API_KEY` | Cofre/secret manager |
| `RESEND_WEBHOOK_SECRET` | Cofre/secret manager |
| Domínio verificado no Resend | Painel Resend |
| Remetente padrão (`from`) | `tenant.configuracoes.email_remetente` (ex.: `vendas@minhaempresa.com.br`) |
| URL de webhook | `https://<host>/api/v1/webhooks/resend` |

> Domínio precisa estar **verificado** (DKIM/SPF) antes do envio. Validação acontece no painel, fora do sistema.

## Erros e fallback

| Erro Resend | Erro padronizado do contrato |
|-------------|------------------------------|
| 422 `validation_error` | `falha_validacao` |
| 401 `invalid_api_key` | `erro_configuracao` |
| 429 `rate_limit_exceeded` | `erro_temporario` (retry com backoff) |
| 5xx | `erro_temporario` |
| Assinatura de webhook inválida | `erro_seguranca` → 401, não persistir |

## Particularidades

- Resend exige domínio próprio verificado — não é possível usar e-mail genérico (`@gmail.com`) como remetente.
- Templates: como o Resend renderiza HTML "puro", o adaptador mantém uma camada local de templates (texto + variáveis), gerando HTML/texto antes de enviar.
- Anexos têm limite de tamanho — checar no adaptador antes de enviar (ex.: DANFE pequeno, OK; XML em base64, OK).
- Webhooks Resend usam Svix — usar SDK Svix para validação (`svix.Webhook.verify`).

## Como trocar de provider

Para usar outro provedor (SendGrid, AWS SES, Mailgun, Postmark): criar `features/email-<novo>.md`, implementar o mesmo contrato, registrar na factory em [../01-arquitetura.md](../01-arquitetura.md), adicionar à lista em [../05-contratos.md](../05-contratos.md#iemailprovider). **Nada mais muda.**
