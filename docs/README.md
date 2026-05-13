# Documentação — Sistema de Vendas Multi-tenant

Esta pasta contém a documentação completa do software de vendas. Cada arquivo tem **responsabilidade única** e referencia os demais por link, em vez de duplicar conteúdo.

## Como navegar

```
docs/
├── 00-visao-geral.md      → o que o sistema é e para quem
├── 01-arquitetura.md      → camadas, regra de dependência, multi-tenancy
├── 02-banco-de-dados.md   → estratégia de persistência
├── 03-apis.md             → padrões REST (auth, erro, paginação, webhooks)
├── 04-frontend.md         → estrutura de telas e rotas
├── 05-contratos.md        → catálogo de interfaces (ports)
├── features/              → 1 arquivo por feature
└── objetos/               → 1 arquivo por entidade do domínio
```

## Para fazer X, leia Y

| Quero... | Comece por |
|----------|-----------|
| Entender o produto | [00-visao-geral.md](00-visao-geral.md) |
| Entender o desenho técnico | [01-arquitetura.md](01-arquitetura.md) |
| Implementar uma feature de negócio | [features/](features/) → o arquivo da feature |
| Adicionar um novo gateway de pagamento | [features/pagamento.md](features/pagamento.md) + [05-contratos.md](05-contratos.md#ipagamentogateway) |
| Adicionar um novo provedor de e-mail | [features/email.md](features/email.md) + [05-contratos.md](05-contratos.md#iemailprovider) |
| Adicionar um novo provedor de NFe | [features/nota-fiscal.md](features/nota-fiscal.md) + [05-contratos.md](05-contratos.md#inotafiscalprovider) |
| Mexer no banco | [02-banco-de-dados.md](02-banco-de-dados.md) + [objetos/](objetos/) |
| Criar/alterar endpoint | [03-apis.md](03-apis.md) + a feature relacionada |
| Criar/alterar tela | [04-frontend.md](04-frontend.md) + a feature relacionada |

## Princípios da documentação (SOLID aplicado a docs)

- **SRP** — 1 arquivo, 1 assunto.
- **OCP** — novas features/adaptadores = arquivos novos; estrutura existente não muda.
- **LSP** — todos os arquivos do mesmo tipo (feature, objeto, adaptador) seguem o mesmo template.
- **ISP** — cada arquivo carrega só o necessário do seu escopo; o resto é link.
- **DIP** — documentos referenciam outros por link relativo, nunca duplicam.

## Glossário

| Termo | Significado |
|-------|-------------|
| **Tenant** | Empresa/cliente do SaaS. Raiz do isolamento de dados. |
| **Admin** | Usuário com permissão para configurar o tenant e ver tudo. |
| **Vendedor** | Usuário que executa vendas. Vê apenas o necessário para vender. |
| **Cliente** | Comprador final (do tenant). Não loga no sistema. |
| **Gateway** | Provedor externo de pagamento (Pix, Stripe, etc.). |
| **Provider** | Termo genérico para integração externa (e-mail, NFe, etc.). |
| **Port** | Interface definida pelo domínio que descreve o que ele precisa. |
| **Adaptador** | Implementação concreta de uma port para um provider específico. |
| **NFe** | Nota Fiscal Eletrônica. |
| **Multi-tenant** | Vários tenants compartilham a mesma instância do software, com dados isolados. |
