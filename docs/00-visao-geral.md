# Visão Geral

## Problema

Pequenos e médios negócios precisam de um sistema simples para registrar vendas, controlar o catálogo de produtos, cadastrar clientes, receber pagamentos (Pix, cartão) e emitir nota fiscal — sem complexidade de ERPs corporativos.

## Para quem

O software é **multi-tenant**: várias empresas (tenants) usam a mesma instância, com dados completamente isolados. Cada tenant tem dois perfis de usuário:

- **Admin** — configura o tenant, cadastra usuários, vê todos os relatórios, gerencia integrações.
- **Vendedor** — executa vendas, cadastra clientes/produtos, vê os próprios relatórios.

Detalhes de autenticação e permissões: ver [features/auth-multi-tenant.md](features/auth-multi-tenant.md).

## Capacidades macro

Cada item abaixo é uma feature documentada em [features/](features/).

- Cadastro de clientes (com CPF/CNPJ) — [features/cadastro-clientes.md](features/cadastro-clientes.md)
- Cadastro de produtos (com preço e estoque básico) — [features/cadastro-produtos.md](features/cadastro-produtos.md)
- Execução de vendas (carrinho → pagamento → NFe → e-mail) — [features/executar-venda.md](features/executar-venda.md)
- Relatórios (vendas por período, vendedor, produto) — [features/relatorios.md](features/relatorios.md)
- Pagamentos via múltiplos gateways (Pix, Stripe na largada) — [features/pagamento.md](features/pagamento.md)
- Emissão de Nota Fiscal Eletrônica — [features/nota-fiscal.md](features/nota-fiscal.md)
- Envio de e-mails transacionais — [features/email.md](features/email.md)

## Princípios técnicos centrais

- **Isolamento de tenant**: nenhuma consulta atravessa fronteira de tenant. Ver [01-arquitetura.md](01-arquitetura.md).
- **Camadas isoladas**: domínio não conhece banco, gateway nem framework. Ver [01-arquitetura.md](01-arquitetura.md).
- **Integrações trocáveis**: cada provider externo (pagamento, e-mail, NFe) é um adaptador que implementa uma port. Trocar é criar arquivo novo. Ver [05-contratos.md](05-contratos.md).

## Não-objetivos (o que o sistema **não** faz)

- Não é ERP: não controla folha, compras, financeiro avançado.
- Não controla estoque multi-depósito ou fracionado.
- Não faz logística/entrega.
- Não é CRM: o cadastro de cliente é o mínimo para vender e emitir NFe.
- Não suporta múltiplas moedas (BRL apenas, na largada).
