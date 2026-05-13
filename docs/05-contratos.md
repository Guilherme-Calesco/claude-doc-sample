# Catálogo de Contratos (Ports)

Este documento define **todas as interfaces** que o domínio declara. Cada implementação concreta (adaptador) vive em [features/](features/) e referencia uma destas âncoras.

> **Notação**: assinaturas estão em pseudocódigo agnóstico de stack. O importante é a forma do contrato (entradas, saídas, erros), não a sintaxe.

## Repositórios (persistência)

Todos recebem o contexto da requisição (tenant_id implícito). Nenhum método aceita `tenant_id` como parâmetro — vem do contexto.

### `IClienteRepository`
- `salvar(cliente: Cliente): Cliente`
- `buscarPorId(id: UUID): Cliente?`
- `buscarPorDocumento(cpfOuCnpj: string): Cliente?`
- `listar(filtros, paginacao): Pagina<Cliente>`
- `excluir(id: UUID): void` *(soft delete)*

Implementação: detalhes em [02-banco-de-dados.md](02-banco-de-dados.md). Tipo Cliente: [objetos/cliente.md](objetos/cliente.md).

### `IProdutoRepository`
- `salvar(produto: Produto): Produto`
- `buscarPorId(id: UUID): Produto?`
- `buscarPorCodigo(codigo: string): Produto?`
- `listar(filtros, paginacao): Pagina<Produto>`
- `ajustarEstoque(id: UUID, delta: int): Produto`
- `excluir(id: UUID): void`

Tipo Produto: [objetos/produto.md](objetos/produto.md).

### `IVendaRepository`
- `salvar(venda: Venda): Venda`
- `buscarPorId(id: UUID): Venda?`
- `listar(filtros, paginacao): Pagina<Venda>`

Tipo Venda: [objetos/venda.md](objetos/venda.md). Itens: [objetos/item-venda.md](objetos/item-venda.md).

### `IUsuarioRepository`
- `salvar(usuario: Usuario): Usuario`
- `buscarPorId(id: UUID): Usuario?`
- `buscarPorEmail(email: string): Usuario?`
- `listar(filtros, paginacao): Pagina<Usuario>`

Tipo Usuario: [objetos/usuario.md](objetos/usuario.md).

### `ITenantRepository`
- `buscarPorId(id: UUID): Tenant?`
- `buscarPorSlug(slug: string): Tenant?`
- `salvar(tenant: Tenant): Tenant`

Tipo Tenant: [objetos/tenant.md](objetos/tenant.md).

---

## `IAuthProvider`

Lida com login, geração e validação de tokens. Isolado para permitir trocar a estratégia (próprio JWT, Auth0, Cognito, etc.) sem afetar casos de uso.

- `autenticar(email, senha): TokenResponse`
- `validarToken(token: string): ContextoRequisicao`
- `renovarToken(refreshToken: string): TokenResponse`
- `revogarToken(token: string): void`

`ContextoRequisicao` contém: `tenant_id`, `user_id`, `role`.

Implementação inicial: JWT próprio. Detalhes em [features/auth-multi-tenant.md](features/auth-multi-tenant.md).

---

## `IPagamentoGateway`

Contrato genérico para qualquer gateway de pagamento. Documentação completa do ciclo de vida em [features/pagamento.md](features/pagamento.md).

- `cobrar(req: CobrancaRequest): CobrancaResponse`
- `consultarStatus(idExterno: string): StatusPagamento`
- `reembolsar(idExterno: string, valor?): ReembolsoResponse`
- `validarWebhook(payload, assinatura): EventoPagamento`

**Tipos:**
- `CobrancaRequest`: valor, descrição, metadados (venda_id, cliente_id), método (pix | cartao | etc.).
- `CobrancaResponse`: `id_externo`, `status_inicial`, dados específicos do método (ex.: QR Code para Pix, URL de checkout para Stripe).
- `StatusPagamento`: enum `pendente | autorizado | pago | falhou | estornado | cancelado`.
- `EventoPagamento`: tipo do evento + payload normalizado.

**Implementações conhecidas:**
- Pix → [features/pagamento-pix.md](features/pagamento-pix.md)
- Stripe → [features/pagamento-stripe.md](features/pagamento-stripe.md)

> Adicionar um novo gateway: criar `features/pagamento-<novo>.md` (seguindo o template de adaptador) e acrescentar a referência aqui.

Tipo Pagamento: [objetos/pagamento.md](objetos/pagamento.md).

---

## `INotaFiscalProvider`

Contrato para emissão de NFe. Documentação completa em [features/nota-fiscal.md](features/nota-fiscal.md).

- `emitir(req: EmissaoNFRequest): EmissaoNFResponse`
- `cancelar(idExterno: string, motivo: string): void`
- `consultar(idExterno: string): StatusNF`
- `validarWebhook(payload, assinatura): EventoNF`

**Tipos:**
- `EmissaoNFRequest`: dados da venda (cliente, itens, total), CFOP, natureza da operação.
- `EmissaoNFResponse`: `id_externo`, `numero`, `serie`, `chave_acesso`, `pdf_url`, `xml_url`, `status_inicial`.
- `StatusNF`: enum `processando | emitida | rejeitada | cancelada`.

**Implementações conhecidas:**
- NFe.io → [features/nota-fiscal-nfeio.md](features/nota-fiscal-nfeio.md)

Tipo NotaFiscal: [objetos/nota-fiscal.md](objetos/nota-fiscal.md).

---

## `IEmailProvider`

Contrato para envio de e-mails. Documentação completa em [features/email.md](features/email.md).

- `enviar(req: EmailRequest): EmailResponse`
- `enviarComTemplate(req: TemplateEmailRequest): EmailResponse`
- `validarWebhook(payload, assinatura): EventoEmail`

**Tipos:**
- `EmailRequest`: de, para, assunto, corpo (texto + html), anexos opcionais.
- `TemplateEmailRequest`: de, para, `template_id`, variáveis.
- `EmailResponse`: `id_externo`, `status_inicial`.
- `EventoEmail`: enum `enviado | entregue | aberto | clicado | bounced | reclamacao`.

**Implementações conhecidas:**
- Resend → [features/email-resend.md](features/email-resend.md)

Tipo LogEmail: [objetos/log-email.md](objetos/log-email.md).

---

## `IRelatorioQuery`

Consultas read-only para relatórios. Separado dos repositórios para permitir otimização (SQL custom, read replicas, materialized views) sem poluir o caminho transacional.

- `vendasPorPeriodo(inicio, fim, filtros): LinhaRelatorio[]`
- `vendasPorVendedor(periodo, filtros): LinhaRelatorio[]`
- `vendasPorProduto(periodo, filtros): LinhaRelatorio[]`
- `totalFaturado(periodo): Money`

Detalhes em [features/relatorios.md](features/relatorios.md).

---

## Regras gerais para qualquer adaptador

1. **Deve traduzir erros do provider para erros padronizados do contrato.** Nunca vazar exceção de SDK externo para o domínio.
2. **Deve ser idempotente onde o provider permitir** (ex.: chave de idempotência no Stripe).
3. **Webhooks**: o adaptador valida assinatura; o caso de uso trata o evento já normalizado.
4. **Configuração**: sempre por tenant (em casos multi-conta) ou global (uma chave para todo o SaaS) — explicitar em cada adaptador.
