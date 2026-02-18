# 🚀 Guia Completo de Git para Iniciantes

> Um guia prático e direto ao ponto para quem está começando na programação e quer dominar o Git.

<p align="center">
  <img src="https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png" alt="Git Logo" width="300">
</p>

---

## 📋 Índice

| # | Tópico | Descrição |
|---|--------|-----------|
| 1 | [O que é Git?](#-o-que-é-git) | Entenda o conceito de controle de versão |
| 2 | [Instalação](docs/01-instalacao.md) | Como instalar o Git no seu sistema |
| 3 | [Configuração Inicial](docs/02-configuracao.md) | Primeiros passos após a instalação |
| 4 | [Comandos Básicos](docs/03-comandos-basicos.md) | Os comandos do dia a dia |
| 5 | [Branches](docs/04-branches.md) | Trabalhando com ramificações |
| 6 | [GitHub](docs/05-github.md) | Usando repositórios remotos |
| 7 | [Resolução de Conflitos](docs/06-conflitos.md) | Como resolver conflitos de merge |
| 8 | [.gitignore](docs/07-gitignore.md) | Ignorando arquivos no repositório |
| 9 | [Boas Práticas](docs/08-boas-praticas.md) | Dicas para um fluxo de trabalho profissional |

---

## 🤔 O que é Git?

**Git** é um **sistema de controle de versão** — pense nele como um "Ctrl+Z" superpotente para seus projetos.

### Sem Git:
```
projeto-final.zip
projeto-final-v2.zip
projeto-final-v2-corrigido.zip
projeto-final-AGORA-VAI.zip
projeto-final-ESSE-É-O-CERTO.zip
```

### Com Git:
```
projeto/
  └── Todo o histórico salvo automaticamente, organizado e acessível ✅
```

### Por que usar Git?

- **📜 Histórico completo** — Veja tudo que foi alterado, quando e por quem
- **🔄 Desfazer erros** — Volte para qualquer versão anterior do código
- **👥 Trabalho em equipe** — Várias pessoas editando o mesmo projeto sem conflito
- **🌿 Branches** — Teste funcionalidades novas sem bagunçar o código principal
- **☁️ Backup na nuvem** — Com GitHub/GitLab, seu código fica seguro online

---

## 🗺️ Fluxo Básico do Git (Visão Geral)

```
  Área de Trabalho          Staging Area            Repositório Local         Repositório Remoto
  (Working Directory)       (Index)                 (Local Repo)              (GitHub/GitLab)
        │                       │                         │                         │
        │   git add ──────►     │                         │                         │
        │                       │   git commit ──────►    │                         │
        │                       │                         │   git push ──────►      │
        │                       │                         │                         │
        │                       │                         │   ◄────── git pull      │
        │                       │                         │                         │
```

1. Você **edita** seus arquivos (Working Directory)
2. Usa `git add` para **preparar** as mudanças (Staging Area)
3. Usa `git commit` para **salvar** no histórico local
4. Usa `git push` para **enviar** para o repositório remoto (GitHub)

---

## 🏁 Início Rápido

Se você quer começar **agora mesmo**, siga esses passos:

```bash
# 1. Instale o Git (veja o guia de instalação para seu sistema)

# 2. Configure seu nome e email
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

# 3. Crie um novo projeto
mkdir meu-projeto
cd meu-projeto
git init

# 4. Crie um arquivo e faça seu primeiro commit
echo "# Meu Projeto" > README.md
git add README.md
git commit -m "primeiro commit"

# 5. (Opcional) Envie para o GitHub
git remote add origin https://github.com/seu-usuario/meu-projeto.git
git push -u origin main
```

---

## 📚 Comece a Estudar

Siga os guias na ordem para um aprendizado progressivo:

1. 📥 [Instalação](docs/01-instalacao.md) — Instale o Git no seu computador
2. ⚙️ [Configuração Inicial](docs/02-configuracao.md) — Configure antes de começar
3. 💻 [Comandos Básicos](docs/03-comandos-basicos.md) — Aprenda os comandos essenciais
4. 🌿 [Branches](docs/04-branches.md) — Entenda ramificações
5. 🐙 [GitHub](docs/05-github.md) — Trabalhe com repositórios remotos
6. ⚔️ [Resolução de Conflitos](docs/06-conflitos.md) — Lide com conflitos de código
7. 🚫 [.gitignore](docs/07-gitignore.md) — Saiba o que não versionar
8. ✅ [Boas Práticas](docs/08-boas-praticas.md) — Dicas profissionais

---

## 🤝 Contribuindo

Encontrou um erro ou quer melhorar o guia? Contribuições são super bem-vindas!

1. Faça um **fork** do projeto
2. Crie uma **branch** para sua alteração (`git checkout -b melhoria/minha-alteracao`)
3. Faça o **commit** (`git commit -m 'Adiciona explicação sobre X'`)
4. Faça o **push** (`git push origin melhoria/minha-alteracao`)
5. Abra um **Pull Request**

---

## ⭐ Gostou?

Se este guia te ajudou, deixe uma ⭐ no repositório! Isso ajuda mais pessoas a encontrarem este conteúdo.

---

<p align="center">
  Feito com ❤️ para a comunidade dev brasileira
</p>