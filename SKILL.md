---
name: git-commit
description: Realiza commits no Git seguindo o padrão Conventional Commits. Use quando o usuário pedir para commitar, salvar alterações no git, ou registrar mudanças no repositório.
---

# Git Commit

Realiza commits no Git com mensagens semânticas no padrão Conventional Commits.

## Quando usar

- O usuário escrever `skill:git-commit` ou `/skill:git-commit`
- O usuário pedir "commit", "commitar", "salvar no git", "registrar mudanças"
- Antes de finalizar uma tarefa que alterou arquivos versionados
- Quando o usuário quer versionar alterações de forma organizada

## Passos para Commit

1. **Verifique o estado do repositório:**

   ```bash
   git status
   ```

2. **Analise as alterações (se houver):**

   ```bash
   git diff --cached          # mudanças já staged
   git diff                   # mudanças unstaged
   ```

3. **Adicione os arquivos ao stage:**

   ```bash
   git add .
   ```

4. **Gere a mensagem de commit no padrão Conventional Commits:**

   Formato: `<tipo>(<escopo opcional>): <descrição em português ou inglês>`

   **Tipos disponíveis:**
   - `feat:` — nova funcionalidade
   - `fix:` — correção de bug
   - `docs:` — documentação
   - `style:` — formatação, semicolons, etc. (não afeta código)
   - `refactor:` — refatoração de código
   - `perf:` — melhoria de performance
   - `test:` — adição/ajuste de testes
   - `chore:` — tarefas de build, config, dependências
   - `ci:` — mudanças em CI/CD
   - `build:` — mudanças que afetam o build
   - `revert:` — reverte um commit anterior

   **Exemplos:**
   - `feat(auth): adiciona validação de token JWT`
   - `fix(api): corrige retorno 500 no endpoint de usuários`
   - `docs(readme): atualiza instruções de instalação`
   - `refactor(utils): simplifica função de parse de data`
   - `chore(deps): atualiza dependências de desenvolvimento`

5. **Consulte o usuário com `ask_user_question`:**

   Após gerar a mensagem de commit, utilize `ask_user_question` para confirmar com o usuário, oferecendo 2-4 opções como:

   | Opção | Descrição |
   |-------|-----------|
   | **Sim, commitar** | Prosseguir com o commit usando a mensagem gerada |
   | **Modificar mensagem** | O usuário quer ajustar a mensagem antes de commitar |
   | **Cancelar** | Não realizar o commit agora |

   Aguardar a resposta antes de executar `git commit`.

6. **Execute o commit:**

   ```bash
   git commit -m "<mensagem>"
   ```

7. **Exiba o resumo do commit:**

   ```bash
   git log --oneline -1
   ```

## Diretrizes

- **Sempre usar `ask_user_question` para consultar o usuário antes de realizar o commit**
- Usar `ask_user_question` com opções claras para confirmar o commit
- Aguardar a resposta do `ask_user_question` antes de executar `git commit`
- **Toda a descrição do commit em minúsculas, em português** — a descrição após o `tipo(escopo):` deve ser escrita inteiramente em minúsculas (exceto nomes próprios, siglas ou referências a identificadores que preservem caixa original). Exemplo: ✅ `feat(auth): adiciona validação de token jwt` | ❌ ~~`feat(auth): Adiciona validação de token JWT`~~
- **Nomes dos arquivos manter o formato original**
- **Sempre execute `git status` primeiro** para identificar os arquivo modificados
- **Analise os arquivos modificados** para determinar o tipo de commit adequado
- **Use `git add .` para adicionar todos os arquivos modificados** (exceto arquivos de build, cache ou secrets como `.env`, `node_modules/`, `dist/`, etc.)
- **Se houver múltiplas mudanças não relacionadas**, agrupe em um único commit com a descrição mais relevante
- **Mensagens de commit NÃO devem conter emojis** — usar apenas texto simples no formato Conventional Commits. Exemplo: ✅ `chore(get-pi-package): revisa pi-lean-ctx como instalado` | ❌ ~~`chore(get-pi-package): revisa pi-lean-ctx como ⚡ Instalado`~~
