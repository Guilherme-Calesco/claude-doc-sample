# Adaptador: NFe.io para Nota Fiscal

## Contrato implementado

- [`INotaFiscalProvider`](../05-contratos.md#inotafiscalprovider)

Contrato genérico e ciclo de vida: [nota-fiscal.md](nota-fiscal.md).

## Visão

Integração com a API REST da [NFe.io](https://nfe.io). Cobre NFe (mercadorias) e NFSe (serviços). Este adaptador foca em NFe — para NFSe pode-se criar uma variação ou estender este.

## Mapeamento contrato → provider

| Método do contrato | Endpoint NFe.io | Observação |
|--------------------|-----------------|------------|
| `emitir(req)` | `POST /v2/companies/{companyId}/productinvoices` | Retorna `id` do provider — guardar em `NotaFiscal.id_externo`. |
| `consultar(idExterno)` | `GET /v2/companies/{companyId}/productinvoices/{id}` | Mapear `flowStatus` para o enum `StatusNF`. |
| `cancelar(idExterno, motivo)` | `DELETE /v2/companies/{companyId}/productinvoices/{id}` com payload `{ reason: motivo }` | Só dentro da janela legal. |
| `validarWebhook(payload, assinatura)` | Validação por header de assinatura + chave configurada | Documentar segredo no painel NFe.io. |

### Mapeamento de payload (Venda → NFe.io)

| Origem (sistema) | Destino (payload NFe.io) |
|------------------|--------------------------|
| `Tenant.documento` | `companyId` resolvido na NFe.io |
| `Cliente` | `borrower` (CPF/CNPJ, nome, endereço) |
| `ItemVenda[]` | `items[]` (description, code, quantity, unitPrice, ncm) |
| `Venda.total` | `services_amount` — calculado, não confiar no provider |
| Natureza da operação | Configurável por tenant (`tenant.configuracoes.nf_natureza_operacao`) |
| CFOP | Configurável por tipo de operação |

## Configuração necessária

| Item | Onde |
|------|------|
| `NFEIO_API_KEY` | Cofre/secret manager |
| `companyId` por tenant | `tenant.configuracoes.nfeio_company_id` |
| Ambiente (produção/homologação) | `tenant.configuracoes.nfeio_ambiente` |
| URL de webhook | Configurada no painel NFe.io para `https://<host>/api/v1/webhooks/nfeio` |
| `tenant.configuracoes.nf_natureza_operacao` | Ex.: "Venda de mercadoria" |
| `tenant.configuracoes.nf_cfop_padrao` | Ex.: "5102" |

## Erros e fallback

| Erro NFe.io | Erro padronizado do contrato |
|-------------|------------------------------|
| 400 com `errors[]` | `falha_validacao` com lista normalizada |
| 401/403 | `erro_configuracao` |
| 422 (rejeição SEFAZ) | `NotaFiscal.status = rejeitada` + `motivo_rejeicao` |
| 5xx ou timeout | `erro_temporario` → retry com backoff |
| Webhook com assinatura inválida | `erro_seguranca` → não persistir |

## Particularidades

- Emissão é **assíncrona**: a primeira resposta tem `flowStatus=Processing`. Status final vem via webhook.
- Cancelamento exige `motivo` com mínimo de 15 caracteres (regra SEFAZ).
- PDF (DANFE) e XML são URLs públicas temporárias retornadas pelo provider; armazenar localmente uma cópia se houver requisito de retenção de longo prazo.
- Eventos relevantes recebidos por webhook: `productinvoice.issued`, `productinvoice.rejected`, `productinvoice.cancelled`.

## Como trocar de provider

Para usar outro provider (Focus NFe, NFe.io alternativo, integração direta SEFAZ): criar `features/nota-fiscal-<novo>.md`, implementar o mesmo contrato, registrar na factory em [../01-arquitetura.md](../01-arquitetura.md), adicionar à lista em [../05-contratos.md](../05-contratos.md#inotafiscalprovider). **Nada mais muda.**
