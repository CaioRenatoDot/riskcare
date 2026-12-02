# SPEC-005 — Conteúdo educativo e registro de fontes

> **Status:** Rascunho
> **Prioridade:** Alta para a página "O que é câncer de mama?" e o registro de fontes; Média/Baixa para o resto
> **Decisões relacionadas:** DEC-016, DEC-019
> Última revisão: 02/12/2026 (vindo do antigo `PLANEJAMENTO.md`, seção 3.3, e do CHECKLIST, área CT).

## 1. Problema

O site precisa explicar câncer de mama, sinais, rastreamento e direitos em linguagem simples, e **cada afirmação
precisa de fonte visível** (Constituição §1). Hoje as fontes estão em [src/content/health.js](../../../src/content/health.js)
(`SOURCES`), mas não há componente de citação nem página de fontes, e várias páginas planejadas não existem.

## 2. Escopo

**Infraestrutura de fontes**
- Registro central de fontes (nome, link, ano, data de acesso), usado por todas as páginas, pelo resultado e pelo PDF.
  Iniciado em `SOURCES`; falta usar em todo o site. (antigo CT-01)
- Componente de citação: nota numerada no texto e lista de referências no fim. (antigo CT-02)
- "Última revisão em …" em cada artigo. (antigo CT-03)
- Levantar e registrar as fontes: INCA (estimativa, fatores de risco, sinais), Ministério da Saúde (rastreamento),
  NCI (Gail), SEER, OMS/OPAS; confirmar a edição vigente antes de citar. (antigo CT-30)

**Páginas**
- "O que é câncer de mama?", com fontes oficiais. **Alta**: é linkada pelo resultado da SPEC-003. (antigo CT-23)
- Hub `/aprenda`: fatores de risco, autoconhecimento das mamas, diagnóstico e tratamento, mitos e verdades
  (talvez em quiz), câncer de mama masculino. Artigos em MDX com "Última revisão" e "Fontes". (antigo CT-10)
- `/metodologia` (como as orientações e o cálculo funcionam, limitações, histórico de versões) e `/fontes`
  (bibliografia completa). (antigo CT-11)
- Seus direitos: Lei 12.732/2012 (tratamento em até 60 dias), Lei 13.896/2019 (diagnóstico em até 30 dias),
  reconstrução mamária pelo SUS. (antigo CT-13)
- "O que fazer agora?": próximos passos e acesso ao SUS em página própria (hoje é uma faixa na home).
- Glossário com explicação dos termos técnicos dos artigos. (antigo CT-14, parte)
- Busca no conteúdo (Baixa).

**Já entregue** (SPEC-001): `/sinais-de-alerta`, `/mamografia`, `/onde-buscar-ajuda` (UBS, 136, CVV 188),
`/perguntas-frequentes`, notícias e `/noticias`. O antigo CT-12 (`/onde-buscar-ajuda` com ONGs como FEMAMA e
Instituto Oncoguia) ficou parcialmente atendido: faltam as ONGs.

## 3. Pendências para virar Aprovada

- [ ] Dividir em specs menores? Sugestão: registro de fontes + citação (primeiro), "O que é câncer de mama?",
  hub `/aprenda`, metodologia e fontes, direitos.
- [ ] DEC-016: quem revisa o conteúdo médico.
- [ ] DEC-019: SSG ou outro framework, por causa do SEO das páginas de conteúdo.
- [ ] Requisitos e critérios de aceite da página "O que é câncer de mama?".
