# CLAUDE.md

Guia para o Claude (e para quem mais trabalhar no código) sobre o RiskCare.

## O que é

Site em português (pt-BR) sobre câncer de mama: uma verificação **educativa** de sinais com orientação de próximo
passo (fluxo principal, sem login), conteúdo informativo e, depois, uma avaliação ampliada de risco. Começou como
trabalho de IHC na faculdade e hoje é um projeto de portfólio que deve funcionar como produto real.

A documentação segue **Spec Driven Development**. Comece por [docs/README.md](docs/README.md): ali estão a
constituição, a visão, o roadmap, as decisões e as specs, além do significado de cada ID.

Produção: https://riskcare-psi.vercel.app/

## Stack

- **Front:** React 18 + Vite 5, JavaScript (sem TypeScript), CSS puro com tokens `--rc-*`
  ([src/styles/base.css](src/styles/base.css)), Recharts, Lenis, ícones Lucide (`react-icons/lu`). O GSAP segue instalado,
  mas sem uso desde a remoção do card antigo da home.
- **Back:** Express 5 em [server/](server/). Na Vercel, roda como função única em
  [api/index.js](api/index.js); `vercel.json` reescreve `/api/*` para ela.
- **Dados:** Supabase (Auth + Postgres), Prisma 7 (`prisma.config.ts`, adapter `pg`),
  com RLS nas migrations.

## Comandos

```bash
npm run dev:full     # front (5173) + back (3001); o Vite faz proxy de /api para 3001
npm run lint         # ESLint em src/ e server/
npm run build        # prisma generate + vite build
npm run db:migrate   # nova migration (precisa de DATABASE_URL/DIRECT_URL)
npm run db:seed      # popula o catálogo de datasets e a versão do modelo
```

Ainda não existe suíte de testes; o Vitest entra com a SPEC-003/T-07. Lógica com regra de saúde (motor de risco,
orientações) precisa de testes.

## Fluxo de trabalho

O andamento está no [roadmap](docs/produto/roadmap.md) e no `tasks.md` de cada spec em [docs/specs/](docs/specs/).
O ciclo completo (spec → plano → tarefas → implementação → verificação) está em [docs/README.md](docs/README.md).

1. **Spec antes do código.** Funcionalidade nova só é implementada a partir de uma spec **Aprovada**, com plano e
   tarefas. Se o código precisa fazer algo que a spec não diz, atualize a spec no mesmo PR. Trabalho que não é
   funcionalidade (refatoração, infra, textos legais) está na lista MNT do roadmap.
2. Toda mudança de código sai de uma branch criada a partir da `develop`, no formato `tipo/area-descricao`
   (ex.: `feat/form-sinais-etapas`, `fix/back-risk-sources`). Tipos: `feat`, `fix`, `docs`, `refactor`, `chore`,
   `ci`, `test`. Áreas: `front`, `back`, `form`, `content`, `infra`. Nunca commitar código direto na `develop` ou na `main`.
3. Commits pequenos, em português, no formato `tipo: descrição`.
4. Abrir PR para a `develop` citando a spec e as tarefas (ex.: "SPEC-003: T-03 e T-04") e os critérios de aceite
   verificados. O CI ([.github/workflows/ci.yml](.github/workflows/ci.yml)) roda `npm ci`, `lint` e `build`
   e precisa passar. Merge por **squash**.
5. Marcar a tarefa no `tasks.md` (ou o item MNT) e atualizar o roadmap **no mesmo PR** que entrega.
6. A `main` só recebe a `develop` quando estiver estável, e só quando o dono do projeto pedir.

Antes de abrir o PR, rode localmente o que o CI roda. O build precisa de variáveis falsas para o `prisma generate`:

```bash
npm run lint
DATABASE_URL=postgresql://u:p@localhost:5432/db DIRECT_URL=postgresql://u:p@localhost:5432/db npm run build
```

## Mapa do código

- [src/App.jsx](src/App.jsx): roteador **escrito à mão** (pathname + `if/else`), com guarda
  de rotas protegidas e controle de scroll e foco. Para criar uma rota, adicione o `else if`
  e, se for o caso, inclua o caminho em `PROTECTED_ROUTES`/`AUTH_ROUTES`.
- [src/contexts/AuthContext.jsx](src/contexts/AuthContext.jsx): sessão e última avaliação.
- [src/lib/authApi.js](src/lib/authApi.js) e [src/lib/riskAssessmentApi.js](src/lib/riskAssessmentApi.js):
  chamadas ao back. Toda chamada mutável manda o token CSRF.
- [src/pages/AssessmentFormPage.jsx](src/pages/AssessmentFormPage.jsx): questionário em etapas.
- [src/pages/ResultsPage.jsx](src/pages/ResultsPage.jsx): resultado (arquivo grande; separe em componentes ao mexer).
- [src/pages/HomePage.jsx](src/pages/HomePage.jsx) + [src/components/home/HomeBlocks.jsx](src/components/home/HomeBlocks.jsx):
  home em duas versões, portal público (visitante) e painel (logada). Ver [SPEC-001](docs/specs/001-home-portal/spec.md).
- Páginas de conteúdo: `/sinais-de-alerta`, `/mamografia`, `/onde-buscar-ajuda`, `/perguntas-frequentes`
  ([src/pages/](src/pages/)), todas sobre o layout comum [src/components/ContentPage.jsx](src/components/ContentPage.jsx).
