# 🐙 GitHub — Repositórios Remotos

[⬅️ Voltar ao Índice](../README.md)

---

## O que é GitHub?

**GitHub** é uma plataforma online que hospeda repositórios Git. Pense assim:

- **Git** = a ferramenta no seu computador
- **GitHub** = a "nuvem" onde você guarda e compartilha o código

> Existem alternativas como **GitLab** e **Bitbucket**, mas o GitHub é o mais popular.

---

## Criando sua conta no GitHub

1. Acesse [github.com](https://github.com)
2. Clique em **Sign up**
3. Preencha seu nome de usuário, email e senha
4. Pronto! 🎉

> **Dica:** Escolha um nome de usuário profissional — ele será seu "cartão de visitas" como dev.

---

## Criando um repositório no GitHub

### Pelo site:

1. Clique no `+` no canto superior direito → **New repository**
2. Defina:
   - **Nome** do repositório
   - **Descrição** (opcional, mas recomendado)
   - **Público** ou **Privado**
   - ✅ Marque "Add a README file" (se for um projeto novo)
3. Clique em **Create repository**

### Conectando um projeto local ao GitHub:

```bash
# Se você JÁ tem um projeto local com git init
git remote add origin https://github.com/seu-usuario/seu-repo.git
git branch -M main
git push -u origin main
```

### Clonando um repositório do GitHub:

```bash
git clone https://github.com/usuario/repositorio.git
cd repositorio
```

---

## Repositórios Remotos

### Ver repositórios remotos configurados

```bash
git remote -v
```

Saída típica:

```
origin  https://github.com/usuario/repo.git (fetch)
origin  https://github.com/usuario/repo.git (push)
```

### Adicionar um remoto

```bash
git remote add origin https://github.com/usuario/repo.git
```

### Remover um remoto

```bash
git remote remove origin
```

### Alterar URL do remoto

```bash
git remote set-url origin https://github.com/usuario/novo-repo.git
```

---

## Push, Pull e Fetch

### `git push` — Enviar mudanças

```bash
# Primeiro push (define upstream)
git push -u origin main

# Pushes seguintes
git push
```

### `git pull` — Baixar e integrar mudanças

```bash
git pull origin main

# Ou, se já configurou o upstream:
git pull
```

> `git pull` = `git fetch` + `git merge`

### `git fetch` — Baixar sem integrar

```bash
# Baixa as mudanças, mas NÃO aplica no seu código
git fetch origin

# Depois você pode ver o que mudou
git log origin/main --oneline

# E decidir se quer fazer merge
git merge origin/main
```

> **Quando usar fetch?** Quando quer verificar o que mudou antes de aplicar.

---

## Pull Requests (PRs)

Pull Request é como você propõe mudanças no código de um projeto.

### Fluxo de um Pull Request:

```
1. Crie uma branch      →  git checkout -b feature/minha-feature
2. Faça suas mudanças    →  git add . && git commit -m "..."
3. Envie a branch        →  git push origin feature/minha-feature
4. Abra o PR no GitHub   →  Compare & Pull Request
5. Revisão de código     →  Colegas revisam suas mudanças
6. Merge                 →  Após aprovação, faz merge na main
```

### Abrindo um Pull Request:

1. Vá ao repositório no GitHub
2. Clique na aba **Pull Requests**
3. Clique em **New Pull Request**
4. Selecione a branch de origem e destino
5. Adicione um **título** e **descrição** clara
6. Clique em **Create Pull Request**

### Boas práticas em PRs:

- 📝 Descreva **o que** foi feito e **por quê**
- 📸 Inclua prints/GIFs se for algo visual
- 🔗 Referencie a issue relacionada (ex: `Closes #42`)
- ✂️ Mantenha PRs **pequenos e focados**

---

## Fork

**Fork** é uma cópia de um repositório na sua conta. Usado para contribuir em projetos de terceiros.

### Fluxo de contribuição com Fork:

```bash
# 1. Faça o Fork pelo site do GitHub (botão "Fork")

# 2. Clone o SEU fork
git clone https://github.com/SEU-USUARIO/projeto.git
cd projeto

# 3. Adicione o repo original como "upstream"
git remote add upstream https://github.com/DONO-ORIGINAL/projeto.git

# 4. Mantenha seu fork atualizado
git fetch upstream
git checkout main
git merge upstream/main

# 5. Crie uma branch, faça mudanças e abra um PR
git checkout -b minha-contribuicao
# ... faça suas mudanças ...
git push origin minha-contribuicao
# Abra o PR do SEU fork para o repo original
```

---

## Issues

Issues são usadas para **reportar bugs, pedir funcionalidades ou discutir ideias**.

### Criando uma issue:

1. Vá na aba **Issues** do repositório
2. Clique em **New Issue**
3. Adicione um título claro e descrição detalhada
4. Adicione **labels** (bug, enhancement, question, etc.)
5. Clique em **Submit new issue**

### Dicas para boas issues:

- 🐛 **Bug:** Descreva passos para reproduzir, comportamento esperado vs atual
- ✨ **Feature:** Explique o problema que a feature resolve
- 📋 Use **templates** quando disponíveis

---

## GitHub Pages (bônus!)

Hospede sites estáticos gratuitamente:

1. Vá em **Settings → Pages**
2. Em "Source", selecione a branch e pasta
3. Seu site estará em `https://seu-usuario.github.io/seu-repo`

---

## 📋 Cola Rápida

| Comando | O que faz |
|---------|-----------|
| `git clone <url>` | Clona um repositório |
| `git remote -v` | Mostra repositórios remotos |
| `git push` | Envia commits para o remoto |
| `git pull` | Baixa e integra mudanças |
| `git fetch` | Baixa sem integrar |
| `git remote add origin <url>` | Conecta a um remoto |

---

[⬅️ Anterior: Branches](04-branches.md) · [➡️ Próximo: Resolução de Conflitos](06-conflitos.md)
