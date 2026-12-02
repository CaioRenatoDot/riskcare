# Constituição do RiskCare

> Regras que valem para **todo** o projeto e que nenhuma spec, plano ou preferência visual pode contrariar.
> Para mudar uma regra, registre a decisão em [produto/decisoes.md](produto/decisoes.md) e atualize este arquivo
> no mesmo PR. O [CLAUDE.md](../CLAUDE.md) traz um resumo destas regras; em caso de conflito, vale este arquivo.
>
> Última revisão: 02/12/2026.

## 1. Saúde (vale mais do que qualquer outra regra)

1. **Nunca inventar números.** Toda estatística exibida tem fonte (nome, link e ano) registrada no código e visível
   para quem lê. Sem fonte, o número não aparece.
2. **Sem linguagem de diagnóstico.** O site orienta e educa; não afirma que a pessoa tem ou não tem câncer. Nada de
   "resultado positivo/negativo" ou "você tem câncer".
3. **Sinais de alerta não são fatores de risco.** Nódulo, secreção, retração e alteração na pele geram a orientação
   de procurar atendimento e nunca somam pontos num score.
4. **Rastreamento não é risco.** Mamografia atrasada gera uma orientação de rastreamento e não aumenta risco.
5. **Fontes oficiais:** INCA, Ministério da Saúde, OMS/OPAS e NCI/SEER. Ao citar uma diretriz, informe a data e use a
   versão vigente. Todo texto de saúde novo entra em [src/content/health.js](../src/content/health.js) com fonte.
6. **Ausência de sinais não é atestado de saúde.** O resultado nunca diz que está "tudo bem".
7. **Nada fictício:** nenhum nome de médico, clínica, serviço, depoimento ou dado que não exista.

## 2. Privacidade (LGPD)

1. **Minimização:** só se coleta o que alguma saída usa. Pergunta sem uso não entra.
2. O fluxo principal funciona **sem conta e sem login**. A conta é opcional e serve só para salvar.
3. Não se pede nome completo, e-mail, CPF, endereço nem localização exata em formulários de saúde.
4. Salvar respostas exige consentimento explícito e oferece exclusão.

## 3. Acessibilidade

1. Foco visível, `aria-*` corretos, navegação por teclado e `prefers-reduced-motion` respeitado em toda tela.
2. Contraste mínimo AA (WCAG). Alerta de saúde usa a cor de perigo, nunca o rosa da marca.
3. **O VLibras não é alterado** (widget, CSS e preload no `index.html`). Zoom, alto contraste e teclado só mudam
   quando estritamente necessário (DEC-009).

## 4. Visual

1. Segue o [design system](design/design-system.md): neutro com rosa de acento, poucos cards, ícones Lucide só onde
   ajudam, sem efeitos decorativos.
2. A logo do RiskCare aparece em todas as telas.
3. Todo texto da interface em pt-BR, com acentos em UTF-8.

## 5. Processo

1. **Spec antes do código.** Funcionalidade nova só é implementada a partir de uma spec **Aprovada**, com plano e
   tarefas (ver [docs/README.md](README.md)). Se o código precisa fazer algo que a spec não diz, a spec muda primeiro.
2. Branch a partir da `develop`, no formato `tipo/area-descricao`; PR para a `develop` com CI verde; merge por squash.
   A `main` só recebe a `develop` quando o dono do projeto pedir.
3. A caixa da tarefa (`tasks.md`) e o [roadmap](produto/roadmap.md) são atualizados **no mesmo PR** que entrega o
   trabalho.
4. Mudança nos pesos ou na lógica do motor de risco exige aumentar `RISK_MODEL_VERSION` e ter testes.
5. Lógica com regra de saúde (orientação, classificação) tem teste automatizado ligado ao critério de aceite.
