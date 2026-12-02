# SPEC-003 — Tarefas

> Spec: [spec.md](spec.md) · Plano: [plan.md](plan.md).
> Marque a caixa no mesmo PR que entrega a tarefa e anote o número do PR.
> Antigos FM-40 (T-01 a T-06), FM-41 (T-07, T-08), BK-14 (DEC-014 e T-07) e FR-29 (T-09).

**Antes de começar:** aprovar o plano e decidir a DEC-014 e a DEC-015.

- [x] **T-01** `form` Rota `/verificar-sinais`, cabeçalho próprio, barra de progresso e tela "Antes de começar" com o aceite — entrega RF-01, RF-02, RF-03, CA-01, CA-02 · PR #20
- [ ] **T-02** `form` Definição das perguntas em `src/content/signsCheck.js` (códigos, rótulos, opções, textos) — base para T-03 a T-08
- [ ] **T-03** `form` Etapa "Sobre você": idade com validação, UF opcional com explicação (município conforme DEC-015) — entrega RF-05, RF-06, CA-03, CA-04 · depende de T-02
- [ ] **T-04** `form` Etapa "Sinais nas mamas": `none` exclusivo e aviso imediato acessível — entrega RF-07, RF-08, CA-05, CA-06 · depende de T-02
- [ ] **T-05** `form` Etapa "Mamografia" (P5) — entrega parte de RF-05 · depende de T-02
- [ ] **T-06** `form` Navegação: Voltar/Continuar, respostas preservadas, foco no título de cada etapa — entrega RF-04, CA-12, RNF-03
- [ ] **T-07** `infra` + `form` Vitest no projeto e no CI; `buildGuidance` e `toggleSign` com testes — entrega CA-05, CA-07 a CA-11 · depende da DEC-014 e da pendência dos 50–74 anos
- [ ] **T-08** `form` Tela de resultado com os blocos de `buildGuidance` e os conteúdos complementares — entrega RF-09, RF-10 · depende de T-07
- [ ] **T-09** `front` Botão "Verificar sinais" no cabeçalho e na home — entrega RF-11, CA-15 · depende de T-08, das fontes da seção 10 e da **decisão sobre o propósito do login e os pontos de entrada** ([pendencias.md](../../produto/pendencias.md)); o RF-11 pode mudar
- [ ] **T-10** `form` Verificação final contra todos os CA (teclado, zoom, alto contraste, 360 px, leitor de tela, aba Rede), registrada no PR — entrega CA-13, CA-14
