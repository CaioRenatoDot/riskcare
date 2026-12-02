# SPEC-004 — Localizador de atendimento

> **Status:** Ideia
> **Prioridade:** Alta na etapa 1, Baixa na etapa 2
> **Decisões relacionadas:** DEC-010, DEC-015
> **Relacionadas:** [SPEC-003](../003-verificacao-sinais/spec.md) (o resultado leva ao localizador)
> Última revisão: 02/12/2026 (vindo de `docs/funcionalidades-propostas.md`).

## 1. Problema

Depois de receber a orientação de procurar atendimento, a pessoa precisa saber **onde** ir. Listar clínicas sem
fonte e sem revisão é perigoso: endereço errado ou serviço inexistente num site de saúde gera desconfiança e atraso.

## 2. Objetivo e escopo

Facilitar o caminho até a UBS ou o serviço de referência, começando de forma segura e verificável (DEC-010):

- **Etapa 1 (antigo CT-24):** orientação por UF, sem listar serviços: procurar a UBS mais próxima, usar o Disque
  Saúde 136 e entender como o SUS encaminha para exames.
- **Etapa 2 (antigo CT-25):** lista por município a partir de base oficial verificada (cadastro de estabelecimentos
  do DATASUS/CNES, a confirmar), com fonte e data de verificação.

## 3. Ideias para a etapa 2

1. Seleção de estado e município, sem exigir localização exata.
2. Lista de serviços confirmados, com nome, endereço, telefone, link da fonte e data da última verificação.
3. Filtros simples: UBS, hospital de referência, serviço de exames; depois, acessibilidade.
4. Ação para informar um dado desatualizado.
5. Aviso para confirmar agenda, disponibilidade e serviços diretamente com a unidade.

Enquanto não existir uma base verificada e mantida, a página orienta a buscar a UBS mais próxima e usar o Disque
Saúde 136, em vez de listar clínicas automaticamente.

## 4. Pendências para virar Rascunho

- [ ] Confirmar a base oficial (CNES/DATASUS): cobertura, formato, frequência de atualização e licença.
- [ ] Definir se a etapa 1 é uma seção de `/onde-buscar-ajuda` ou uma página própria.
- [ ] Definir como o resultado da SPEC-003 passa a UF e o município ao localizador sem expor dados na URL.
