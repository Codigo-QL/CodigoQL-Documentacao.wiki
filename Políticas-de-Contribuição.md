# Políticas de Contribuição — Issues, Branches, Pull Requests e Commits

Este documento define o padrão adotado no projeto **Código-QL** para criação e organização de issues, branches, pull requests (PRs) e mensagens de commit. O objetivo é garantir clareza, rastreabilidade e organização no fluxo de desenvolvimento.

---

## Issues

- **Título:**  
  Todas as issues devem começar com um código único, seguido de um breve título, no seguinte formato:

  ```
  CÓDIGO - breve título
  ```

  Onde o **código** é padronizado conforme o tipo da issue, sempre seguido por um número sequencial:

  | Tipo         | Prefixo | Exemplo no título da issue                |
  |--------------|---------|-------------------------------------------|
  | User Story   | USX     | US4 - Exibir progresso do usuário         |
  | Bug          | BUGX    | BUG2 - Corrigir erro de login             |
  | Documentação | DOCX    | DOC1 - Atualizar guia do usuário          |
  | Tarefa       | TASKX   | TASK2 - Atualizar dependências do projeto |
  | Teste        | TESTX   | TEST3 - Cobertura de testes no cadastro   |
  | Melhoria     | IMPX    | IMP1 - Melhorar responsividade            |

  > O **X** representa o número sequencial do tipo de issue.

- **Descrição:**  
  Deve ser detalhada o suficiente para permitir o entendimento completo da tarefa. Não há padrão fixo, mas recomenda-se incluir contexto, critérios de aceite, passos para reprodução (em bugs), etc.

---

## Branches

- **Padrão de nome:**  
  ```
  tipo/CÓDIGO
  ```
  - **tipo:** corresponde à natureza da alteração (veja tabela abaixo).
  - **CÓDIGO:** deve ser igual ao código da issue correspondente (ex: US4, BUG2).

  | Tipo   | Descrição                                               | Exemplo         |
  |--------|---------------------------------------------------------|-----------------|
  | feat   | Nova funcionalidade ou melhoria significativa           | feat/US3        |
  | bug    | Correção de bug                                         | bug/BUG2        |
  | doc    | Mudanças na documentação                                | doc/DOC1        |
  | build  | Mudanças em build, CI/CD, dependências                  | build/TASK2     |
  | chore  | Tarefas rotineiras, refatorações, pequenas manutenções  | chore/TASK2     |
  | test   | Inclusão ou ajuste de testes automatizados              | test/TEST3      |
  | style  | Ajustes de formatação/estilo sem alterar funcionalidade | style/IMP1      |

  **Exemplos:**  
  - feat/US4  
  - bug/BUG3  
  - doc/DOC2  

---

## Pull Requests (PRs)

- **Título:**  
  Deve ser igual ao título da issue relacionada, incluindo o código único.
- **Descrição:**  
  - Deve mencionar a issue relacionada (exemplo: `Closes #42`).
  - Incluir informações relevantes para o revisor entender o contexto e propósito da alteração.

---

## Commits

- **Padrão de mensagem:**  
  ```
  tipo: mensagem do commit
  ```
  - **tipo:** igual ao tipo da branch (ver tabela acima).

  **Exemplos:**  
  - feat: adiciona exibição do progresso do usuário  
  - bug: corrige erro de autenticação  
  - doc: atualiza tutorial de instalação  
  - chore: atualiza dependências do projeto

---

## Boas práticas

- Sempre relacione o PR à issue correspondente.
- Descrições detalhadas facilitam o entendimento e revisão.
- Use a tabela de tipos para padronizar as ações do repositório.
- Prefira pequenos PRs e commits bem descritos, para melhor rastreabilidade.

---