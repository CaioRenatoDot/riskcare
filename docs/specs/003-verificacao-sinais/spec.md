# SPEC-003 — Verificação de sinais

> **Status:** Em implementação (spec aprovada em 29/10/2026, DEC-007)
> **Prioridade:** Alta
> **Decisões relacionadas:** DEC-007, DEC-014 (em aberto), DEC-015 (em aberto), DEC-016 (em aberto)
> **Relacionadas:** [SPEC-004](../004-localizador/spec.md) (localizador), [SPEC-006](../006-avaliacao-ampliada/spec.md) (avaliação ampliada)
> Plano: [plan.md](plan.md) · Tarefas: [tasks.md](tasks.md)
> Última revisão: 02/12/2026 (reorganizada em SDD a partir de `docs/formulario-simplificado-v2.md`).

## 1. Problema

Quem nota uma alteração na mama, ou não sabe se está em dia com a mamografia, precisa de um próximo passo claro.
A avaliação atual exige login, tem 20 campos e devolve um score que mistura sinais, rastreamento e risco, o que pode
passar falsa tranquilidade a quem tem um sinal de alerta.

## 2. Objetivo e fora de escopo

- **Objetivo:** uma **verificação educativa de sinais e encaminhamento**, em 1 a 2 minutos, que ajuda a pessoa a
  reconhecer alterações que merecem avaliação e a encontrar o próximo passo de atendimento.
- **Não faz:** diagnóstico, cálculo de chance de ter câncer, classificação de risco ou score.
- **Fora de escopo:**
  - lista de serviços por município (SPEC-004, etapa 2);
  - fatores de risco, histórico familiar e hormonal, hábitos (SPEC-006);
  - salvar respostas, conta, PDF (SPEC-006 e SPEC-008).

## 3. Fluxo da pessoa usuária

```text
Antes de começar (aceite)
  → Etapa 1: Sobre você
  → Etapa 2: Sinais nas mamas
  → Etapa 3: Mamografia
  → Resultado e próximo passo
  → (depois) Localizador de atendimento por UF e município — SPEC-004
```

A tela inicial não conta como etapa: a barra mostra "Etapa 1 de 3" a partir de "Sobre você". Se um sinal de alerta
for marcado, o aviso aparece na hora e a pessoa ainda pode concluir o fluxo.

## 4. Perguntas

O **código do campo** é o identificador estável, compartilhado com a SPEC-006. Os números P0–P5 valem só nesta spec.

| ID | Código do campo | Etapa | Pergunta | Tipo | Opções (código) | Obrigatória | Uso |
|----|-----------------|-------|----------|------|-----------------|-------------|-----|
| P0 | `consent` | Antes de começar | "Entendo que esta ferramenta oferece orientações gerais e não substitui uma consulta com profissional de saúde." | Caixa | `accepted` | Sim | Controle do fluxo |
| P1 | `age` | Sobre você | Qual a sua idade? | Número | 18 a 100 | Sim | Orientação de rastreamento |
| P2 | `uf` | Sobre você | Em qual estado você mora? | Lista de UFs | Sigla da UF | Não | Contexto regional e localizador |
| P3 | `municipality` | Sobre você | Em qual município você mora ou busca atendimento? | Busca/lista | Município | Não | Localizador (ver DEC-015) |
| P4 | `signs` | Sinais nas mamas | Nos últimos meses, você notou alguma destas alterações? | Múltipla escolha | ver abaixo | Sim | Alerta e encaminhamento |
| P5 | `last_mammogram` | Mamografia | Quando você fez sua última mamografia? | Escolha única | `never` nunca fiz · `under_1y` há menos de 1 ano · `1_to_2y` entre 1 e 2 anos · `over_2y` há mais de 2 anos · `unknown` não sei | Sim | Orientação de rastreamento |

Opções de P4: `breast_lump` nódulo na mama · `axillary_lump` nódulo na axila ou no pescoço · `nipple_discharge` saída
espontânea de líquido pelo mamilo · `nipple_change` mamilo retraído ou alterado recentemente · `skin_change` pele
avermelhada ou com aspecto de "casca de laranja" · `shape_change` mudança de tamanho ou formato · `none` nenhuma
dessas alterações.

P5 não aumenta nem reduz risco: só orienta o rastreamento adequado à idade e lembra que sintomas devem ser avaliados
mesmo com mamografia recente.

## 5. Requisitos funcionais

