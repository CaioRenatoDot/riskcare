# Diagnóstico inicial (outubro de 2026)

> Retrato do projeto quando ele foi retomado como portfólio, copiado sem alterações da seção 1 do antigo
> `PLANEJAMENTO.md` (revisão de 27/10/2026). **Não é atualizado.** O que já foi resolvido e onde está o que falta:

| Problema | Situação em 02/12/2026 |
|----------|------------------------|
| C1 Gráficos com dados inventados no resultado | Aberto: MNT-18 |
| C2 `sourcesUsed` fixo | Aberto: MNT-23 |
| C3 Sintomas entram no score | Aberto: resolvido no fluxo novo (SPEC-003 não tem score); no motor v1, SPEC-006 |
| C4 Mamografia atrasada soma risco | Aberto: idem C3 |
| C5 Notas internas na "Matriz de comparativos" | Aberto: MNT-19 |
| C6 Card falso "32%" na home | Resolvido (antigo FR-01, PR #18) |
| C7 Indicadores sem fonte | Resolvido (antigo FR-02, PR #18; números com fonte na SPEC-001) |
| C8 Datasets da UCI não servem para pontuar | Aberto: MNT-17 |
| C9 Textos acadêmicos | Parcial: rodapé e "Sobre" resolvidos (antigo FR-03); termos, privacidade e README em MNT-09 e MNT-10 |

---

## 1. Diagnóstico atual

### 1.1 O que já está bom

- Back-end bem protegido: sessão HttpOnly, CSRF, rate limit, Helmet e RLS no Postgres.
- Modelo versionado (`RiskModelVersion`), auditoria e consentimento já modelados.
- Base de acessibilidade: skip link, foco visível, zoom de texto, VLibras e reduced motion.
- O motor de risco é explicável: mostra a contribuição de cada fator.

### 1.2 Problemas de credibilidade (prioridade máxima)

| # | Problema | Onde |
|---|----------|------|
| C1 | Gráficos de "distribuição populacional", "média" por fator e "projeção com/sem prevenção" usam **números fixos inventados** | `ResultsPage.jsx` (dados `fallback*` e `populationLegendBase`) |
| C2 | `sourcesUsed: ['INCA', 'SEER']` vem fixo, mas os pesos foram definidos à mão | `server/lib/riskAssessment/score.js` |
| C3 | **Sintomas** entram no score. Uma pessoa jovem com nódulo pode receber "risco baixo" | `normalize.js` → `normalizeSymptoms` |
| C4 | **Mamografia atrasada** soma risco, mas não altera o risco biológico; é questão de rastreamento | `normalize.js` → `normalizeMammogram` |
| C5 | A "Matriz de comparativos" mostra notas internas de desenvolvimento para o usuário ("Card de faixa etária…", "MVP") | `ResultsPage.jsx` → `comparisonMatrixSections` |
| C6 | O hero da home mostra "SUA ESTIMATIVA DE RISCO: 32% — Risco moderado" antes de a pessoa responder qualquer coisa | `ConscientizacaoPrevencaoSection.jsx` |
| C7 | Indicadores sem fonte e desatualizados: "+50k casos/ano" (o INCA estima cerca de 73 mil), "12 fatores" (o form tem 18 campos), "100% gratuito" como métrica | `Indicadores.jsx` |
| C8 | Datasets da UCI em `data/` descrevem características de **tumores e exames**, não risco populacional, e não servem para pontuar um questionário | `data/datasets/raw/` |
| C9 | Textos acadêmicos: "Projeto acadêmico de IHC", "Desenvolvido por Estudantes", termos e privacidade falando em "fins acadêmicos" | `Footer.jsx`, `Cover.jsx`, `TermsPage.jsx`, `PrivacyPage.jsx` |

### 1.3 Avaliação do front-end

**Resumo:** visualmente o site é uma landing page de uma única tela, com tom rosa e sem
conteúdo por trás. Não há para onde navegar, não há o que ler e não há fontes. Por isso a
sensação de "cru".

**Arquitetura de informação**
- A navbar tem só dois links ("Como funciona", que volta para a própria home, e "Sobre o
  projeto", que é a capa do trabalho). Não existem páginas de conteúdo.
- O CTA "Começar avaliação" leva ao **login**, uma barreira enorme para quem só quer testar
  (inclusive recrutadores).
- Não há rodapé útil: faltam mapa do site, fontes, contato e "onde buscar ajuda".

**Home**
- O hero tem um card de resultado falso (C6). Ele é bonito, mas passa a impressão errada.
- Os 3 `FeatureCard`s são genéricos ("Análise rápida", "Questionário detalhado",
  "Estatísticas de risco") e repetem o "Como funciona".
- Não há imagens, ilustrações nem prova social. O texto é todo em blocos curtos e iguais.
- O banner "não realiza diagnóstico" está correto, mas fica isolado no fim da página.

**Identidade visual**
- A paleta é praticamente monocromática (rosa sobre branco). Falta uma cor de apoio para
  passar confiança (por exemplo, um azul-petróleo ou vinho escuro) e cores semânticas
  consistentes.
- A tipografia (Plus Jakarta Sans) é boa, mas não existe escala definida. Cada CSS define
  os próprios tamanhos.
- Não há modo escuro.
- Os ícones são SVGs inline copiados em vários arquivos, apesar de `react-icons` estar instalado.

**Resultado**
- `ResultsPage.jsx` (mais de 1.100 linhas) e `results.css` (980 linhas) concentram tudo.
  São muitos gráficos e nenhum plano de ação claro.
- Não há exportação em PDF nem opção de imprimir.

**Código do front**
- Roteador feito à mão em `App.jsx`, sem lazy loading. Todas as páginas entram no bundle inicial.
- São 22 arquivos CSS globais sem escopo. `assessment-form.css`, `accessibility.css` e
  `results.css` passam de 700 linhas cada.
- Strings com escapes (`'Análise rápida'`) atrapalham a leitura e a edição.
- `index.html` não tem `meta description`, Open Graph nem `theme-color`, e o script do
  VLibras é carregado por `preload` em todas as páginas.
- O SPA é renderizado só no cliente, o que é ruim para o SEO de páginas de conteúdo.

### 1.4 Outros problemas técnicos

- Não há testes.
- `normalize.js` compara rótulos de texto (`includes('sei')`, `startsWith('n')`), o que é frágil.
- O campo "Nome completo" no questionário não é usado no cálculo (vai contra a minimização da LGPD).
- A API só expõe `/latest`, embora o banco guarde o histórico completo.
- O `package.json` ainda se chama `ihc-trabalho-marcos-up1`.
