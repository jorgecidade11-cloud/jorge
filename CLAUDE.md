# CLAUDE.md

Este ficheiro fornece orientações a assistentes de IA (Claude Code e outros) que trabalhem neste repositório.

## Estado do Repositório

O repositório contém o **Manual de Processos de RH e DP da BRJ** (documentação, sem código).

- **Propósito:** definir processos, fluxos, prazos, validações e pendências de RH/DP (admissão, SST — ASO/PCMSO/PGR/EPI, benefícios, folha, férias, desligamento, R&S e motoristas próprios CNH D/E). Drivers do Mercado Livre estão fora do escopo.
- **Público:** equipe de RH/DP da BRJ (gestão, analista e assistentes de DP, analista de RH, estagiário e prestadora de R&S).
- **Idioma:** português do Brasil, legislação trabalhista brasileira (CLT, NRs, eSocial).

## Estrutura de Diretórios

- `docs/rh/README.md` — índice, escopo, papéis e matriz RACI
- `docs/rh/01-…11-*.md` — capítulos do manual (um processo por ficheiro)
- `docs/rh/controle-rh-brj.xlsx` — planilha de controle de vencimentos e pendências (fórmulas com `TODAY()`)

## Manutenção

- Ao alterar um prazo ou responsável, atualize todos os capítulos que o citam (sobretudo `07-calendario-de-rotinas.md` e `09-pendencias-validacoes-indicadores.md`).
- A planilha é gerada por script; ao mudar colunas, mantenha as fórmulas de status coerentes com os prazos do manual.
- Revisão semestral do manual em junho e dezembro.

## Convenções de Desenvolvimento

### Branches

- Branches de funcionalidade seguem o padrão `claude/<descrição-curta>-<id>`
- Faça commit diretamente no branch de funcionalidade designado; nunca faça push para `main` sem um PR

### Mensagens de Commit

- Use o modo imperativo: `Adicionar funcionalidade`, `Corrigir bug`, `Atualizar docs`
- Mantenha a linha de assunto abaixo de 72 caracteres
- Foque-se no *porquê* em vez do *quê*

### Estilo de Código

- As convenções serão definidas aqui assim que uma linguagem/framework for escolhida
- Prefira ferramentas de linting/formatação configuradas no repositório (ex: ESLint, Prettier, Ruff, gofmt) em vez de aplicação manual de estilo

### Segurança

- Nunca registe segredos, credenciais, chaves de API ou ficheiros `.env`
- Use variáveis de ambiente ou um gestor de segredos para valores sensíveis
- Valide toda a entrada do utilizador nas fronteiras do sistema

## Instruções para Assistentes de IA

- **Leia este ficheiro primeiro** antes de fazer qualquer alteração
- **Prefira editar ficheiros existentes** em vez de criar novos
- **Não adicione comentários** a menos que o motivo seja genuinamente não óbvio
- **Siga o estilo existente** do código já presente
- **Pergunte antes de grandes refactorizações** — confirme o âmbito com o utilizador antes de reestruturar o código
- **Atualize este ficheiro** sempre que uma nova convenção, ferramenta ou estrutura relevante for introduzida

## Metadados do Repositório

- **Proprietário:** jorgecidade11-cloud
- **Remoto:** `jorgecidade11-cloud/jorge`
- **Branch principal:** `main`