| ID | Requisito |
|----|-----------|
| RF-01 | O fluxo é público: funciona sem cadastro e sem login, na rota `/verificar-sinais`. |
| RF-02 | A tela inicial explica a ferramenta (tempo, que não é diagnóstico, que dá para sair a qualquer momento) e só deixa começar com o aceite (P0). |
| RF-03 | A tela inicial oferece um atalho para "Onde buscar ajuda" para quem já notou alguma alteração, sem precisar fazer a verificação. |
| RF-04 | Uma barra de progresso indica a etapa atual ("Etapa N de 3") e a pessoa pode voltar à etapa anterior sem perder respostas. |
| RF-05 | Cada etapa só avança com as perguntas obrigatórias respondidas e válidas (idade entre 18 e 100). |
| RF-06 | UF e município são opcionais, e a tela explica que servem só para mostrar caminhos de atendimento próximos. |
| RF-07 | Em P4, `none` é exclusivo: marcá-lo desmarca as demais opções, e marcar outra opção desmarca `none`. |
| RF-08 | Qualquer opção de P4 diferente de `none` exibe na hora, na própria etapa, um aviso acolhedor e visível para procurar atendimento (texto em 7.1). |
| RF-09 | O resultado mostra blocos independentes, nesta ordem: alerta (se houver sinal) → próximo passo → orientação de rastreamento → conteúdos complementares (regras em 6). |
| RF-10 | O resultado nunca mostra número, porcentagem, score ou classificação de risco. |
| RF-11 | O botão principal do site ("Verificar sinais", no cabeçalho e na home) leva a este fluxo (DEC-007). **Em revisão:** os pontos de entrada dependem da decisão sobre o propósito do login ([pendencias.md](../../produto/pendencias.md)). Até lá, a rota existe sem link no site. |

## 6. Regras do resultado

### 6.1 Com sinal de alerta (P4 contém opção diferente de `none`)

1. Aviso para procurar uma unidade de saúde.
2. Botão principal para o localizador, se UF ou município foram informados (quando a SPEC-004 existir; antes disso,
   para "Onde buscar ajuda").
3. Alternativa: UBS mais próxima e Disque Saúde 136.
4. Lembrete de que só uma avaliação profissional pode investigar a causa da alteração.

### 6.2 Sem sinal (P4 = `none`)

1. Mensagem de que não notar sinais não substitui consultas e acompanhamento.
2. Orientação de rastreamento pela idade e por P5 (6.3).
3. Links para os conteúdos sobre sinais de alerta e mamografia.
4. Botão para o localizador (ou "Onde buscar ajuda"), caso queira conhecer os serviços da região.

### 6.3 Orientação de rastreamento (P1 e P5, sem relação com risco)

| Situação | Mensagem orientativa resumida |
|----------|-------------------------------|
| 50 a 74 anos | A recomendação prioritária de rastreamento no SUS é mamografia a cada dois anos; se P5 = `over_2y`, sugerir conversar com uma UBS (para `never` e `unknown`, ver pendências). |
| 40 a 49 anos | O exame pode ser buscado por demanda, após orientação profissional sobre riscos e benefícios. |
| Menos de 40 ou mais de 74 anos | A necessidade de rastreamento deve ser discutida com um profissional, considerando a situação individual. |
| Qualquer idade com sinal marcado | Priorizar a orientação de procurar atendimento para investigação; o status da mamografia nunca reduz o alerta. |

### 6.4 Conteúdo complementar

Links curtos, depois da orientação principal: O que é câncer de mama (SPEC-005) · Sinais de alerta · Quando fazer
mamografia · Como buscar atendimento pelo SUS · Onde buscar ajuda · Fontes e limitações da ferramenta.

## 7. Textos

### 7.1 Aviso de sinal de alerta (sugerido)

> Algumas alterações nas mamas precisam ser avaliadas por um profissional de saúde. Procure uma UBS ou outro serviço
> de saúde para receber orientação e, se necessário, encaminhamento para exames.

O aviso não usa termos como "resultado positivo", "diagnóstico" ou "você tem câncer".

### 7.2 Tela inicial (sugerido)

> Esta ferramenta oferece informações educativas e não substitui uma consulta. Se você percebeu uma alteração na mama,
> ela pode ajudar a identificar o próximo passo para buscar atendimento.

## 8. Requisitos não funcionais

| ID | Requisito |
|----|-----------|
| RNF-01 | **Tempo:** o fluxo pode ser respondido em cerca de 1 a 2 minutos. |
| RNF-02 | **Privacidade:** não coleta nome, e-mail, CPF, endereço nem localização exata. As respostas não são salvas nem enviadas a terceiros (DEC-014). Salvamento futuro exige consentimento explícito e exclusão. |
| RNF-03 | **Acessibilidade:** navegável por teclado; foco levado ao título de cada etapa ao avançar ou voltar; aviso de alerta anunciado a leitores de tela; erros ligados ao campo (`aria-describedby`); funciona com zoom de texto, alto contraste e VLibras. |
| RNF-04 | **Celular:** todo o fluxo funciona em telas a partir de 360 px de largura. |
| RNF-05 | **Linguagem:** direta, acolhedora e sem alarmismo; nada de linguagem de diagnóstico (Constituição §1.2). |
| RNF-06 | **Visual:** segue o design system; alerta usa a cor de perigo, nunca o rosa; logo visível no cabeçalho do fluxo. |

