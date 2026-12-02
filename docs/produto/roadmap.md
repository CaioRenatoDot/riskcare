# Roadmap

> O que está em andamento, o que vem depois e o estado de cada spec. Atualizado **no mesmo PR** que muda o
> andamento. Substitui o antigo `CHECKLIST.md` (correspondência dos IDs em
> [historico/ids-antigos.md](../historico/ids-antigos.md)). Última atualização: 02/12/2026.

## Agora

**Ajustes básicos e pendências** ([pendencias.md](pendencias.md)): decisões a tomar e ajustes da documentação antes de
continuar as specs. Ajustes que mudarem o site são anotados lá, para atualizar a documentação depois.

**Em seguida, SPEC-003 Verificação de sinais** ([spec](../specs/003-verificacao-sinais/spec.md) ·
[plano](../specs/003-verificacao-sinais/plan.md) · [tarefas](../specs/003-verificacao-sinais/tasks.md))
- Feito: T-01, tela inicial, barra de progresso e rota `/verificar-sinais` (PR #20).
- **Antes de continuar:** aprovar o plano, decidir a DEC-014 (resultado no navegador) e a DEC-015 (município só com o
  localizador) e resolver a pendência da regra dos 50–74 anos com mamografia `never`/`unknown`.
- Próximo: T-02 a T-06 (etapas), depois T-07 e T-08 (orientação e resultado).

## Depois da SPEC-003

1. **SPEC-005**: página "O que é câncer de mama?" (linkada pelo resultado da SPEC-003) e o registro de fontes.
2. **SPEC-004**, etapa 1: orientação por UF no resultado e em `/onde-buscar-ajuda`.
3. **Manutenção Alta:** MNT-09 e MNT-10 (textos acadêmicos que ainda estão no ar).

## Specs

| Spec | Prioridade | Status | Tarefas |
|------|-----------|--------|---------|
| [SPEC-001 Home como portal e páginas de conteúdo](../specs/001-home-portal/spec.md) | Alta | Concluída | PR #19 |
| [SPEC-002 Logo em SVG, animação e abertura](../specs/002-logo-e-abertura/spec.md) | Média | Concluída | PR #19 |
| [SPEC-003 Verificação de sinais](../specs/003-verificacao-sinais/spec.md) | Alta | Em implementação | 1 de 10 |
| [SPEC-004 Localizador de atendimento](../specs/004-localizador/spec.md) | Alta (etapa 1) | Ideia | — |
| [SPEC-005 Conteúdo educativo e fontes](../specs/005-conteudo-e-fontes/spec.md) | Alta (parte) | Rascunho | — |
| [SPEC-006 Avaliação ampliada](../specs/006-avaliacao-ampliada/spec.md) | Baixa | Rascunho | 1 de 21 |
| [SPEC-007 Números do Brasil](../specs/007-numeros-do-brasil/spec.md) | Baixa | Ideia | — |
| [SPEC-008 Conta opcional](../specs/008-conta-opcional/spec.md) | Baixa | Ideia | — |
| [SPEC-009 Notícias automáticas](../specs/009-noticias-automaticas/spec.md) | Baixa | Ideia | — |

## Manutenção (MNT)

Trabalho que não pertence a uma funcionalidade. Mesmo fluxo de branch e PR; marque a caixa no PR que entrega.
Entre parênteses, o ID antigo.

**Textos legais e apresentação**
- [ ] **MNT-09** `Alta` `infra` Termos de uso e política de privacidade sem "fins acadêmicos", com controlador e contato (IN-01)
- [ ] **MNT-10** `Alta` `infra` README: créditos do grupo, sem "projeto acadêmico"; renomear o pacote para `riskcare` (IN-02)
- [ ] **MNT-14** `Baixa` `infra` README como estudo de caso (prints, decisões); Lighthouse acima de 90 (IN-06)
- [ ] **MNT-25** `Baixa` `front` Imagem de compartilhamento (Open Graph) própria, quando houver domínio novo

**Resultado v1 (legado, em `/resultados`)** — valem enquanto a v1 estiver no ar. Se a SPEC-006 substituir a tela antes,
são descartados.
- [ ] **MNT-18** `Alta` `form` Remover os dados fixos e os gráficos que dependem deles (FM-01)
- [ ] **MNT-19** `Alta` `form` Remover a "Matriz de comparativos", que mostra notas internas (FM-02)
- [ ] **MNT-20** `Alta` `form` Remover o modo "Visualização demonstrativa" e textos como "referências do MVP" (FM-03)
- [ ] **MNT-21** `Alta` `form` Aviso de "procure atendimento" quando houver nódulo ou secreção, independente do score (FM-04)
- [ ] **MNT-22** `Alta` `form` Remover "Nome completo" do questionário (FM-05)
- [ ] **MNT-23** `Alta` `back` Remover `sourcesUsed: ['INCA','SEER']` fixo (BK-01)

**Front: base técnica**
- [ ] **MNT-01** `Média` `front` React Router com lazy loading no lugar do roteador manual (FR-20)
- [ ] **MNT-02** `Média` `front` Trocar escapes `á` por UTF-8 nos arquivos que forem tocados (FR-21)
- [ ] **MNT-03** `Média` `front` Quebrar os arquivos grandes: `ResultsPage.jsx`, `AssessmentFormPage.jsx`, `results.css` (FR-22)
- [ ] **MNT-04** `Média` `front` SEO: `sitemap.xml`, `robots.txt`, dados estruturados (FR-23)
- [ ] **MNT-05** `Média` `front` Remover o tempo mínimo temporário de 3,5 s da abertura em desenvolvimento (`INTRO_MIN_MS`) (FR-28)
- [ ] **MNT-06** `Média` `front` Componentes base: `Button`, `Card`, `Callout`, `Badge`, `Accordion`, `Tabs`, `StatCard`, `SourceCitation` (FR-12)
- [ ] **MNT-07** `Média` `front` Ícones padronizados e ilustrações num estilo único (FR-13)
- [ ] **MNT-08** `Média` `front` Logo em SVG também no login, formulário, resultado, favicon e PDF (FR-25)
- [ ] **MNT-24** `Baixa` `front` Remover o GSAP do `package.json` se continuar sem uso
- [ ] **MNT-26** `Baixa` `front` Avaliar CSS Modules por componente, mantendo os tokens globais (hoje a regra é um CSS por área em `src/styles/`)

**Qualidade e ambiente**
- [ ] **MNT-11** `Média` `infra` Testes do motor de risco e da normalização com Vitest (IN-03; o Vitest entra com a SPEC-003/T-07)
- [ ] **MNT-12** `Média` `infra` Testes de API com supertest (IN-04)
- [ ] **MNT-13** `Média` `infra` Supabase de desenvolvimento para rodar o login localmente (IN-05)
- [ ] **MNT-15** `Média` `infra` Pedir ao dono a proteção de branch exigindo o check `check` verde (IN-07)
- [ ] **MNT-16** `Média` `infra` Docker para desenvolvimento, junto com a MNT-13 (IN-08)
- [ ] **MNT-17** `Média` `back` Decidir o destino de `data/datasets/` (não servem para pontuar o questionário) (BK-12)

## Concluído antes do SDD

Registro resumido; detalhes em [historico/ids-antigos.md](../historico/ids-antigos.md).

- Planejamento e guia do projeto; docs da fase acadêmica arquivados em `docs/historico/`.
- Fluxo `develop` → `main` definido; CI de lint e build (PR #16).
- Conteúdo fictício e tom acadêmico removidos do front (PR #18).
- Redesenho do front: design system, home como portal, páginas de conteúdo, notícias, logo animada (PR #19).
- Início da verificação de sinais (PR #20).
- Documentação reorganizada em SDD (DEC-012).

## Observações

- A tela de resultado e o formulário v1 exigem login, que não funciona localmente sem Supabase de desenvolvimento
  (MNT-13). Até lá, essa parte é validada por lint, build e leitura do código.
- Os previews da Vercel pedem login (projeto na conta do Caio Renato). Conferir localmente com `npm run dev:full`.
