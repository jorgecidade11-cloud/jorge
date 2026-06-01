# CLAUDE.md

Este ficheiro fornece orientações a assistentes de IA (Claude Code e outros) que trabalhem neste repositório.

## Estado do Repositório

Este repositório está atualmente **vazio** — ainda não foram registados ficheiros de código fonte, sistema de build ou dependências. Este CLAUDE.md é o primeiro ficheiro do projeto e serve como documento vivo a ser atualizado à medida que o código cresce.

## Primeiros Passos

Ao adicionar os primeiros ficheiros significativos ao projeto, atualize este documento para incluir:

- **Propósito do projeto** — o que o projeto faz e quem o utiliza
- **Stack tecnológica** — linguagens, frameworks e versões de runtime
- **Estrutura de diretórios** — onde ficam o código fonte, testes, configurações e assets
- **Configuração de desenvolvimento** — como instalar dependências e correr o projeto localmente
- **Comandos de teste** — como correr a suite de testes e os linters
- **Build/deploy** — como compilar para produção e fazer deploy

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
