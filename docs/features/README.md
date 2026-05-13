# Features

Cada arquivo descreve uma feature (caso de uso) seguindo o template fixo descrito em [../README.md](../README.md). Adicionar uma feature nova = criar um arquivo aqui (e, se for um novo adaptador, registrá-lo em [../05-contratos.md](../05-contratos.md)).

## Features de negócio

| Arquivo | Foco |
|---------|------|
| [auth-multi-tenant.md](auth-multi-tenant.md) | Login, JWT, isolamento por tenant, papéis |
| [cadastro-clientes.md](cadastro-clientes.md) | CRUD de clientes |
| [cadastro-produtos.md](cadastro-produtos.md) | CRUD de produtos |
| [executar-venda.md](executar-venda.md) | Fluxo de venda ponta-a-ponta (orquestrador) |
| [relatorios.md](relatorios.md) | Vendas por período, vendedor, produto |

## Features de integração (contrato genérico + adaptadores)

| Área | Contrato genérico | Adaptadores |
|------|-------------------|-------------|
| Pagamento | [pagamento.md](pagamento.md) | [pagamento-pix.md](pagamento-pix.md), [pagamento-stripe.md](pagamento-stripe.md) |
| Nota Fiscal | [nota-fiscal.md](nota-fiscal.md) | [nota-fiscal-nfeio.md](nota-fiscal-nfeio.md) |
| E-mail | [email.md](email.md) | [email-resend.md](email-resend.md) |

> Para adicionar um novo provider: criar `<area>-<provider>.md` seguindo o template de adaptador, sem editar o contrato genérico (apenas adicionar à lista de implementações em [../05-contratos.md](../05-contratos.md)).
