# Frontend (Padrões)

Stack agnóstica — este documento descreve **papéis** de componentes e fluxos, não bibliotecas específicas. A implementação pode ser SPA (React/Vue/Angular), SSR (Next/Nuxt) ou mobile, desde que respeite estes padrões.

## Estrutura de rotas

```
/                          → landing/login (pública)
/login                     → tela de login
/esqueci-senha             → fluxo de recuperação

/app                       → área autenticada (qualquer role)
  /app/vendas              → lista de vendas (vendedor vê só as próprias)
  /app/vendas/nova         → nova venda
  /app/vendas/:id          → detalhe da venda
  /app/clientes            → lista
  /app/clientes/:id        → detalhe/edição
  /app/produtos            → lista (admin pode editar)
  /app/relatorios          → relatórios disponíveis ao role

/admin                     → área restrita a role=admin
  /admin/usuarios          → gestão de usuários do tenant
  /admin/integracoes       → configurar gateway, NFe, e-mail
  /admin/tenant            → dados do tenant
```

Rotas `/admin/*` exigem role `admin`; demais `/app/*` exigem qualquer role autenticada. Validação **dupla** (no frontend para UX, no backend para segurança — backend sempre).

## Estado global mínimo

| Estado | Origem | Vida útil |
|--------|--------|-----------|
| `sessao` | token JWT decodificado + dados do `/auth/me` | duração do token |
| `tenant` | retornado em `/auth/me` (subset do [Tenant](objetos/tenant.md)) | mesma da sessão |
| `usuario_atual` | retornado em `/auth/me` | mesma da sessão |
| `notificacoes` | toasts/alertas locais | efêmero |

Tudo o mais é estado de servidor (use camada de cache HTTP — SWR, React Query, etc., conforme a stack escolhida).

## Padrão de telas (Lista → Detalhe → Formulário)

Toda entidade do sistema segue o mesmo padrão:

```
Lista (paginada, com filtros e busca)
  ↓ clicar item
Detalhe (leitura)
  ↓ botão "editar" / "ações"
Formulário (criar/editar/ações específicas)
```

Componentes reutilizáveis esperados:

| Componente | Papel |
|------------|-------|
| `TabelaPaginada` | Lista qualquer recurso, recebe colunas, filtros, ordenação e fonte de dados |
| `Formulario` | Campos validados; recebe schema; emite submit |
| `Modal` | Confirmações destrutivas, formulários rápidos |
| `BarraStatus` | Mostra status da venda/pagamento/NFe com mesma paleta consistente |
| `BadgeRole` | Indica admin/vendedor |
| `Notificacoes` | Toasts globais |

## Telas críticas por feature

| Feature | Telas |
|---------|-------|
| [Auth](features/auth-multi-tenant.md) | Login, esqueci senha, troca de senha, perfil |
| [Cadastro Clientes](features/cadastro-clientes.md) | Lista, detalhe, formulário |
| [Cadastro Produtos](features/cadastro-produtos.md) | Lista, detalhe, formulário (admin) |
| [Executar Venda](features/executar-venda.md) | Carrinho → seleção de pagamento → confirmação → comprovante |
| [Relatórios](features/relatorios.md) | Dashboard, relatórios filtráveis, export CSV |
| [Pagamento](features/pagamento.md) | Tela de cobrança (mostra QR Code Pix ou redireciona ao Stripe) |
| [Nota Fiscal](features/nota-fiscal.md) | Status da NFe na tela da venda; botões "emitir", "reemitir", "cancelar"; visualizar PDF |
| [Configuração de integrações](features/email.md) e similares | Tela admin de configurar provider e segredos |

## Padrões de UX que valem para tudo

- Erro de validação: exibido **no campo**, não em alerta no topo.
- Operação assíncrona (pagamento, emissão NFe): tela mostra estado intermediário (`processando…`) e atualiza via polling ou push (websocket/SSE) — webhook chega no backend.
- Botões destrutivos: confirmação modal explícita; nunca undo silencioso.
- Tabelas sempre exibem `tenant_id` implicitamente — usuário nunca o vê, nunca o digita.

## Segurança no cliente

- Token JWT em `httpOnly` cookie quando possível; senão, em memória (nunca `localStorage` se houver alternativa).
- Logout invalida token no servidor ([IAuthProvider.revogarToken](05-contratos.md#iauthprovider)) e limpa estado local.
- Nada de dados sensíveis (PAN, CVV) toca o backend do tenant — paymento via redirect/Elements do provider.
