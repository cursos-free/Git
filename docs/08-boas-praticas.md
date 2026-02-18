# ✅ Boas Práticas com Git

[⬅️ Voltar ao Índice](../README.md)

---

## Mensagens de Commit

A mensagem de commit é como uma "nota" explicando o que você fez. Boas mensagens tornam o histórico **legível e útil**.

### ❌ Mensagens ruins

```
git commit -m "fix"
git commit -m "alterações"
git commit -m "asdfgh"
git commit -m "WIP"
git commit -m "commit"
```

### ✅ Mensagens boas

```
git commit -m "corrige validação do formulário de login"
git commit -m "adiciona página de cadastro de usuário"
git commit -m "remove dependência não utilizada do lodash"
git commit -m "atualiza README com instruções de instalação"
```

### Padrão Conventional Commits

Um padrão muito usado na indústria:

```
<tipo>: <descrição>
```

| Tipo | Quando usar | Exemplo |
|------|------------|---------|
| `feat` | Nova funcionalidade | `feat: adiciona filtro de busca` |
| `fix` | Correção de bug | `fix: corrige erro no cálculo do frete` |
| `docs` | Documentação | `docs: atualiza guia de contribuição` |
| `style` | Formatação (sem mudar lógica) | `style: ajusta indentação do CSS` |
| `refactor` | Refatoração | `refactor: simplifica função de autenticação` |
| `test` | Testes | `test: adiciona testes para o módulo de pagamento` |
| `chore` | Tarefas gerais | `chore: atualiza dependências` |

### Dicas para boas mensagens:

- 📝 Use o **imperativo**: "adiciona" em vez de "adicionei" ou "adicionando"
- 📏 Máximo de **50 caracteres** na primeira linha
- 🔤 Comece com letra **minúscula**
- 🚫 Não termine com **ponto final**
- 💡 Se precisa explicar mais, use o corpo do commit:

```bash
git commit -m "feat: adiciona sistema de notificações" -m "
- Notificações por email
- Notificações push no navegador
- Configuração de preferências do usuário
"
```

---

## Frequência de Commits

### ❌ Evite

- Commitar o projeto inteiro de uma vez
- Esperar dias para fazer um commit
- Misturar mudanças não relacionadas no mesmo commit

### ✅ Faça

- **Commits pequenos e frequentes**
- Cada commit deve representar **uma mudança lógica**
- Commits que podem ser revertidos independentemente

### Exemplo prático:

```bash
# Em vez de um commit gigante:
# ❌ git commit -m "adiciona login, cadastro e dashboard"

# Faça commits separados:
# ✅
git commit -m "feat: adiciona formulário de login"
git commit -m "feat: adiciona página de cadastro"
git commit -m "feat: adiciona layout do dashboard"
```

---

## Fluxo de Trabalho (Git Flow simplificado)

### Branches principais:

```
main ─────────────────────────────────────────────►  (produção)
  │
  └── develop ────────────────────────────────────►  (desenvolvimento)
          │                    │
          ├── feature/login    │
          │   └── merge ───────┤
          │                    │
          └── feature/cadastro │
              └── merge ───────┘
```

### Para projetos simples (recomendado para iniciantes):

```
main ────────────────────────────────────►  (código estável)
  │              │
  ├── feature/X  │
  │   └── PR ────┤
  │              │
  └── fix/Y      │
      └── PR ────┘
```

1. `main` sempre tem código **funcional**
2. Crie **branches** para cada tarefa
3. Abra **Pull Requests** para revisar
4. Faça **merge** na `main` após aprovação

---

## Organize seu repositório

### Estrutura recomendada:

```
meu-projeto/
├── .gitignore          ← Arquivos ignorados
├── README.md           ← Documentação principal
├── LICENSE             ← Licença do projeto
├── src/                ← Código-fonte
├── tests/              ← Testes
├── docs/               ← Documentação adicional
└── .github/            ← Configurações do GitHub
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
```

### README.md essencial:

Todo projeto deveria ter um README com:

- 📌 **Nome e descrição** do projeto
- 🚀 **Como instalar** e rodar
- 📖 **Como usar** (exemplos)
- 🤝 **Como contribuir**
- 📜 **Licença**

---

## Segurança

### NUNCA commite:

- 🔑 Senhas e tokens
- 🗝️ Chaves de API
- 📋 Credenciais de banco de dados
- 🔐 Chaves SSH privadas
- 📁 Arquivos `.env` com dados sensíveis

### Se commitou algo sensível por acidente:

```bash
# Remover do histórico (cuidado!)
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch arquivo-sensivel.txt' \
  --prune-empty --tag-name-filter cat -- --all

# Forçar push (sobrescreve o histórico remoto)
git push origin --force --all
```

> ⚠️ **Importante:** Mesmo após remover, considere a credencial **comprometida**. Troque senhas e regenere tokens imediatamente.

### Use variáveis de ambiente:

```bash
# .env (ignorado pelo Git)
DB_PASSWORD=minha-senha-secreta
API_KEY=abc123

# .env.example (commitado, sem dados reais)
DB_PASSWORD=
API_KEY=
```

---

## Dicas do dia a dia

### 1. Sempre faça `pull` antes de `push`

```bash
git pull origin main
# resolve conflitos se necessário
git push origin main
```

### 2. Use aliases para comandos frequentes

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all"
```

Agora você pode usar:

```bash
git st        # em vez de git status
git co main   # em vez de git checkout main
git lg        # log bonitinho
```

### 3. Revise antes de commitar

```bash
# Veja o que vai no commit
git diff --staged

# Ou use o modo interativo
git add -p
```

### 4. Não force push na main

```bash
# ❌ NUNCA faça isso na main
git push --force origin main

# ✅ Se precisar forçar, use force-with-lease
git push --force-with-lease origin minha-branch
```

### 5. Mantenha o histórico limpo

```bash
# Antes de abrir PR, organize seus commits
git rebase -i HEAD~3  # reorganiza os últimos 3 commits
```

---

## Checklist antes de cada push

- [ ] Rodei os testes?
- [ ] O código compila/executa sem erros?
- [ ] Minhas mensagens de commit são claras?
- [ ] Não estou commitando arquivos sensíveis?
- [ ] O `.gitignore` está configurado?
- [ ] Fiz pull da branch principal?

---

## 📚 Recursos para continuar aprendendo

| Recurso | Link |
|---------|------|
| Documentação oficial | [git-scm.com/doc](https://git-scm.com/doc) |
| Git interativo (jogo) | [learngitbranching.js.org](https://learngitbranching.js.org/?locale=pt_BR) |
| GitHub Skills | [skills.github.com](https://skills.github.com) |
| Oh Shit, Git!?! | [ohshitgit.com](https://ohshitgit.com/pt_BR) |
| Conventional Commits | [conventionalcommits.org](https://www.conventionalcommits.org/pt-br/) |

---

[⬅️ Anterior: .gitignore](07-gitignore.md) · [⬅️ Voltar ao Índice](../README.md)
