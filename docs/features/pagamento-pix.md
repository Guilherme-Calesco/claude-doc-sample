# Adaptador: Pix direto para Pagamento

## Contrato implementado

- [`IPagamentoGateway`](../05-contratos.md#ipagamentogateway)

Contrato genérico e ciclo de vida: [pagamento.md](pagamento.md).

## Visão

Integração direta com PSP/banco do tenant (ex.: Banco do Brasil, Inter, Sicoob) usando o padrão **Pix Cobrança Imediata (cob)** via API Pix do BCB. Sem intermediário — o tenant possui a conta e a chave Pix.

## Mapeamento contrato → provider

| Método do contrato | Endpoint / chamada no provider | Observação |
|--------------------|--------------------------------|------------|
| `cobrar(req)` | `PUT /v2/cob/{txid}` (criar cobrança imediata) | Cria `txid` curto e único (idempotência). |
| Geração do BR Code | `GET /v2/cob/{txid}` retorna `pixCopiaECola` + dados para QR Code | Frontend exibe ambos. |
| `consultarStatus(idExterno)` | `GET /v2/cob/{txid}` | `status` mapeado: `ATIVA→pendente`, `CONCLUIDA→pago`, `REMOVIDA_*→cancelado`. |
| `reembolsar(idExterno, valor?)` | `PUT /v2/pix/{e2eid}/devolucao/{id}` | Por `e2eid` da liquidação. Total ou parcial. |
| `validarWebhook(payload, assinatura)` | mTLS + verificação de cabeçalho | PSP exige mTLS — adaptador valida certificado. |

`txid` é gerado a partir do `Pagamento.id` para garantir idempotência e rastreabilidade.

## Configuração necessária

| Item | Onde |
|------|------|
| URL base do PSP | Configuração do tenant |
| `client_id` / `client_secret` | Cofre/secret manager |
| Certificado mTLS (`.pem`/`.p12`) | Cofre/secret manager |
| Chave Pix do tenant | `tenant.configuracoes.pix_chave` |
| URL de webhook configurada no PSP | `https://<host>/api/v1/webhooks/pix` |

> Cada tenant tem **suas próprias** credenciais e chave Pix. O adaptador resolve por `tenant_id` antes de chamar o PSP.

## Erros e fallback

| Erro do provider | Erro padronizado do contrato |
|------------------|------------------------------|
| 400 com `detail` específico | `falha_validacao` |
| 401/403 (token expirado) | adaptador tenta renovar; se persistir, `erro_configuracao` |
| 5xx ou timeout | `erro_temporario` → caso de uso pode reprocessar |
| Webhook com assinatura inválida | `erro_seguranca` → não persistir, retornar 401 |

## Particularidades

- Token OAuth do PSP tem TTL curto — adaptador faz cache em memória e renova.
- `pixCopiaECola` retornado é o payload para o frontend gerar QR Code (qualquer biblioteca).
- Webhook do PSP **não** envia o `Pagamento.id` original — adaptador localiza pelo `txid` ou `endToEndId`.
- Reembolso só funciona após confirmação (`pago`); até lá, "cancelamento" é remover a `cob`.

## Como trocar de provider

Para usar outro PSP/banco: criar `features/pagamento-<novo>.md` com este mesmo template, implementar o mesmo contrato, registrar na factory descrita em [../01-arquitetura.md](../01-arquitetura.md), e adicionar à lista em [../05-contratos.md](../05-contratos.md#ipagamentogateway). **Nada mais muda.**
