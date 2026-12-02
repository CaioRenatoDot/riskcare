# SPEC-008 — Conta opcional

> **Status:** Ideia
> **Prioridade:** Baixa
> **Decisões relacionadas:** DEC-018 (manter o Supabase Auth?)
> Última revisão: 02/12/2026 (vindo do antigo `PLANEJAMENTO.md`, seção 3.5).

## 1. Ideia

A conta deixa de ser obrigatória e serve só para quem quer acompanhar a própria saúde ao longo do tempo, sempre com
consentimento.

- Histórico de avaliações (endpoint `GET /api/risk-assessment`) com uma linha do tempo. Hoje a API só devolve a
  última. (antigo BK-07)
- Comparar duas avaliações: o que mudou e por quê.
- Exportar e excluir os próprios dados (direitos do titular na LGPD). (antigo BK-08)
- Lembretes por e-mail (precisa de SMTP, pendente desde a fase acadêmica).
- Login social (os botões já existem na interface).

## 2. Pendências para virar Rascunho

- [ ] DEC-018: manter, simplificar ou adiar a autenticação.
- [ ] Definir o que é salvo da SPEC-003 e da SPEC-006, e com qual consentimento.