- [src/content/health.js](src/content/health.js): **textos de saúde e fontes verificadas** (sinais, regras de mamografia,
  contatos, perguntas frequentes, "Você sabia?", números do INCA). Todo dado novo entra aqui com fonte.
- [src/content/news.js](src/content/news.js): notícias oficiais com curadoria manual (somem se a mais recente tiver mais
  de 12 meses).
- [src/components/RiskCareLogo.jsx](src/components/RiskCareLogo.jsx): logo em SVG com o laço animado; tela de carregamento em
  [src/components/RouteLoadingPage.jsx](src/components/RouteLoadingPage.jsx). Ver [SPEC-002](docs/specs/002-logo-e-abertura/spec.md).

Documentação de apoio:

- [docs/design/design-system.md](docs/design/design-system.md): cores, tipografia, o que evitar, imagens e créditos.
- [docs/specs/](docs/specs/): uma pasta por funcionalidade. As principais agora:
  [SPEC-003 Verificação de sinais](docs/specs/003-verificacao-sinais/spec.md) (fluxo principal, em implementação) e
  [SPEC-006 Avaliação ampliada](docs/specs/006-avaliacao-ampliada/spec.md) (fontes, etapas e perguntas v1, v2 e v3).
- [docs/specs/001-home-portal/referencia-stitch/](docs/specs/001-home-portal/referencia-stitch/): referência da home
  exportada do Stitch (só estrutura; não copiar conteúdo fictício).
- [src/pages/SignsCheckPage.jsx](src/pages/SignsCheckPage.jsx) + [src/components/signs-check/](src/components/signs-check/):
  verificação de sinais (`/verificar-sinais`).
- [server/lib/riskAssessment/](server/lib/riskAssessment/): motor de risco.
  `fieldMapping` → `normalize` → `weights` → `score` → `classification`; versão em `version.js`.
- [server/middleware/](server/middleware/): CSRF, rate limit, exigência de sessão.
- [prisma/schema.prisma](prisma/schema.prisma): Profile, QuestionnaireResponse, RiskAssessment,
  AssessmentFactorDetail, ConsentRecord, AuthEvent, DatasetReference, RiskModelVersion.

## Regras de conteúdo (saúde)

Este é um site de saúde, então estas regras valem mais do que qualquer preferência visual. Resumo da
[constituição](docs/constituicao.md), que prevalece em caso de conflito:

1. **Nunca invente números.** Toda estatística exibida precisa de fonte (nome, link e ano)
   registrada no código e visível para o usuário. Se não houver fonte, não exiba o número.
2. **Não use linguagem de diagnóstico.** O resultado é uma estimativa educativa e não
   substitui consulta médica.
3. **Sinais de alerta** (nódulo, secreção, retração, alteração na pele) não são fatores de
   risco. Eles geram orientação de procurar atendimento e não somam pontos no score.
4. Use as fontes oficiais: INCA, Ministério da Saúde, OMS/OPAS e NCI/SEER. Ao citar
   uma diretriz, informe a data e prefira a versão vigente.
5. Siga a minimização de dados (LGPD): não colete o que nenhuma saída usa.
6. Rastreamento não é risco: mamografia atrasada gera orientação, não pontos.

## Convenções

- Todo texto da interface fica em pt-BR. Escreva acentos direto em UTF-8, sem escapes `á`
  (o código antigo tem esses escapes; troque quando passar por eles).
- Módulos ESM (`import`/`export`) em todo o projeto.
- Um arquivo CSS por área em `src/styles/`, importado em `global.css`. Use os tokens `--rc-*`
  e evite cores soltas.
- **Visual:** siga [docs/design/design-system.md](docs/design/design-system.md) (neutro com rosa de acento,
  poucos cards, ícones Lucide só onde ajudam, sem efeitos decorativos). A logo do RiskCare aparece em todas as telas.
- Acessibilidade é requisito: foco visível, `aria-*` corretos, `prefers-reduced-motion`
  respeitado, VLibras e os controles de zoom continuam funcionando.
- **Não mexer no VLibras** (widget, CSS e preload no `index.html`). Nos recursos de acessibilidade
  (zoom, alto contraste, teclado) só alterar o estritamente necessário, como limpar CSS de componente removido.
- Qualquer mudança nos pesos ou na lógica do motor exige aumentar `RISK_MODEL_VERSION`.
- Os payloads usam os rótulos das opções como valor, e `normalize.js` compara texto
  (`includes`, `startsWith`). Mudar um rótulo no front pode mudar o score sem nenhum aviso.
  Confira os dois lados. Formulários novos (SPEC-003 em diante) usam códigos estáveis.

## Ambiente

Copie `.env.example` (front) e `server/.env.example` (back). Sem `SUPABASE_URL` e
`SUPABASE_PUBLISHABLE_KEY`, o back sobe, mas login e cadastro não funcionam.

**Abertura do site:** a tela de carregamento com a logo e o nome RiskCare aparece na primeira visita da sessão
([src/App.jsx](src/App.jsx)). **Temporário:** em desenvolvimento ela aparece sempre, com tempo mínimo de 3,5 s
(`INTRO_MIN_MS`), para visualizar a animação; remover o tempo mínimo quando não for mais útil (MNT-05).
