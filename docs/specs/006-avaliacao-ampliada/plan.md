# SPEC-006 — Plano técnico

> **Status:** Rascunho (escrito em 28/10/2026, antes da decisão de 29/10 que adiou esta spec).
> Spec: [spec.md](spec.md) · Tarefas: [tasks.md](tasks.md). Revisar quando a spec for aprovada.

## 1. Abordagem

1. **Definição única do formulário** compartilhada entre front e back (ex.: `shared/assessment/formV2.js`):
   etapas, perguntas, opções com códigos, condições (P9/P10, P18), finalidade e fonte de cada pergunta.
   Reaproveitar os códigos de campo da SPEC-003 (`age`, `uf`, `signs`, `last_mammogram`).
2. **Front:** o formulário é montado a partir dessa definição; o aviso de alerta aparece assim que P3 é marcado.
3. **Back:** validação com `zod` gerada da definição; um módulo por saída (`criteria.js`, `screening.js`,
   `habits.js`) em `server/lib/riskAssessment/`.
4. **Banco:** gravar `formVersion = 'form-v2'` em `QuestionnaireResponse` (campo já existe); respostas seguem
   em JSON. Migration apenas para tornar o nome opcional (T-06). Avaliações v1 continuam exibidas como v1.
5. **Versão do modelo:** subir `RISK_MODEL_VERSION`.
6. **Testes (Vitest):** um caso por critério (ex.: "P9 = yes → risco elevado"; "P3 marcado → alerta sem
   mudar a classificação"; "P4 = yes → sem classificação").

## 2. Questões em aberto

- Avaliação sem login: cálculo no navegador ou endpoint público com rate limit (ligado à DEC-017).
- Onde o resultado da SPEC-003 e o da ampliada compartilham componentes (alerta, rastreamento).
- Destino da tela de resultado v1 (`ResultsPage.jsx`): substituída por inteiro (DEC-007).
