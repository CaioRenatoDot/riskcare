# Documentação do RiskCare

Ponto de partida da documentação. O projeto segue **Spec Driven Development (SDD)**: toda funcionalidade é
especificada e planejada antes de ser codada, e o código é conferido contra a especificação antes do merge.

## Onde está cada coisa

| Documento | Responde a | Muda quando |
|-----------|-----------|-------------|
| [constituicao.md](constituicao.md) | Quais regras valem para **todo** o projeto (saúde, privacidade, acessibilidade, visual, processo)? | Raramente, e só com decisão registrada |
| [produto/visao.md](produto/visao.md) | O que o RiskCare quer ser, para quem, com quais funcionalidades e páginas? | Quando o produto muda de direção |
| [produto/roadmap.md](produto/roadmap.md) | O que está sendo feito agora, o que vem depois e em que estado está cada spec? | A cada PR |
| [produto/decisoes.md](produto/decisoes.md) | Por que escolhemos X? O que ainda falta decidir? | A cada decisão de produto, design ou técnica |
| [produto/pendencias.md](produto/pendencias.md) | O que decidir e ajustar antes de voltar às specs (temporário) | Até ficar vazio; depois é apagado |
| [specs/](specs/) | O que exatamente cada funcionalidade faz (spec), como será feita (plano) e em quais passos (tarefas)? | Durante o ciclo da funcionalidade |
| [design/design-system.md](design/design-system.md) | Cores, tipografia, o que evitar, imagens e créditos | Quando a identidade visual muda |
| [historico/](historico/) | Como o projeto era antes (fase acadêmica, diagnóstico inicial, IDs antigos) | Não muda |

O [CLAUDE.md](../CLAUDE.md), na raiz, é o guia rápido para quem mexe no código (comandos, mapa do código e convenções).

## Ciclo de uma funcionalidade

```text
Ideia → Spec (o quê e por quê) → Plano (como) → Tarefas → Implementação → Verificação → Concluída
```

1. **Ideia:** entra no [roadmap](produto/roadmap.md) com uma pasta `docs/specs/NNN-nome/` e um `spec.md` curto.
2. **Spec (`spec.md`):** problema, escopo, requisitos (RF, RNF) e critérios de aceite (CA). Não fala de código.
   Fica **Aprovada** quando o dono do projeto concorda.
3. **Plano (`plan.md`):** arquivos, componentes, dados, testes e riscos. Toda escolha técnica relevante vira uma
   decisão (DEC) em [decisoes.md](produto/decisoes.md).
4. **Tarefas (`tasks.md`):** passos pequenos (T-NN), cada um ligado aos RF e CA que entrega e com a área (`front`,
   `back`, `form`, `content`, `infra`) usada no nome da branch.
5. **Implementação:** uma branch por tarefa ou grupo de tarefas, PR para a `develop` citando a spec e as tarefas
   (ex.: "SPEC-003: T-03 e T-04"). A caixa da tarefa é marcada **no mesmo PR**.
6. **Verificação:** antes do merge, conferir cada CA atendido pelo PR. Quando houver lógica, o CA vira teste.
7. **Concluída:** todas as tarefas marcadas e os CA verificados. O roadmap é atualizado.

Os modelos de spec, plano e tarefas estão em [specs/_modelo/](specs/_modelo/).

Regra de ouro: **se o código precisa fazer algo que a spec não diz, a spec muda primeiro** (no mesmo PR, com a
mudança explicada). Assim a documentação nunca fica atrás do código.

## Identificadores (siglas)

| ID | Significa | Onde vive | Exemplo |
|----|-----------|-----------|---------|
| **SPEC-NNN** | Especificação de uma funcionalidade | `docs/specs/NNN-nome/` | SPEC-003 Verificação de sinais |
| **RF-NN** | Requisito funcional: o que o sistema faz | `spec.md` | SPEC-003/RF-04 |
| **RNF-NN** | Requisito não funcional: acessibilidade, privacidade, desempenho, linguagem | `spec.md` | SPEC-003/RNF-01 |
| **CA-NN** | Critério de aceite, no formato Dado / Quando / Então | `spec.md` | SPEC-003/CA-02 |
| **T-NN** | Tarefa de implementação | `tasks.md` | SPEC-003/T-05 |
| **MNT-NN** | Manutenção fora de uma spec (refatoração, infra, textos legais, legado) | [roadmap](produto/roadmap.md) | MNT-05 |
| **DEC-NNN** | Decisão registrada (tomada ou em aberto) | [decisoes.md](produto/decisoes.md) | DEC-007 |

- RF, RNF, CA e T são numerados **dentro de cada spec**. Fora dela, cite com o prefixo: `SPEC-003/CA-02`.
- As perguntas dos formulários (P0, P1…) também são locais a cada spec. O vínculo entre formulários é o **código do
  campo** (`age`, `signs`, `last_mammogram`), não o número da pergunta.
- IDs não são reaproveitados nem renumerados. Item removido fica riscado com o motivo.
- A correspondência com os IDs antigos (FR, BK, FM, CT, IN) está em
  [historico/ids-antigos.md](historico/ids-antigos.md).

### Status de uma spec

| Status | Significa |
|--------|-----------|
| Ideia | Só o problema e o escopo provável. Não implementar. |
| Rascunho | Spec em escrita ou com pendências. Não implementar. |
| Aprovada | Spec aceita. Pode planejar e quebrar em tarefas. |
| Em implementação | Há tarefas em andamento. |
| Concluída | Todas as tarefas feitas e os critérios de aceite verificados. |

## Glossário

**Saúde e serviços públicos**
- **INCA:** Instituto Nacional de Câncer, principal fonte oficial do site.
- **MS:** Ministério da Saúde.
- **SUS:** Sistema Único de Saúde.
- **UBS:** Unidade Básica de Saúde (posto de saúde), a porta de entrada do SUS.
- **Disque Saúde 136:** central de informações do Ministério da Saúde.
- **CVV 188:** Centro de Valorização da Vida, apoio emocional.
- **OMS / OPAS:** Organização Mundial da Saúde / Organização Pan-Americana da Saúde.
- **NCI:** National Cancer Institute (EUA). **SEER:** base de estatísticas de câncer do NCI.
- **Modelo de Gail (BCRAT):** calculadora de risco de câncer de mama do NCI (Breast Cancer Risk Assessment Tool).
- **BRCA1/BRCA2:** genes cuja mutação aumenta muito o risco de câncer de mama e ovário.
- **Rastreamento:** exame feito **sem sintomas** (ex.: mamografia a cada 2 anos). Diferente de **investigação**,
  que é feita quando há um sinal.
- **DATASUS / SISCAN / CNES:** sistemas de dados do SUS (geral, rastreamento de câncer, cadastro de estabelecimentos).
- **UF:** unidade da federação (estado).

**Lei e privacidade**
- **LGPD:** Lei Geral de Proteção de Dados (Lei nº 13.709/2018). Base da regra de minimização de dados.

**Técnica**
- **SDD:** Spec Driven Development.
- **CI:** integração contínua (GitHub Actions: lint e build a cada PR).
- **CSRF:** proteção contra requisições forjadas por outro site.
- **RLS:** Row Level Security, regras de acesso por linha no Postgres.
- **SSG:** geração estática de páginas no build (bom para SEO).
- **SEO:** otimização para buscadores.
- **MDX:** Markdown com componentes React.
- **WCAG:** diretrizes internacionais de acessibilidade web.
