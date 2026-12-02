# SPEC-009 — Notícias automáticas

> **Status:** Ideia
> **Prioridade:** Baixa
> **Decisões relacionadas:** DEC-011 (curadoria manual, em uso), DEC-020 (como aprovar)
> Última revisão: 02/12/2026 (vindo do antigo `PLANEJAMENTO.md`, seção 3.6, e do antigo BK-13).

## 1. Hoje

Curadoria manual em [src/content/news.js](../../../src/content/news.js). Só entram fontes oficiais (INCA, Ministério
da Saúde, Ministério das Mulheres), com data, resumo e link conferidos. A home mostra as 3 mais recentes, e a seção
some sozinha se a mais recente tiver mais de 12 meses. A página `/noticias` lista todas.

## 2. Ideia

Buscar as notícias automaticamente no back, **sempre com aprovação**: notícias aparecem como conteúdo endossado por
um site de saúde, então a coleta economiza o trabalho de procurar e a aprovação garante que nada impreciso ou fora do
tema seja publicado.

- Endpoint `GET /api/news` no Express, devolvendo as notícias mais recentes já filtradas, com cache.
- Coleta a partir de fontes oficiais em lista fechada (domínios gov.br: INCA, Ministério da Saúde, Ministério das
  Mulheres). Verificar quais páginas oferecem RSS; se não houver, ler a listagem da página de notícias.
- Filtro por assunto: "câncer de mama", "mamografia", "Outubro Rosa", "rastreamento".
- Tabela `NewsItem` (Prisma): URL única, título, resumo, data, fonte e status (`pending`, `approved`, `hidden`).
  Itens novos entram como `pending`; só os aprovados aparecem.
- Atualização diária por Vercel Cron, chamando uma rota protegida por segredo (`POST /api/news/refresh`).
- Se a coleta falhar ou não houver itens aprovados, o front usa a lista manual de `news.js`.

## 3. Pendências para virar Rascunho

- [ ] DEC-020: como aprovar (painel simples, campo no banco ou aprovação automática só para o INCA).
