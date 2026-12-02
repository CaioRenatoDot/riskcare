# SPEC-006 — Tarefas

> Spec: [spec.md](spec.md) · Plano: [plan.md](plan.md).
> **Não iniciar antes de a spec ser aprovada.** Esta lista é uma primeira quebra, vinda dos antigos itens FM, BK e
> FR do CHECKLIST (correspondência em [ids-antigos.md](../../historico/ids-antigos.md)). Ela será refeita a partir
> dos CA quando a spec for aprovada.

**Especificação**
- [x] **T-01** `form` Planejar o formulário: fontes, etapas, perguntas e versões (antigo FM-14)
- [ ] **T-02** `form` Resolver as pendências da seção 9 da spec (fontes a confirmar, pesos do índice de hábitos) (antigo FM-15)

**Formulário**
- [ ] **T-03** `form` Separar sintomas (alerta) de fatores de risco (antigo FM-11)
- [ ] **T-04** `form` Valores estáveis (códigos) no lugar de rótulos em texto (antigo FM-12)
- [ ] **T-05** `form` "Por que perguntamos isso?" em cada pergunta; salvar progresso; tempo restante (antigo FM-13)
- [ ] **T-06** `back` `fullName` opcional no `schema.prisma` + migration (antigo BK-10)
- [ ] **T-07** `back` Validação do payload com `zod` (antigo BK-09)
- [ ] **T-08** `back` Endpoint de avaliação sem login, com rate limit (antigo BK-06)

**Motor**
- [ ] **T-09** `back` Parar de pontuar sintomas e mamografia como risco (antigo BK-02)
- [ ] **T-10** `back` Classificação por critérios de risco elevado e índice de hábitos de proteção (antigo BK-04)
- [ ] **T-11** `back` Subir `RISK_MODEL_VERSION` a cada mudança de modelo (antigo BK-05)

**Resultado e relatório**
- [ ] **T-12** `form` Novo layout do resultado (seção 10) (antigo FM-20)
- [ ] **T-13** `form` Plano de ação personalizado, cada recomendação com fonte (antigo FM-22)
- [ ] **T-14** `form` Perguntas para levar à consulta (antigo FM-23)
- [ ] **T-15** `form` Relatório em PDF gerado no navegador (antigo FM-30)
- [ ] **T-16** `form` Impressão com `@media print` (antigo FM-31)
- [ ] **T-17** `form` Convite no fim da verificação de sinais (SPEC-003) para a avaliação ampliada (antigo FM-42)

**v3 (modelo de Gail)**
- [ ] **T-18** `form` Perguntas do Gail: idade no primeiro parto, biópsias, hiperplasia atípica, raça/cor (antigo FM-10)
- [ ] **T-19** `back` Modelo de Gail (5 anos e ao longo da vida), testado contra valores de referência do NCI (antigo BK-03)
- [ ] **T-20** `back` Migrations para os campos do Gail (antigo BK-11)
- [ ] **T-21** `form` Gráfico do risco da pessoa contra a média da idade (antigo FM-21)
