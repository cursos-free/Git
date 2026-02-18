# ⚙️ Configuração Inicial do Git

[⬅️ Voltar ao Índice](../README.md)

---

## Primeira coisa: identifique-se!

O Git precisa saber **quem** está fazendo as alterações. Configure seu nome e email:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

> ⚠️ **Importante:** Use o **mesmo email** da sua conta no GitHub/GitLab. Assim seus commits ficam vinculados ao seu perfil.

---

## Configurações recomendadas

### Definir a branch padrão como `main`

```bash
git config --global init.defaultBranch main
```

> Projetos antigos usavam `master`, mas a convenção moderna é `main`.

### Definir o editor padrão

O Git às vezes abre um editor de texto (ex: para editar mensagens de commit). Escolha o seu:

```bash
# VS Code (recomendado para iniciantes)
git config --global core.editor "code --wait"

# Nano (simples, no terminal)
git config --global core.editor "nano"

# Vim (avançado)
git config --global core.editor "vim"
```

### Habilitar cores no terminal

```bash
git config --global color.ui auto
```

---

## Verificar suas configurações

Para ver tudo que está configurado:

```bash
git config --list
```

Para ver uma configuração específica:

```bash
git config user.name
git config user.email
```

---

## Níveis de configuração

O Git tem 3 níveis de configuração:

| Nível | Flag | Abrangência | Arquivo |
|-------|------|-------------|---------|
| **Sistema** | `--system` | Todos os usuários do computador | `/etc/gitconfig` |
| **Global** | `--global` | Seu usuário (todos os projetos) | `~/.gitconfig` |
| **Local** | `--local` | Apenas o projeto atual | `.git/config` |

O nível **local** sobrescreve o **global**, que sobrescreve o **sistema**.

### Exemplo prático

Se no trabalho você usa um email diferente do pessoal:

```bash
# Configuração global (pessoal)
git config --global user.email "pessoal@email.com"

# Dentro do projeto do trabalho (local)
cd projeto-do-trabalho
git config --local user.email "trabalho@empresa.com"
```

---

## 🔑 Configurar autenticação com GitHub

Para não precisar digitar senha toda vez que fizer push:

### Via HTTPS (mais fácil)

```bash
# Ativar o credential helper para salvar a senha
git config --global credential.helper store
```

> Na primeira vez que fizer push, digite seu **token de acesso pessoal** (não a senha do GitHub). O token pode ser criado em: GitHub → Settings → Developer settings → Personal access tokens.

### Via SSH (mais seguro)

```bash
# 1. Gerar uma chave SSH
ssh-keygen -t ed25519 -C "seu@email.com"

# 2. Iniciar o agente SSH
eval "$(ssh-agent -s)"

# 3. Adicionar sua chave
ssh-add ~/.ssh/id_ed25519

# 4. Copiar a chave pública
cat ~/.ssh/id_ed25519.pub
```

Depois, adicione a chave pública no GitHub:
**GitHub → Settings → SSH and GPG keys → New SSH key**

Para testar:

```bash
ssh -T git@github.com
```

---

## 📝 Resumo das configurações essenciais

```bash
# Copie e cole tudo de uma vez (alterando nome e email):

git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global color.ui auto
```

---

[⬅️ Anterior: Instalação](01-instalacao.md) · [➡️ Próximo: Comandos Básicos](03-comandos-basicos.md)
