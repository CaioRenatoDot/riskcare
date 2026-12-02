# Correspondência dos IDs antigos

> Até 02/12/2026 o andamento ficava no `CHECKLIST.md`, com IDs por área: **FR** Front, **BK** Back, **FM** Formulário
> e resultado, **CT** Conteúdo e fontes, **IN** Infra e qualidade. Com a adoção do SDD (DEC-012), cada item foi para
> uma spec (SPEC-NNN/T-NN), para a lista de manutenção (MNT-NN) do [roadmap](../produto/roadmap.md) ou para uma
> decisão (DEC-NNN). Use esta tabela para entender commits, PRs e comentários antigos.
>
> O "FR" antigo era **Front**, não "requisito funcional". No SDD, requisito funcional é **RF**.

| Antigo | Situação | Agora |
|--------|----------|-------|
| FR-01 Card "32%" no hero | Feito (PR #18) | — |
| FR-02 Indicadores sem fonte | Feito (PR #18) | — |
| FR-03 Tom acadêmico no rodapé e no "Sobre" | Feito (PR #18) | — |
| FR-04 Título, meta description e Open Graph | Feito (PR #18) | — |
| FR-10 Direção visual | Feito | DEC-003 |
| FR-11 Tokens e modo escuro | Feito (PR #19) | [design-system.md](../design/design-system.md) |
| FR-12 Componentes base | Aberto | MNT-06 |
| FR-13 Ícones e ilustrações | Aberto | MNT-07 |
| FR-14 Navegação nova | Feito (PR #19) | SPEC-001 |
| FR-15 Início redesenhado | Feito (PR #19) | SPEC-001 |
| FR-16 Rodapé completo | Feito (PR #19) | SPEC-001 |
| FR-17 Home como portal | Feito (PR #19) | SPEC-001 |
| FR-18 Logo animada | Feito (PR #19) | SPEC-002 |
| FR-19 Logo em SVG | Feito (PR #19) | SPEC-002 |
| FR-20 React Router | Aberto | MNT-01 |
| FR-21 Escapes por UTF-8 | Aberto | MNT-02 |
| FR-22 Quebrar arquivos grandes | Aberto | MNT-03 |
| FR-23 SEO completo | Aberto | MNT-04 |
| FR-24 VLibras sob demanda | Suspenso | DEC-009 |
| FR-25 Logo SVG nas demais telas | Aberto | MNT-08 |
| FR-26 "Você sabia?" em carrossel manual | Feito (PR #19) | SPEC-001 |
| FR-27 Tela de carregamento com a logo | Feito (PR #19) | SPEC-002 |
| FR-28 Remover tempo mínimo da abertura | Aberto | MNT-05 |
| FR-29 Botão "Verificar sinais" | Aberto | SPEC-003/T-09 |
| FR-30 Fotos alternando na abertura | Feito (PR #19) | SPEC-001, DEC-008 |
| FR-31 Nome RiskCare surgindo na abertura | Feito (PR #19) | SPEC-002 |
| FR-32 Logo do cabeçalho em loop lento | Feito (PR #19) | SPEC-002 |
| BK-01 `sourcesUsed` fixo | Aberto | MNT-23 |
| BK-02 Parar de pontuar sintomas e mamografia | Aberto | SPEC-006/T-09 |
| BK-03 Modelo de Gail | Aberto | SPEC-006/T-19 |
| BK-04 Índice de hábitos de proteção | Aberto | SPEC-006/T-10 |
| BK-05 Subir `RISK_MODEL_VERSION` | Aberto | SPEC-006/T-11 e Constituição §5.4 |
| BK-06 Endpoint sem login | Aberto | SPEC-006/T-08 |
| BK-07 Histórico de avaliações | Aberto | SPEC-008 |
| BK-08 Exportar e excluir dados | Aberto | SPEC-008 |
| BK-09 Validação com zod | Aberto | SPEC-006/T-07 |
| BK-10 `fullName` opcional | Aberto | SPEC-006/T-06 |
| BK-11 Migrations do Gail | Aberto | SPEC-006/T-20 |
| BK-12 Destino de `data/datasets/` | Aberto | MNT-17 |
| BK-13 Notícias automáticas | Aberto | SPEC-009 |
| BK-14 Fluxo público do formulário simplificado | Aberto | SPEC-003 (DEC-014, T-07) |
| FM-01 Dados fixos no resultado | Aberto | MNT-18 |
| FM-02 Matriz de comparativos | Aberto | MNT-19 |
| FM-03 Modo demonstrativo | Aberto | MNT-20 |
| FM-04 Aviso de atendimento com sinal | Aberto | MNT-21 |
| FM-05 Remover "Nome completo" | Aberto | MNT-22 |
| FM-10 Perguntas do Gail | Aberto | SPEC-006/T-18 |
| FM-11 Separar sintomas de fatores de risco | Aberto | SPEC-006/T-03 |
| FM-12 Códigos estáveis | Aberto | SPEC-006/T-04 (na SPEC-003 já nasce com códigos) |
| FM-13 "Por que perguntamos?", salvar progresso | Aberto | SPEC-006/T-05 |
| FM-14 Planejar o formulário | Feito | SPEC-006/T-01 |
| FM-15 Pendências do formulário | Aberto | SPEC-006/T-02 |
| FM-20 Novo layout do resultado | Aberto | SPEC-006/T-12 |
| FM-21 Gráfico contra a média da idade | Aberto | SPEC-006/T-21 |
| FM-22 Plano de ação | Aberto | SPEC-006/T-13 |
| FM-23 Perguntas para a consulta | Aberto | SPEC-006/T-14 |
| FM-30 PDF | Aberto | SPEC-006/T-15 |
| FM-31 Impressão | Aberto | SPEC-006/T-16 |
| FM-40 Formulário simplificado | Em andamento | SPEC-003/T-01 a T-06 |
| FM-41 Resultado por prioridade | Aberto | SPEC-003/T-07 e T-08 |
| FM-42 Convite para a avaliação ampliada | Aberto | SPEC-006/T-17 |
| CT-01 Registro central de fontes | Aberto | SPEC-005 |
| CT-02 Componente de citação | Aberto | SPEC-005 (e MNT-06) |
| CT-03 "Última revisão em" | Aberto | SPEC-005 |
| CT-10 Hub `/aprenda` | Aberto | SPEC-005 |
| CT-11 `/metodologia` e `/fontes` | Aberto | SPEC-005 |
| CT-12 `/onde-buscar-ajuda` completa | Parcial (falta ONGs) | SPEC-005 |
| CT-13 Seus direitos | Aberto | SPEC-005 |
| CT-14 FAQ e glossário | FAQ feito (CT-18); glossário aberto | SPEC-005 |
| CT-15 `/sinais-de-alerta` | Feito (PR #19) | SPEC-001 |
| CT-16 `/mamografia` | Feito (PR #19) | SPEC-001 |
| CT-17 `/onde-buscar-ajuda` | Feito (PR #19) | SPEC-001 |
| CT-18 `/perguntas-frequentes` | Feito (PR #19) | SPEC-001 |
| CT-20 `/numeros` | Aberto | SPEC-007 |
| CT-21 Notícias na home | Feito (PR #19) | SPEC-001, DEC-011 |
| CT-22 `/noticias` | Feito (PR #19) | SPEC-001 |
| CT-23 "O que é câncer de mama?" | Aberto | SPEC-005 |
| CT-24 Localizador, etapa 1 | Aberto | SPEC-004 |
| CT-25 Localizador, etapa 2 | Aberto | SPEC-004 |
| CT-30 Levantar fontes | Aberto | SPEC-005 |
| IN-01 Termos e privacidade | Aberto | MNT-09 |
| IN-02 README e nome do pacote | Aberto | MNT-10 |
| IN-03 Vitest | Aberto | MNT-11 (Vitest entra na SPEC-003/T-07) |
| IN-04 Testes de API | Aberto | MNT-12 |
| IN-05 Supabase de desenvolvimento | Aberto | MNT-13 |
| IN-06 README como estudo de caso | Aberto | MNT-14 |
| IN-07 Proteção de branch | Aberto | MNT-15 |
| IN-08 Docker | Aberto | MNT-16 |

## Outros identificadores antigos

- **C1–C9:** problemas do diagnóstico inicial; situação em [diagnostico-2026-10.md](diagnostico-2026-10.md).
- **P0–P5** do `docs/formulario-simplificado-v2.md`: continuam iguais na [SPEC-003](../specs/003-verificacao-sinais/spec.md).
- **P0–P25** e **S1–S8** do `docs/formulario.md`: continuam iguais na [SPEC-006](../specs/006-avaliacao-ampliada/spec.md).

## Onde foram parar os documentos antigos

| Antigo | Agora |
|--------|-------|
| `PLANEJAMENTO.md` | Visão em [produto/visao.md](../produto/visao.md); diagnóstico em [diagnostico-2026-10.md](diagnostico-2026-10.md); funcionalidades nas specs; prioridades no [roadmap](../produto/roadmap.md); decisões em [decisoes.md](../produto/decisoes.md) |
| `CHECKLIST.md` | [roadmap](../produto/roadmap.md), `tasks.md` de cada spec e esta tabela |
| `docs/funcionalidades-propostas.md` | [produto/visao.md](../produto/visao.md), SPEC-003 e SPEC-004 |
| `docs/formulario-simplificado-v2.md` | [SPEC-003](../specs/003-verificacao-sinais/spec.md) |
| `docs/formulario.md` | [SPEC-006](../specs/006-avaliacao-ampliada/spec.md) |
| `docs/design/home-portal.md`, `docs/design/home/`, `docs/design/home-v2/` | [SPEC-001](../specs/001-home-portal/spec.md) e sua pasta |
| `docs/design/logo.md`, `docs/design/logo/` | [SPEC-002](../specs/002-logo-e-abertura/spec.md) e sua pasta |
