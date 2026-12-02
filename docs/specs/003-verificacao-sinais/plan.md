# SPEC-003 — Plano técnico

> **Status:** Rascunho. Precisa de aprovação, principalmente das decisões DEC-014 e DEC-015.
> Spec: [spec.md](spec.md) · Tarefas: [tasks.md](tasks.md). Última revisão: 02/12/2026.

## 1. Resumo da abordagem

Fluxo inteiramente no front, numa página só (`/verificar-sinais`), com as respostas em estado do React. As perguntas
ficam numa definição única em `src/content/`; o resultado é montado por uma **função pura** testada com Vitest. Nada
é enviado ao back nem salvo. O motor de risco, o banco e o `RISK_MODEL_VERSION` não mudam.

## 2. Arquivos e componentes

| Arquivo | Novo/alterado | Responsabilidade |
|---------|---------------|------------------|
| [src/pages/SignsCheckPage.jsx](../../../src/pages/SignsCheckPage.jsx) | alterado (já existe) | Orquestra as etapas: índice da etapa, respostas, barra de progresso, foco ao trocar de etapa |
| [src/components/signs-check/IntroStep.jsx](../../../src/components/signs-check/IntroStep.jsx) | pronto | Tela "Antes de começar" (P0) |
| `src/components/signs-check/AboutStep.jsx` | novo | Etapa 1: idade (P1), UF (P2) e, se aprovado, município (P3) |
| `src/components/signs-check/SignsStep.jsx` | novo | Etapa 2: P4 com `none` exclusivo e aviso imediato |
| `src/components/signs-check/ScreeningStep.jsx` | novo | Etapa 3: P5 |
| `src/components/signs-check/StepNavigation.jsx` | novo | Botões Voltar/Continuar, iguais em todas as etapas |
| `src/components/signs-check/ResultView.jsx` | novo | Mostra os blocos devolvidos por `buildGuidance` |
| `src/content/signsCheck.js` | novo | Definição das perguntas: código do campo, rótulo, opções com código, obrigatoriedade, textos do aviso e do resultado |
| `src/lib/signsCheck/guidance.js` | novo | `buildGuidance(answers)` → lista ordenada de blocos (`alert`, `nextStep`, `screening`, `learnMore`), sem JSX |
| `src/lib/signsCheck/guidance.test.js` | novo | Um teste por critério de aceite de regra (CA-07 a CA-11) |
| `src/content/health.js` | alterado | Lista de UFs se ainda não existir; fontes novas da spec (seção 10) |
| [src/styles/signs-check.css](../../../src/styles/signs-check.css) | alterado | Estilos das etapas e do resultado |
| `src/components/Navbar.jsx`, `src/components/home/PortalSections.jsx` | alterados | Botão "Verificar sinais" (T-09) |
| `package.json`, `vite.config.js` | alterados | Vitest e o script `npm test` |
| `.github/workflows/ci.yml` | alterado | Rodar `npm test` no CI |

## 3. Dados

- **Onde ficam:** só no estado do React (`useState` em `SignsCheckPage`). Somem ao fechar ou recarregar a página.
- **O que sai do navegador:** nada. Sem `fetch`, sem `localStorage`, sem analytics com as respostas.
- **Formato:** respostas guardadas pelo código do campo e pelo código da opção, nunca pelo rótulo:

```js
{ consent: true, age: 55, uf: 'PE', municipality: null, signs: ['none'], last_mammogram: 'over_2y' }
```

Isso evita o problema da v1 (rótulos comparados por texto, ver o CLAUDE.md) e deixa as respostas compatíveis com a
SPEC-006 pelo código do campo.

## 4. Decisões técnicas

| Questão | Escolha proposta | Alternativa descartada | DEC |
|---------|------------------|------------------------|-----|
| Onde o resultado é montado | No navegador, por uma função pura | Endpoint público com rate limit: exigiria tratar dados de saúde no servidor sem necessidade | DEC-014 (em aberto) |
| Município (P3) | Entra junto com o localizador (SPEC-004); até lá, só UF | Perguntar já: dado sem uso, contra a minimização | DEC-015 (em aberto) |
| Resultado em rota própria? | Não: é um passo da mesma página | `/verificar-sinais/resultado`: exigiria passar as respostas pela URL ou por armazenamento | — |
| Roteador | Manter o roteador manual de `App.jsx` | React Router (MNT-01): mudança grande, fora do escopo | — |
| Biblioteca de formulário | Nenhuma: são 5 campos | react-hook-form, zod: peso sem ganho aqui | — |
| Testes | Vitest, só nas funções puras | Testes de componente: ficam para depois | — |

## 5. Testes e verificação

| Critério | Como verificar |
|----------|----------------|
| CA-07 a CA-11 | Testes automatizados de `buildGuidance` (Vitest), rodando no CI |
| CA-05 | Teste da função que alterna as opções de P4 (extrair `toggleSign` para `src/lib/signsCheck/`) |
| CA-01 a CA-04, CA-06, CA-12, CA-15 | Verificação manual no navegador, anotada no PR |
| CA-13 | Verificação manual: só teclado, zoom máximo, alto contraste, 360 px, leitor de tela (NVDA) |
| CA-14 | Verificação manual na aba Rede do navegador durante o fluxo completo |

O PR que fecha a spec traz a lista dos CA com o resultado de cada verificação.

## 6. Riscos e impacto

- **Botão principal:** trocar "Fazer avaliação" por "Verificar sinais" muda a porta de entrada do site. A avaliação v1
  (`/formulario`, com login) continua acessível até a SPEC-006 substituí-la.
- **Textos de saúde:** aviso e orientações precisam de fonte registrada e, de preferência, de revisão profissional
  (DEC-016) antes de o botão ficar visível na home.
- **Lista de municípios:** se a DEC-015 for recusada, a escolha da fonte da lista (IBGE) entra neste plano.
- **Sem impacto** no back, no banco, no motor de risco nem no VLibras.
