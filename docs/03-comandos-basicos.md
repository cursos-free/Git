# 💻 Comandos Básicos do Git

[⬅️ Voltar ao Índice](../README.md)

---

## Criando um repositório

### Iniciar um novo repositório

```bash
mkdir meu-projeto
cd meu-projeto
git init
```

> Isso cria uma pasta oculta `.git/` que armazena todo o histórico do projeto.

### Clonar um repositório existente

```bash
git clone https://github.com/usuario/repositorio.git
```

Para clonar com outro nome de pasta:

```bash
git clone https://github.com/usuario/repositorio.git minha-pasta
```

---

## O ciclo básico: add → commit → push

Esses 3 comandos são os que você vai usar **o tempo todo**:

### 1. `git status` — Ver o estado atual

```bash
git status
```

Mostra quais arquivos foram modificados, adicionados ou removidos.

```
On branch main
Changes not staged for commit:
  modified:   index.html      ← Arquivo modificado (vermelho)

Untracked files:
  style.css                   ← Arquivo novo, não rastreado (vermelho)
```

### 2. `git add` — Preparar mudanças (Staging)

```bash
# Adicionar um arquivo específico
git add index.html

# Adicionar vários arquivos
git add index.html style.css

# Adicionar TODOS os arquivos modificados
git add .

# Adicionar todos os arquivos de um tipo
git add *.js
```

> **Staging Area** é como uma "área de preparação". Você escolhe exatamente quais mudanças quer incluir no próximo commit.

### 3. `git commit` — Salvar no histórico

```bash
# Commit com mensagem inline
git commit -m "adiciona página inicial"

# Commit com mensagem mais detalhada (abre o editor)
git commit
```

> **Atalho:** Adicionar + commitar arquivos já rastreados de uma vez:
> ```bash
> git commit -am "atualiza estilos da página"
> ```
> ⚠️ Isso **não inclui** arquivos novos (untracked). Use `git add` para eles.

### 4. `git push` — Enviar para o remoto

```bash
git push origin main
```

---

## Visualizando o histórico

### `git log` — Ver histórico de commits

```bash
# Log completo
git log

# Log resumido (uma linha por commit)
git log --oneline

# Log com gráfico de branches
git log --oneline --graph --all

# Últimos 5 commits
git log -5
```

Exemplo de saída com `--oneline`:

```
a1b2c3d (HEAD -> main) adiciona formulário de contato
e4f5g6h atualiza estilos do header
i7j8k9l adiciona página inicial
m0n1o2p primeiro commit
```

### `git diff` — Ver diferenças

```bash
# Ver mudanças ainda não adicionadas ao staging
git diff

# Ver mudanças já no staging (prontas para commit)
git diff --staged

# Comparar dois commits
git diff a1b2c3d e4f5g6h
```

---

## Desfazendo coisas

### Desfazer mudanças em um arquivo (antes do add)

```bash
# Descartar mudanças de um arquivo
git checkout -- arquivo.txt

# Ou na versão mais moderna:
git restore arquivo.txt
```

### Remover do staging (depois do add, antes do commit)

```bash
# Remover um arquivo do staging
git reset HEAD arquivo.txt

# Ou na versão mais moderna:
git restore --staged arquivo.txt
```

### Desfazer o último commit (mantendo as mudanças)

```bash
git reset --soft HEAD~1
```

### Desfazer o último commit (descartando as mudanças)

```bash
git reset --hard HEAD~1
```

> ⚠️ **Cuidado com `--hard`!** Ele apaga as mudanças permanentemente.

### Alterar o último commit

```bash
# Esqueceu de adicionar um arquivo? Ou quer mudar a mensagem?
git add arquivo-esquecido.txt
git commit --amend -m "mensagem corrigida"
```

> ⚠️ Só use `--amend` em commits que **ainda não foram** enviados com push.

---

## Outros comandos úteis

### `git rm` — Remover arquivo do repositório

```bash
# Remove o arquivo do projeto e do Git
git rm arquivo.txt

# Remove do Git mas mantém o arquivo no computador
git rm --cached arquivo.txt
```

### `git mv` — Renomear/mover arquivo

```bash
git mv nome-antigo.txt nome-novo.txt
```

### `git stash` — Guardar mudanças temporariamente

```bash
# Guardar mudanças não commitadas
git stash

# Ver lista de stashes
git stash list

# Recuperar as mudanças guardadas
git stash pop

# Recuperar sem remover da lista
git stash apply
```

> Útil quando você precisa trocar de branch mas não quer commitar um trabalho incompleto.

---

## 📋 Cola Rápida

| Comando | O que faz |
|---------|-----------|
| `git init` | Inicia um novo repositório |
| `git clone <url>` | Clona um repositório existente |
| `git status` | Mostra o estado dos arquivos |
| `git add <arquivo>` | Adiciona ao staging |
| `git add .` | Adiciona tudo ao staging |
| `git commit -m "msg"` | Cria um commit |
| `git push` | Envia para o remoto |
| `git pull` | Baixa do remoto |
| `git log --oneline` | Histórico resumido |
| `git diff` | Mostra diferenças |
| `git restore <arquivo>` | Desfaz mudanças |
| `git stash` | Guarda mudanças temporárias |

---

[⬅️ Anterior: Configuração](02-configuracao.md) · [➡️ Próximo: Branches](04-branches.md)
