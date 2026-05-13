# Objeto: NotaFiscal

## Responsabilidade

Documento fiscal vinculado a uma venda. Representa o resultado da emissão via [INotaFiscalProvider](../05-contratos.md#inotafiscalprovider).

## Atributos

| Nome | Tipo | Obrigatório | Observação |
|------|------|-------------|------------|
| id | UUID | sim | PK |
| tenant_id | UUID | sim | FK → [Tenant](tenant.md) |
| venda_id | UUID | sim | FK → [Venda](venda.md). Único — uma venda tem no máximo uma NF "vigente". |
| provider | string | sim | Identificador do adaptador: `nfeio`, etc. |
| id_externo | string | sim | ID na plataforma do provider |
| numero | string | não | Número fiscal (preenchido quando autorizada pela SEFAZ) |
| serie | string | não | Série fiscal |
| chave_acesso | string | não | Chave de 44 dígitos da NFe |
| status | enum | sim | `processando` \| `emitida` \| `rejeitada` \| `cancelada` |
| motivo_rejeicao | string | não | |
| pdf_url | string | não | URL do DANFE em PDF |
| xml_url | string | não | URL do XML da NFe |
| emitida_em | timestamp | não | |
| cancelada_em | timestamp | não | |
| motivo_cancelamento | string | não | |
| created_at | timestamp | sim | |
| updated_at | timestamp | sim | |

## Invariantes / Regras

- Uma venda só tem **uma** NF vigente (não cancelada). Reemitir é cancelar a anterior e criar nova.
- Status final (`emitida`, `rejeitada`, `cancelada`) só muda via webhook ou consulta explícita ao provider.
- Cancelar NF emitida só é possível dentro da janela legal (atualmente 24h após emissão para NFe).
- `numero`, `serie` e `chave_acesso` só ficam disponíveis após `status=emitida`.

## Relacionamentos

- N:1 com [Tenant](tenant.md), [Venda](venda.md)

## Usado em

- [Nota Fiscal (contrato)](../features/nota-fiscal.md)
- Adaptador: [NFe.io](../features/nota-fiscal-nfeio.md)
- [Executar Venda](../features/executar-venda.md) — emissão acontece após pagamento confirmado
