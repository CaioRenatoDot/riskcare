# Visão do produto

> O que o RiskCare quer ser e por quê. O andamento fica no [roadmap](roadmap.md); as regras, na
> [constituição](../constituicao.md). Última revisão: 02/12/2026.
> Substitui a parte de visão do antigo `PLANEJAMENTO.md` e o `docs/funcionalidades-propostas.md`.

## 1. Propósito

Ser um **site de referência sobre câncer de mama em português**, que ajuda a pessoa a:

1. entender informações confiáveis;
2. reconhecer sinais que merecem atenção;
3. receber uma orientação clara sobre o próximo passo;
4. encontrar caminhos de atendimento na sua região.

O site é educativo: não realiza diagnóstico e não substitui atendimento profissional.

**Princípio-guia:** cada número na tela tem fonte, data e link. É isso que dá credibilidade.

**Origem:** começou como trabalho de IHC na faculdade e hoje é um projeto de portfólio que deve funcionar como
produto real. O diagnóstico de quando o projeto foi retomado está em
[historico/diagnostico-2026-10.md](../historico/diagnostico-2026-10.md).

## 2. Público

- **Pessoa que notou uma alteração ou quer saber se está em dia com os exames:** precisa de orientação rápida, sem
  cadastro, e de um próximo passo concreto.
- **Pessoa que quer se informar:** precisa de conteúdo confiável, em linguagem simples, com fontes.
- **Avaliações:** mulheres a partir de 18 anos. Homens são direcionados ao conteúdo sobre câncer de mama masculino
  (DEC-006).

## 3. Funcionalidades

| Funcionalidade | Para quê | Spec | Status |
|----------------|----------|------|--------|
| Home como portal | Levar a pessoa rapidamente à informação de que precisa | [SPEC-001](../specs/001-home-portal/spec.md) | Concluída |
| Logo animada e abertura | Identidade da marca em todas as telas | [SPEC-002](../specs/002-logo-e-abertura/spec.md) | Concluída |
| **Verificação de sinais** (fluxo principal) | Identificar sinais que merecem atenção e indicar o próximo passo, sem login e sem score | [SPEC-003](../specs/003-verificacao-sinais/spec.md) | Em implementação |
| Localizador de atendimento | Facilitar o caminho até a UBS ou o serviço de referência | [SPEC-004](../specs/004-localizador/spec.md) | Ideia |
| Conteúdo educativo e fontes | Explicar câncer de mama, sinais, rastreamento, direitos, sempre com fonte | [SPEC-005](../specs/005-conteudo-e-fontes/spec.md) | Rascunho |
| Avaliação ampliada | Para quem quer entender seus fatores de risco; opcional, depois da verificação | [SPEC-006](../specs/006-avaliacao-ampliada/spec.md) | Rascunho |
| Números do Brasil | Dados oficiais por UF e por idade | [SPEC-007](../specs/007-numeros-do-brasil/spec.md) | Ideia |
| Conta opcional | Histórico e salvamento com consentimento | [SPEC-008](../specs/008-conta-opcional/spec.md) | Ideia |
| Notícias automáticas | Manter o portal atualizado sem procurar notícias à mão | [SPEC-009](../specs/009-noticias-automaticas/spec.md) | Ideia |

Já existem e seguem valendo: notícias com curadoria manual (DEC-011), acessibilidade (zoom, alto contraste, teclado,
VLibras) e as páginas `/sinais-de-alerta`, `/mamografia`, `/onde-buscar-ajuda`, `/perguntas-frequentes` e
`/noticias` (entregues com a SPEC-001).

## 4. Mapa do site

Legenda: ✅ existe · 🛠️ em construção · 💡 planejada (com a spec responsável).

```text
/                          Início (portal ou painel, se logada) ✅
/verificar-sinais          Verificação de sinais 🛠️ SPEC-003 (no ar, mas sem link no site; ver pendencias.md)
/sinais-de-alerta          ✅
/mamografia                ✅
/onde-buscar-ajuda         ✅ (ganha o localizador na SPEC-004)
/perguntas-frequentes      ✅
/noticias                  ✅
/o-que-e-cancer-de-mama    💡 SPEC-005
/aprenda/...               💡 SPEC-005 (fatores de risco, autoconhecimento, diagnóstico e tratamento,
                              seus direitos, câncer de mama masculino, mitos e verdades)
/metodologia  /fontes      💡 SPEC-005
/glossario                 💡 SPEC-005
/numeros                   💡 SPEC-007
/formulario  /resultados   ✅ avaliação v1, com login (legado; substituída pela SPEC-006)
/conta                     💡 SPEC-008
/login  /cadastro          ✅
/sobre-projeto             ✅
/termos-de-uso  /politica-de-privacidade   ✅ (texto a revisar, MNT-09)
```

## 5. O que evitar

- Pontuações, porcentagens ou gráficos que pareçam diagnosticar câncer.
- Sintomas e data da mamografia usados para aumentar um score de risco.
- Dados fictícios, comparativos sem fonte e gráficos só decorativos.
- Login obrigatório antes do fluxo principal.
- Listagem de clínicas sem fonte, revisão e data de atualização.

## 6. Fontes de referência

| Fonte | Uso no site |
|-------|-------------|
| INCA — Estimativa de incidência de câncer no Brasil | Casos novos por ano e por UF |
| INCA — Controle do câncer de mama (fatores de risco, sinais, detecção precoce) | Conteúdo e verificação de sinais |
| INCA — Atlas On-line de Mortalidade | Mortalidade por UF |
| Ministério da Saúde — nota técnica de rastreamento mamográfico (2025) e Lei nº 15.284/2025 | Orientação de rastreamento |
| DATASUS / SISCAN / CNES | Cobertura de mamografia e localizador |
| NCI — Breast Cancer Risk Assessment Tool (Gail) | Avaliação ampliada (v3) |
| NCI SEER — Female Breast Cancer Stat Facts | Incidência por idade |
| OMS / OPAS — Breast cancer fact sheet | Contexto global |
| Leis 12.732/2012 e 13.896/2019 | Página de direitos |

Antes de citar, confirmar a edição vigente e registrar a data de acesso no registro central de fontes (SPEC-005).
