# Decisões

> Registro de decisões de produto, design e técnica: o que foi decidido, quando e por quê.
> Uma decisão não é apagada: se mudar, a nova cita a antiga ("substitui DEC-NNN") e a antiga fica marcada como
> substituída. Decisões em aberto ficam no fim, com o que depende delas.

## Tomadas

### DEC-001 — Continuar no repositório do grupo (27/10/2026)
O trabalho segue no repositório original, com branches e PR. O crédito de todos fica no histórico e no README.
Uma transferência de propriedade pode ser conversada depois.

### DEC-002 — Organizar o trabalho por área e prioridade, sem "fases" (27/10/2026)
Áreas: front, back, form (formulário e resultado), content (conteúdo e fontes), infra. Prioridade: Alta, Média, Baixa.
As áreas aparecem no nome das branches (`tipo/area-descricao`). A partir de 02/12/2026 o andamento é registrado por
spec (DEC-013), mas as áreas continuam nas tarefas e nas branches.

### DEC-003 — Direção visual: neutro com rosa de acento (28/10/2026)
Fundo claro, texto grafite e o rosa da logo só em ações e marca; poucos cards, ícones Lucide só onde ajudam.
Detalhes em [design-system.md](../design/design-system.md).

### DEC-004 — Home como portal (28/10/2026)
A home deixa de ser landing page e vira ponto de partida (atalhos, notícias, apoio); o conteúdo informativo ganha
páginas próprias. Ver [SPEC-001](../specs/001-home-portal/spec.md).

### DEC-005 — A avaliação ampliada classifica por critérios de risco elevado (28/10/2026)
A classificação usa os critérios do consenso do INCA (risco habitual ou elevado). O modelo de Gail fica para depois.
Ver [SPEC-006](../specs/006-avaliacao-ampliada/spec.md).

### DEC-006 — Público das avaliações: mulheres a partir de 18 anos (28/10/2026)
Homens são direcionados ao conteúdo sobre câncer de mama masculino, e não às avaliações.
(Estava listada como "em aberto" no CHECKLIST antigo, mas já tinha sido decidida em `docs/formulario.md`.)

### DEC-007 — Fluxo principal: verificação de sinais, sem login e sem score (29/10/2026)
Entre três opções, foi escolhida "simplificado agora, ampliado depois":
- o fluxo principal é uma **verificação educativa de sinais e encaminhamento** (5 perguntas, sem login, sem score
  nem classificação), com resultado por prioridade: alerta, próximo passo, rastreamento
  ([SPEC-003](../specs/003-verificacao-sinais/spec.md));
- a avaliação de risco detalhada vira a **avaliação ampliada**, opcional e posterior (SPEC-006);
- a tela de resultado atual (score e gráficos) será **substituída**, não só limpa;
- o botão principal do site passa a ser **"Verificar sinais"** quando o fluxo existir. Isso substitui o motivo
  registrado em 28/10 na SPEC-001 para não usar esse nome ("o site não analisa sintomas"): o fluxo novo é justamente
  uma verificação educativa de sinais, e a tela inicial deixa claro que não há diagnóstico.

Motivo: menor risco clínico (sem classificação que exigiria revisão médica), fluxo rápido e alinhado à home nova.

### DEC-008 — Exceção para fotos alternando no fundo da abertura (29/10/2026)
Fotos decorativas podem se alternar sozinhas, desde que o texto fique fixo, haja botão de pausar, a troca pare com
mouse ou foco e não haja movimento com `prefers-reduced-motion` (WCAG 2.2.2). Os demais carrosséis continuam manuais.

### DEC-009 — O VLibras não é alterado (outubro de 2026)
Decisão do Caio, registrada antes de 29/10/2026 (data exata não anotada). O item de carregar o VLibras só quando
ativado foi suspenso. Os demais recursos de acessibilidade só mudam quando estritamente necessário.

### DEC-010 — Localizador em duas etapas (29/10/2026)
Primeiro, só orientação por UF (UBS, Disque Saúde 136), sem listar serviços. Depois, lista por município a partir de
base oficial verificada, com fonte e data. Ver [SPEC-004](../specs/004-localizador/spec.md).

### DEC-011 — Notícias com curadoria manual (outubro de 2026, no redesenho do front)
Só fontes oficiais, com data, resumo e link conferidos; a seção some se a mais recente tiver mais de 12 meses.
A coleta automática fica para a [SPEC-009](../specs/009-noticias-automaticas/spec.md), sempre com aprovação.

### DEC-012 — Reorganizar a documentação em Spec Driven Development (02/12/2026)
Documentação dividida em constituição, visão, roadmap, decisões e specs (spec, plano e tarefas). O CHECKLIST.md e o
PLANEJAMENTO.md foram substituídos; os IDs antigos (FR, BK, FM, CT, IN) foram trocados por SPEC, RF, RNF, CA, T, MNT
e DEC. Correspondência em [historico/ids-antigos.md](../historico/ids-antigos.md).

### DEC-013 — Andamento registrado por spec e tarefa (02/12/2026)
O andamento passa a ficar no `tasks.md` de cada spec e no [roadmap](roadmap.md), e não numa lista única por área.
Trabalho que não pertence a uma funcionalidade fica na lista de manutenção (MNT) do roadmap.

## Em aberto

### DEC-014 — Verificação de sinais: resultado calculado no navegador?
**Proposta** no [plano da SPEC-003](../specs/003-verificacao-sinais/plan.md): o resultado é montado no navegador e
nenhuma resposta é enviada ao servidor nem salva. Alternativa: endpoint público com rate limit.
Bloqueia: SPEC-003/T-07.

### DEC-015 — Verificação de sinais: perguntar o município só quando o localizador existir?
**Proposta** no plano da SPEC-003: P3 (município) só entra junto com a SPEC-004, porque antes disso a resposta não
teria uso (minimização, Constituição §2.1). UF continua, porque já orienta o contato regional.
Bloqueia: SPEC-003/T-03.

### DEC-016 — Quem revisa o conteúdo médico?
Ter um profissional de saúde como revisor, citado no site, dá muita credibilidade. Bloqueia a publicação da SPEC-006
e é recomendável antes de publicar a SPEC-003.

### DEC-017 — Gail no navegador ou no servidor?
Navegador: privacidade total e funciona sem rede. Servidor: código protegido e versão central. Só importa para a
SPEC-006 (v3).

### DEC-018 — Manter o Supabase Auth?
O login passou a ser opcional. Manter, simplificar ou adiar até a [SPEC-008](../specs/008-conta-opcional/spec.md).

### DEC-019 — Continuar com Vite + SSG ou migrar para Next/Astro?
Depende do volume de conteúdo da [SPEC-005](../specs/005-conteudo-e-fontes/spec.md) e da necessidade de SEO.

### DEC-020 — Como aprovar notícias coletadas automaticamente?
Painel simples, campo no banco ou aprovação automática só para o INCA. Só importa para a SPEC-009.
