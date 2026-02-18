# ⚔️ Resolução de Conflitos

[⬅️ Voltar ao Índice](../README.md)

---

## O que é um conflito?

Um **conflito** acontece quando duas pessoas (ou duas branches) alteram a **mesma parte** de um arquivo e o Git não sabe qual versão manter.

```
Branch main:    "O céu é azul"
Branch feature: "O céu é verde"

Git: "🤷 Qual das duas eu mantenho?"  →  CONFLITO!
```

> **Não tenha medo de conflitos!** Eles são normais e fáceis de resolver.

---

## Quando conflitos acontecem?

- Ao fazer `git merge`
- Ao fazer `git pull`
- Ao fazer `git rebase`

---

## Como um conflito aparece?

Ao tentar fazer merge e houver conflito:

```bash
$ git merge feature/login
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

O `git status` mostra os arquivos com conflito:

```bash
$ git status
Unmerged paths:
  both modified:   index.html
```

---

## Anatomia de um conflito

Quando você abre o arquivo conflitante, verá algo assim:

```html
<h1>Meu Site</h1>

<<<<<<< HEAD
<p>Bem-vindo ao site!</p>
=======
<p>Olá! Seja bem-vindo!</p>
>>>>>>> feature/login
```

### Entendendo as marcações:

```
<<<<<<< HEAD
  (suas mudanças - branch atual)
=======
  (mudanças da outra branch)
>>>>>>> feature/login
```

| Marcação | Significado |
|----------|-------------|
| `<<<<<<< HEAD` | Início do conflito — código da branch **atual** |
| `=======` | Separador entre as duas versões |
| `>>>>>>> branch` | Fim do conflito — código da **outra branch** |

---

## Como resolver um conflito

### Passo a passo:

#### 1. Identifique os arquivos com conflito

```bash
git status
```

#### 2. Abra o arquivo e escolha qual versão manter

Você tem 4 opções:

**Opção A — Manter SUAS mudanças:**
```html
<p>Bem-vindo ao site!</p>
```

**Opção B — Manter as mudanças da OUTRA branch:**
```html
<p>Olá! Seja bem-vindo!</p>
```

**Opção C — Combinar as duas versões:**
```html
<p>Olá! Bem-vindo ao site!</p>
```

**Opção D — Escrever algo totalmente novo:**
```html
<p>Bem-vindo à nossa plataforma!</p>
```

> ⚠️ **Remova TODAS as marcações** (`<<<<<<<`, `=======`, `>>>>>>>`)! Se esquecê-las, o código vai quebrar.

#### 3. Salve o arquivo

#### 4. Adicione e commite

```bash
git add index.html
git commit -m "resolve conflito no index.html"
```

---

## Resolvendo conflitos no VS Code

O VS Code facilita muito a resolução de conflitos! Ele mostra botões acima do conflito:

```
Accept Current Change  |  Accept Incoming Change  |  Accept Both Changes  |  Compare Changes
```

- **Accept Current Change** → Mantém suas mudanças (HEAD)
- **Accept Incoming Change** → Mantém as mudanças da outra branch
- **Accept Both Changes** → Mantém as duas versões
- **Compare Changes** → Abre uma comparação lado a lado

> **Dica:** Instale a extensão **GitLens** no VS Code para uma experiência ainda melhor!

---

## Cancelando um merge com conflito

Se você se perdeu e quer recomeçar:

```bash
git merge --abort
```

Isso volta tudo ao estado antes do merge.

---

## Prevenindo conflitos

### Dicas para evitar conflitos:

1. **📥 Faça `pull` frequentemente** — Mantenha sua branch atualizada
2. **✂️ Faça commits pequenos** — Menos mudanças = menos conflitos
3. **💬 Comunique-se com o time** — Saiba quem está mexendo em qual arquivo
4. **🌿 Use branches curtas** — Quanto mais tempo a branch vive, mais conflitos
5. **📁 Organize o código** — Arquivos grandes = mais chance de conflito

### Mantendo sua branch atualizada:

```bash
# Método 1: merge
git checkout feature/minha-feature
git merge main

# Método 2: rebase (histórico mais limpo)
git checkout feature/minha-feature
git rebase main
```

---

## Exemplo prático completo

```bash
# Situação: você está na feature/login e quer fazer merge na main

# 1. Atualize a main
git checkout main
git pull origin main

# 2. Volte para sua branch e traga as mudanças da main
git checkout feature/login
git merge main

# 3. CONFLITO! O Git avisa quais arquivos tem conflito
# Abra os arquivos, resolva os conflitos

# 4. Após resolver todos os conflitos:
git add .
git commit -m "resolve conflitos com a main"

# 5. Agora sim, pode fazer merge na main
git checkout main
git merge feature/login
git push origin main
```

---

## 📋 Cola Rápida

| Situação | Comando |
|----------|---------|
| Ver arquivos com conflito | `git status` |
| Cancelar merge | `git merge --abort` |
| Após resolver conflitos | `git add . && git commit` |
| Cancelar rebase | `git rebase --abort` |

---

[⬅️ Anterior: GitHub](05-github.md) · [➡️ Próximo: .gitignore](07-gitignore.md)
