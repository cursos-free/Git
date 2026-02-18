# 🌿 Branches (Ramificações)

[⬅️ Voltar ao Índice](../README.md)

---

## O que são Branches?

Branches são **ramificações** do código. Imagine uma árvore:

```
main ────●────●────●────●────●────●
                    \              /
feature              ●────●────●
```

- A branch `main` é o **tronco principal**
- Você cria uma branch `feature` para trabalhar em algo novo
- Quando termina, **junta (merge)** de volta na `main`

### Por que usar branches?

- ✅ Desenvolver funcionalidades sem afetar o código principal
- ✅ Várias pessoas trabalhando em paralelo
- ✅ Testar ideias sem risco
- ✅ Organizar o trabalho

---

## Comandos de Branch

### Listar branches

```bash
# Listar branches locais
git branch

# Listar branches remotas
git branch -r

# Listar todas (locais + remotas)
git branch -a
```

A branch com `*` é a branch atual:

```
* main
  feature/login
  bugfix/header
```

### Criar uma nova branch

```bash
# Criar branch (sem mudar para ela)
git branch minha-branch

# Criar e já mudar para ela (recomendado)
git checkout -b minha-branch

# Ou na versão mais moderna:
git switch -c minha-branch
```

### Mudar de branch

```bash
# Forma clássica
git checkout minha-branch

# Forma moderna
git switch minha-branch
```

> ⚠️ **Antes de mudar de branch**, faça commit ou stash das suas mudanças!

### Renomear uma branch

```bash
# Renomear a branch atual
git branch -m novo-nome

# Renomear outra branch
git branch -m nome-antigo novo-nome
```

### Deletar uma branch

```bash
# Deletar branch local (já mergeada)
git branch -d minha-branch

# Forçar deleção (mesmo sem merge)
git branch -D minha-branch

# Deletar branch remota
git push origin --delete minha-branch
```

---

## Merge: Juntando branches

Quando sua feature está pronta, você faz o **merge** na branch principal:

```bash
# 1. Vá para a branch que vai RECEBER as mudanças
git checkout main

# 2. Faça o merge da branch com as mudanças
git merge minha-feature
```

### Tipos de Merge

#### Fast-forward (avanço rápido)

Quando a `main` não teve novos commits desde que a branch foi criada:

```
Antes:
main ────●────●
                \
feature          ●────●

Depois (fast-forward):
main ────●────●────●────●
```

#### Merge commit (3-way merge)

Quando ambas as branches tiveram novos commits:

```
Antes:
main ────●────●────●
                \
feature          ●────●

Depois:
main ────●────●────●────M  ← commit de merge
                \       /
feature          ●────●
```

---

## Rebase (conceito avançado)

O `rebase` é uma alternativa ao merge que **reescreve o histórico**:

```bash
# Estando na branch feature
git rebase main
```

```
Antes:
main ────●────●────●
                \
feature          ●────●

Depois do rebase:
main ────●────●────●
                     \
feature               ●────●
```

### Merge vs Rebase

| | Merge | Rebase |
|---|-------|--------|
| **Histórico** | Preserva histórico real | Histórico linear e limpo |
| **Segurança** | Seguro | Pode causar problemas se usado errado |
| **Quando usar** | Branch compartilhada | Branch local/pessoal |

> 💡 **Regra de ouro:** Nunca faça rebase em branches que outras pessoas estão usando!

---

## Fluxo de trabalho com branches

### Exemplo prático completo

```bash
# 1. Certifique-se de estar na main atualizada
git checkout main
git pull origin main

# 2. Crie uma branch para a nova funcionalidade
git checkout -b feature/pagina-contato

# 3. Trabalhe nos seus arquivos...
#    (edite, crie, delete arquivos)

# 4. Adicione e commite suas mudanças
git add .
git commit -m "adiciona página de contato"

# 5. (Opcional) Mantenha sua branch atualizada com a main
git checkout main
git pull origin main
git checkout feature/pagina-contato
git merge main

# 6. Envie sua branch para o remoto
git push origin feature/pagina-contato

# 7. Abra um Pull Request no GitHub (veja o guia de GitHub)

# 8. Após aprovação e merge, delete a branch
git checkout main
git pull origin main
git branch -d feature/pagina-contato
```

---

## 📋 Convenções de nomeação de branches

| Prefixo | Uso | Exemplo |
|---------|-----|---------|
| `feature/` | Nova funcionalidade | `feature/login` |
| `bugfix/` | Correção de bug | `bugfix/botao-quebrado` |
| `hotfix/` | Correção urgente em produção | `hotfix/crash-login` |
| `docs/` | Documentação | `docs/readme-atualizado` |
| `refactor/` | Refatoração de código | `refactor/componente-header` |

> **Dica:** Use letras minúsculas com hífens para separar palavras.

---

[⬅️ Anterior: Comandos Básicos](03-comandos-basicos.md) · [➡️ Próximo: GitHub](05-github.md)
