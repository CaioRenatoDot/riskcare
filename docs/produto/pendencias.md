# Pendências antes das specs

> Lista de trabalho temporária: o que precisa ser **decidido** e o que falta **ajustar na documentação** antes de
> voltar a implementar as specs. Cada item resolvido é riscado aqui e registrado no lugar definitivo (decisão em
> [decisoes.md](decisoes.md), regra na [constituição](../constituicao.md), requisito na spec). Quando a lista
> estiver vazia, este arquivo é apagado.
>
> Criado em 02/12/2026.

## Como usar durante os ajustes básicos

Antes de partir para as specs, o Caio vai fazer alguns ajustes básicos no projeto. Para a documentação não ficar
para trás:

1. Ajuste que muda comportamento do site (texto, rota, tela, regra) é anotado na seção 3 com o que mudou.
2. Ajuste que já tem item no roadmap (MNT) marca a caixa no mesmo PR.
3. Depois dos ajustes, a seção 3 é revisada: cada linha vira mudança na spec, na visão ou no design system.

## 1. Decisões a tomar

### Bloqueiam a SPEC-003 (verificação de sinais)

- [ ] **DEC-014: resultado montado no navegador?** Proposta: sim, sem enviar nem salvar respostas. Alternativa:
  endpoint público com rate limit. Bloqueia a T-07.
- [ ] **DEC-015: perguntar o município só quando o localizador existir?** Proposta: sim (sem uso antes disso,
  minimização da LGPD); UF continua. Bloqueia a T-03.
- [ ] **Regra dos 50 a 74 anos com mamografia "nunca fiz" ou "não sei".** A spec aprovada só define a mensagem para
  "há mais de 2 anos". Proposta: também sugerir conversar com uma UBS. Bloqueia a T-07.
- [ ] **Fonte para "mudança de tamanho ou formato" (P4 `shape_change`).** Não está entre os 5 sinais já verificados
  em `health.js`. Confirmar no INCA ou retirar a opção.
- [ ] **Texto da tela inicial.** A spec sugere "Esta ferramenta oferece informações educativas…" (7.2); o código usa
  "Em poucos passos, você vai responder sobre sinais…". Escolher um e alinhar o outro.
- [ ] **Aprovar o plano técnico** da SPEC-003 ([plan.md](../specs/003-verificacao-sinais/plan.md)).

### Regras novas propostas na reorganização

- [ ] **Constituição §5.5:** lógica com regra de saúde (orientações, classificação) tem teste automatizado. Antes,
  só o motor de risco exigia testes.
- [ ] **SPEC-003/RNF-04:** o fluxo precisa funcionar a partir de 360 px de largura. Antes, a spec só dizia
  "funciona em celular".

### Propósito do login e lugar da verificação de sinais no fluxo

O Caio quer explorar **para que serve o login** no RiskCare antes de decidir onde a verificação de sinais entra.
O resultado pode mudar o fluxo do site e, com isso, a DEC-007, a SPEC-003 (RF-11 e T-09) e a SPEC-008.

- [ ] **Qual a finalidade da conta?** Hoje o login só é exigido pela avaliação antiga (`/formulario` e
  `/resultados`) e alimenta o painel da home. Hipóteses a avaliar: salvar o histórico (SPEC-008), acompanhar
  lembretes de mamografia, acessar a avaliação ampliada (SPEC-006) ou não ter conta nenhuma (DEC-018).
- [ ] **Onde a verificação de sinais entra no fluxo?** A tela existe e está em produção desde a v1.1.0
  (`/verificar-sinais`), mas **nenhuma página aponta para ela**: só se chega digitando o endereço. A tela inicial
  funciona; as etapas mostram "em construção". Pontos de entrada levantados em 02/12/2026, ainda **não decididos**:
  - botão de destaque do cabeçalho, hoje "Fazer avaliação" → `/formulario` (`Navbar.jsx`);
  - botão principal da abertura da home, hoje "Fazer avaliação" (`PortalSections.jsx`);
  - botão no fim das páginas de conteúdo (`ContentPage.jsx`) e link do rodapé (`Footer.jsx`);
  - chamada no fim de `/sinais-de-alerta`;
  - painel de quem está logada (`HomeBlocks.jsx`), que hoje mostra a avaliação antiga.
