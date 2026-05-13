# Arquitetura

## Visão em camadas

```
┌──────────────────────────────────────────────────────────────┐
│  Apresentação (Frontend + Controllers da API)                │
│  - traduz HTTP / UI ↔ casos de uso                           │
│  - detalhes em 04-frontend.md e 03-apis.md                   │
└──────────────────────────┬───────────────────────────────────┘
                           │ chama
┌──────────────────────────▼───────────────────────────────────┐
│  Aplicação (Casos de uso / Services)                         │
│  - orquestra fluxo: ex. "Executar Venda"                     │
│  - 1 caso de uso = 1 feature em features/                    │
└─────────┬──────────────────────────────────┬─────────────────┘
          │ depende de                       │ depende de
          ▼                                  ▼
┌──────────────────────┐         ┌──────────────────────────────┐
│  Domínio             │         │  Ports (interfaces)          │
│  - entidades          │   ◄────│  catálogo em 05-contratos.md │
│  - regras de negócio  │         │  ex.: IPagamentoGateway      │
│  - objetos em         │         └──────────────┬───────────────┘
│    objetos/           │                        │ implementadas por
└──────────────────────┘                         ▼
                                  ┌──────────────────────────────┐
                                  │  Infraestrutura (Adaptadores)│
                                  │  - banco, Pix, Stripe, NFe.io│
                                  │  - Resend, JWT, etc.         │
                                  │  - 1 adaptador = 1 arquivo   │
                                  │    em features/<area>-<x>.md │
                                  └──────────────────────────────┘
```

## Regra de dependência

**As setas só apontam para dentro.** O domínio **não** importa nada da infra ou da apresentação. A infra implementa as ports que o domínio declara.

Consequência prática: trocar banco, gateway ou provider de e-mail não toca em domínio nem em casos de uso.

## Onde vivem ports e adaptadores

- **Ports** (interfaces) — declaradas na borda do domínio. Catálogo único em [05-contratos.md](05-contratos.md).
- **Adaptadores** (implementações concretas) — na camada de infraestrutura. Cada adaptador é documentado em seu próprio arquivo:
  - [features/pagamento-pix.md](features/pagamento-pix.md), [features/pagamento-stripe.md](features/pagamento-stripe.md)
  - [features/nota-fiscal-nfeio.md](features/nota-fiscal-nfeio.md)
  - [features/email-resend.md](features/email-resend.md)

## Estratégia de registro de adaptadores (factory)

Para cada port, existe uma **factory** que decide qual adaptador usar com base em:

1. Configuração global do tenant (ex.: gateway preferido = "stripe").
2. Parâmetro do caso de uso (ex.: cobrança específica via Pix mesmo sendo Stripe o padrão).
3. Fallback declarado (ex.: se Stripe falhar, tentar provedor B).

Esquema conceitual (agnóstico):

```
PagamentoGatewayFactory.get(tenant, opcoes) → IPagamentoGateway
```

Adicionar um novo gateway = (a) criar o adaptador (`features/pagamento-<novo>.md`) + (b) registrá-lo na factory + (c) adicioná-lo à lista de implementações em [05-contratos.md](05-contratos.md#ipagamentogateway). **Nenhum caso de uso muda.**

## Multi-tenancy: fluxo do `tenant_id`

```
1. Cliente HTTP envia JWT com claim tenant_id + role
2. Middleware de autenticação valida o JWT e popula um "contexto da requisição"
3. Todo caso de uso recebe o contexto (tenant_id + role + user_id)
4. Repositórios SEMPRE filtram por tenant_id implicitamente
5. Domínio nunca toca em tenant_id manualmente — confia no contexto
```

Regras invioláveis:

- Toda tabela tem coluna `tenant_id NOT NULL` (ver [02-banco-de-dados.md](02-banco-de-dados.md)).
- Nenhum endpoint exige `tenant_id` em querystring/body — vem **sempre** do token.
- Logs e métricas anonimizadas por `tenant_id`, nunca por dado do tenant.

## Decisões registradas

| Decisão | Por quê |
|---------|--------|
| Multi-tenant com `tenant_id` por linha (shared schema) | Operação mais simples; pode migrar para schema-por-tenant depois sem mexer no domínio. |
| Ports/adaptadores para integrações externas | Trocar gateway/provider sem reescrever o domínio. |
| Casos de uso = features documentadas | 1:1 entre documentação e código facilita navegação por IA e por humanos. |
| Repositórios separados de queries de relatório (`IRelatorioQuery`) | Relatórios podem usar SQL otimizado / read replicas sem poluir o repositório transacional. |