## 9. Critérios de aceite

| ID | Dado | Quando | Então | Cobre |
|----|------|--------|-------|-------|
| CA-01 | uma pessoa sem login | abre `/verificar-sinais` | vê a tela inicial, sem ser mandada para o login | RF-01 |
| CA-02 | a tela inicial sem o aceite marcado | clica em "Começar" | vê o erro ligado à caixa, o foco vai para a caixa e o fluxo não avança | RF-02, RNF-03 |
| CA-03 | a etapa "Sobre você" | informa idade 17, 101 ou vazia | não avança e vê a mensagem do campo | RF-05 |
| CA-04 | a etapa "Sobre você" | informa só a idade, sem UF | avança normalmente | RF-06 |
| CA-05 | a etapa "Sinais" com `breast_lump` marcado | marca `none` | `breast_lump` é desmarcado | RF-07 |
| CA-06 | a etapa "Sinais" | marca qualquer opção diferente de `none` | o aviso 7.1 aparece na hora e é anunciado pelo leitor de tela | RF-08, RNF-03 |
| CA-07 | respostas com qualquer sinal marcado e P5 = `under_1y` | chega ao resultado | o bloco de alerta vem primeiro e nenhuma mensagem sugere que está tudo bem por causa da mamografia | RF-09, 6.1, 6.3 |
| CA-08 | P4 = `none`, idade 55, P5 = `over_2y` | chega ao resultado | vê a orientação de mamografia a cada dois anos e a sugestão de conversar com uma UBS | 6.2, 6.3 |
| CA-09 | P4 = `none`, idade 45 | chega ao resultado | vê a orientação de exame por demanda, após conversa com profissional | 6.3 |
| CA-10 | P4 = `none`, idade 30 ou 80 | chega ao resultado | vê que o rastreamento deve ser discutido com um profissional | 6.3 |
| CA-11 | qualquer combinação de respostas | chega ao resultado | não há número, porcentagem, score nem classificação de risco | RF-10 |
| CA-12 | uma etapa com respostas | volta e avança de novo | as respostas continuam preenchidas | RF-04 |
| CA-13 | o fluxo completo | é feito só com o teclado, com zoom de texto no máximo e em 360 px | todas as etapas e o resultado são usáveis | RNF-03, RNF-04 |
| CA-14 | o fluxo completo | é concluído | nenhuma requisição com as respostas sai do navegador | RNF-02 |
| CA-15 | a home e o cabeçalho | a pessoa procura o fluxo | encontra o botão "Verificar sinais" | RF-11 |

Critérios de produto, verificados com pessoas reais depois da entrega: a pessoa entende que recebeu orientação, não
diagnóstico, e um sinal de alerta leva a um próximo passo claro e imediato.

## 10. Fontes

Precisam de URL, edição e data de acesso registradas em [src/content/health.js](../../../src/content/health.js) antes
de publicar:

- INCA — [Sinais e sintomas](https://www.gov.br/inca/pt-br/assuntos/cancer/tipos/mama/versao-para-profissionais-de-saude/sinais-e-sintomas).
- INCA — [Detecção precoce](https://www.gov.br/inca/pt-br/assuntos/cancer/tipos/mama/versao-para-profissionais-de-saude/deteccao-precoce).
- Ministério da Saúde / INCA — orientação vigente de rastreamento mamográfico (nota técnica de 2025 e
  Lei nº 15.284/2025; já registradas em `SCREENING_RULES`).

## 11. Pendências

- [ ] **Fonte para `shape_change`** ("mudança de tamanho ou formato"): a lista de sinais já verificada no site
  (`WARNING_SIGNS` em `health.js`) tem 5 sinais e não inclui esta opção. Confirmar no INCA ou retirar.
- [ ] **50 a 74 anos com P5 = `never` ou `unknown`:** a spec aprovada só define a mensagem para `over_2y`.
  Proposta: também sugerir conversar com uma UBS. Precisa de aprovação antes da T-07.
- [ ] DEC-014: resultado calculado no navegador (proposta do plano). O CA-14 depende dela.
- [ ] DEC-015: perguntar o município só quando o localizador existir (proposta do plano).
- [ ] DEC-016: revisão do conteúdo por profissional de saúde antes de publicar.

## 12. O que fica para a avaliação ampliada

Histórico pessoal (biópsia, radioterapia, teste genético), histórico familiar, fatores hormonais e reprodutivos,
hábitos, critérios de risco elevado, índice de hábitos e modelo de Gail: [SPEC-006](../006-avaliacao-ampliada/spec.md).