- [ ] **O que acontece com a avaliação antiga** se os botões públicos passarem a levar à verificação de sinais?
  Esconder dos visitantes (fica só no painel de quem tem conta) ou manter um link discreto até a SPEC-006.
- [ ] **Esconder `/verificar-sinais` em produção** até as etapas ficarem prontas? Hoje quem tiver o link vê
  "em construção" depois de "Começar".

Até essa decisão, **não ligar a tela a nenhuma página** (a SPEC-003/T-09 fica bloqueada).

### De processo

- [ ] **Quem aprova uma spec?** A documentação diz "o dono do projeto". O repositório é do Caio Renato e o produto é
  conduzido pelo Caio Gabriel. Definir quem muda o status para "Aprovada".
- [ ] **Template de PR** (`.github/pull_request_template.md`) pedindo spec, tarefas e critérios de aceite
  verificados? Ajuda a manter o SDD sem depender de memória.
- [ ] **Política de releases.** Existem a v1.0.0 (versão acadêmica, commit `2acccce`) e a v1.1.0 (redesenho, `main`
  em 02/12/2026). Objetivo do Caio: poucas releases, só em mudanças muito grandes, pensando no TCC. Definir o
  critério de nova versão, se as notas citam specs e PRs, se o `version` do `package.json` acompanha e se a v1.1.0
  continua como está. Registrar em [decisoes.md](decisoes.md) e no CLAUDE.md.
- [ ] **Specs concluídas antes do SDD** (SPEC-001 e SPEC-002) ficam como estão, sem RF/CA numerados? Proposta: sim,
  são registro do que foi feito.

### Em aberto, sem pressa (detalhes em [decisoes.md](decisoes.md))

- [ ] DEC-016 Quem revisa o conteúdo médico (recomendado antes de publicar a SPEC-003).
- [ ] DEC-017 Gail no navegador ou no servidor (só SPEC-006).
- [ ] DEC-018 Manter o Supabase Auth (SPEC-008).
- [ ] DEC-019 Vite + SSG ou Next/Astro (SPEC-005).
- [ ] DEC-020 Como aprovar notícias automáticas (SPEC-009).

## 2. Ajustes que faltam na documentação

- [ ] **README.md da raiz** ainda é o da fase acadêmica: descreve score, "matrizes de comparativos" e "fins
  acadêmicos", e não aponta para `docs/`. É a MNT-10; no mínimo, incluir um link para [docs/README.md](../README.md).
- [ ] **Design system §5** cita a logo em PNG (`public/riskcare_logo.png`); a logo oficial agora é o SVG
  (SPEC-002). Atualizar junto com a MNT-08.
- [ ] **SPEC-005** é grande demais para uma spec só. Dividir (sugestão: registro de fontes + citação; "O que é câncer
  de mama?"; hub `/aprenda`; metodologia e fontes; direitos) antes de aprovar qualquer parte.
- [ ] **SPEC-006:** numerar RF/RNF/CA a partir das seções 4 e 5; incluir `unknown` em P25; revisar o plano, escrito
  antes da decisão de 29/10.
- [ ] **SPEC-004:** confirmar a base oficial (CNES/DATASUS) e definir se a etapa 1 é seção de `/onde-buscar-ajuda`
  ou página própria.
- [ ] **CLAUDE.md, seção Stack:** revisar depois dos ajustes básicos (ex.: GSAP, se a MNT-24 for feita; Vitest,
  quando entrar).

## 3. Ajustes básicos feitos (para refletir na documentação)

| Data | O que mudou | PR | Impacto na documentação | Atualizado? |
|------|-------------|----|-------------------------|-------------|
| | | | | |
