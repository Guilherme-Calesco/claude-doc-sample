# Feature: Nota Fiscal (Contrato Genérico)

## Objetivo

Definir o ciclo de vida de uma [NotaFiscal](../objetos/nota-fiscal.md) e o contrato genérico que todo provider de NFe implementa. Adaptadores específicos ficam em arquivos separados.

## Atores

- [Executar Venda](executar-venda.md) (dispara emissão após pagamento confirmado)
- Provider de NFe (sistema externo)
- Webhook do provider (atualiza status)
- Admin (pode reemitir/cancelar manualmente)

## Pré-condições

- Venda em `status=paga`.
- Cliente da venda tem `endereco` completo.
- Todos os produtos têm `ncm`.
- Tenant tem provider de NFe configurado.

## Fluxo principal

```
1. Caso de uso resolve adaptador via NotaFiscalProviderFactory
2. Monta payload a partir de Venda + Cliente + ItemVenda[]
3. Chama INotaFiscalProvider.emitir(req)
4. Persiste NotaFiscal status=processando + id_externo
5. Provider processa assincronamente (envia para SEFAZ)
6. Provider envia webhook → POST /api/v1/webhooks/<provider-nf>
7. Adaptador valida e normaliza para EventoNF
8. Sistema atualiza NotaFiscal.status (emitida | rejeitada)
9. Se emitida: armazena numero, serie, chave_acesso, pdf_url, xml_url
```

## Ciclo de vida

```
       emitir()
          │
          ▼
     processando ───► emitida ───► cancelada
          │
          └─────────► rejeitada
                          │
                          └─► reemitir (novo registro NotaFiscal)
```

## Regras de negócio

- Status só muda por webhook validado ou consulta explícita (`consultar`).
- Uma venda só tem **uma** NF vigente (não cancelada).
- **Cancelar NF emitida** só é possível dentro da janela legal (24h para NFe; varia por modelo).
- **Reemitir** = cancelar (se possível) + emitir nova. O histórico de NFs canceladas/rejeitadas é mantido para auditoria.
- Falha de emissão **não** afeta o status da venda — venda permanece `paga`.
- Endereço do cliente, NCM dos produtos e CNPJ do tenant são **obrigatórios** — validação no caso de uso, **antes** de chamar o provider, para falhar rápido com mensagem clara.

## Seleção de provider (factory)

`NotaFiscalProviderFactory.get(tenant)` resolve via `tenant.configuracoes.nf_provider`.

Adicionar um provider novo = criar adaptador + registrar na factory + adicionar à lista em [../05-contratos.md](../05-contratos.md#inotafiscalprovider). **Nenhum caso de uso muda.**

## Objetos envolvidos

- [NotaFiscal](../objetos/nota-fiscal.md)
- [Venda](../objetos/venda.md), [ItemVenda](../objetos/item-venda.md), [Cliente](../objetos/cliente.md), [Produto](../objetos/produto.md), [Tenant](../objetos/tenant.md)

## Contratos consumidos

- [`INotaFiscalProvider`](../05-contratos.md#inotafiscalprovider)
- [`IVendaRepository`](../05-contratos.md#ivendarepository) (leitura dos dados da venda)

## Implementações conhecidas

- [NFe.io](nota-fiscal-nfeio.md)

## Endpoints relacionados

- `POST /api/v1/vendas/:id/nota-fiscal` — solicitar emissão manualmente (admin)
- `POST /api/v1/vendas/:id/nota-fiscal/reemitir`
- `POST /api/v1/vendas/:id/nota-fiscal/cancelar`
- `GET /api/v1/vendas/:id/nota-fiscal` — status + links de PDF/XML
- `POST /api/v1/webhooks/<provider-nf>` — webhook do adaptador

Padrões gerais: [../03-apis.md](../03-apis.md).

## Telas relacionadas

- Bloco de NFe na tela de detalhe da venda: status, botões emitir/reemitir/cancelar, links para DANFE e XML — ver [../04-frontend.md](../04-frontend.md).
