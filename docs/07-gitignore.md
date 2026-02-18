# 🚫 .gitignore — Ignorando Arquivos

[⬅️ Voltar ao Índice](../README.md)

---

## O que é o .gitignore?

O arquivo `.gitignore` diz ao Git **quais arquivos e pastas devem ser ignorados** — ou seja, não serão rastreados nem enviados ao repositório.

### Por que ignorar arquivos?

- 🔑 **Segurança** — Senhas, tokens, chaves de API
- 📦 **Dependências** — `node_modules/`, `venv/` (são reinstaladas via package manager)
- 🔧 **Configurações locais** — Configs do seu editor/IDE
- 📁 **Arquivos gerados** — Builds, logs, caches

---

## Criando o .gitignore

Crie um arquivo chamado `.gitignore` na **raiz** do seu projeto:

```bash
touch .gitignore
```

Edite o arquivo e adicione os padrões:

```gitignore
# Dependências
node_modules/
vendor/

# Variáveis de ambiente
.env
.env.local

# Logs
*.log

# Build
dist/
build/

# Sistema operacional
.DS_Store
Thumbs.db
```

---

## Sintaxe do .gitignore

### Padrões básicos

```gitignore
# Comentários começam com #

# Ignorar um arquivo específico
segredo.txt

# Ignorar uma pasta inteira (use / no final)
node_modules/

# Ignorar por extensão
*.log
*.tmp

# Ignorar em qualquer subpasta
**/debug.log

# Ignorar apenas na raiz
/config.local

# Negar um padrão (não ignorar)
!importante.log
```

### Exemplos de padrões

| Padrão | O que ignora |
|--------|-------------|
| `*.log` | Todos os arquivos `.log` |
| `logs/` | A pasta `logs` inteira |
| `debug.log` | Qualquer `debug.log` em qualquer pasta |
| `/debug.log` | Apenas `debug.log` na raiz |
| `**/logs/` | Qualquer pasta `logs` em qualquer nível |
| `*.py[cod]` | Arquivos `.pyc`, `.pyo`, `.pyd` |
| `doc/**/*.pdf` | PDFs dentro de `doc/` e subpastas |

---

## Templates por linguagem/framework

### JavaScript / Node.js

```gitignore
# Dependências
node_modules/

# Build
dist/
build/

# Variáveis de ambiente
.env
.env.local
.env.*.local

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# IDEs
.vscode/
.idea/

# Sistema
.DS_Store
Thumbs.db
```

### Python

```gitignore
# Ambiente virtual
venv/
env/
.venv/

# Cache
__pycache__/
*.py[cod]
*$py.class

# Distribuição
dist/
build/
*.egg-info/
*.egg

# Variáveis de ambiente
.env

# IDEs
.vscode/
.idea/
*.swp
```

### Java

```gitignore
# Build
*.class
*.jar
*.war
target/
build/

# IDEs
.idea/
*.iml
.eclipse/
.settings/

# Logs
*.log
```

### React / Next.js

```gitignore
# Dependências
node_modules/

# Build
.next/
out/
build/

# Variáveis de ambiente
.env*
!.env.example

# Misc
.DS_Store
*.pem

# Debug
npm-debug.log*
```

---

## Situações comuns

### "Adicionei ao .gitignore mas o Git ainda rastreia o arquivo!"

Se o arquivo **já foi commitado antes**, o `.gitignore` não terá efeito. Você precisa removê-lo do rastreamento:

```bash
# Remove do Git, mas mantém o arquivo no computador
git rm --cached arquivo.txt

# Para uma pasta inteira
git rm -r --cached pasta/

# Depois, commite
git commit -m "remove arquivo do rastreamento"
```

### Ignorar globalmente (para todos os projetos)

```bash
# Criar um gitignore global
git config --global core.excludesfile ~/.gitignore_global
```

Adicione nele coisas específicas do **seu ambiente** (não do projeto):

```gitignore
# ~/.gitignore_global
.DS_Store
Thumbs.db
.vscode/
.idea/
*.swp
*~
```

---

## Gerando .gitignore automaticamente

### Site: gitignore.io

Acesse [gitignore.io](https://www.toptal.com/developers/gitignore) e selecione as tecnologias do seu projeto. O site gera o `.gitignore` perfeito!

### Via linha de comando

```bash
# Exemplo: gerar para Node e VS Code
curl -sL https://www.toptal.com/developers/gitignore/api/node,vscode > .gitignore
```

### No GitHub

Ao criar um repositório no GitHub, você pode selecionar um template de `.gitignore` para a linguagem do projeto.

---

## 📋 Regras rápidas

| Quero ignorar... | Padrão |
|-------------------|--------|
| Um arquivo | `arquivo.txt` |
| Uma extensão | `*.log` |
| Uma pasta | `pasta/` |
| Tudo dentro de uma pasta | `pasta/**` |
| Exceto um arquivo | `!arquivo.txt` |
| Arquivo só na raiz | `/arquivo.txt` |
| Em qualquer subpasta | `**/arquivo.txt` |

---

[⬅️ Anterior: Resolução de Conflitos](06-conflitos.md) · [➡️ Próximo: Boas Práticas](08-boas-praticas.md)
