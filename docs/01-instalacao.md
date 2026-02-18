# 📥 Instalação do Git

[⬅️ Voltar ao Índice](../README.md)

---

## Windows

### Opção 1: Instalador oficial (Recomendado)

1. Acesse [git-scm.com/download/win](https://git-scm.com/download/win)
2. Baixe o instalador e execute
3. Nas opções de instalação, mantenha as configurações padrão
4. Finalize a instalação

> **Dica:** O instalador inclui o **Git Bash**, um terminal que simula o terminal Linux no Windows. É muito útil!

### Opção 2: Via Winget (Windows 10/11)

```powershell
winget install --id Git.Git -e --source winget
```

### Opção 3: Via Chocolatey

```powershell
choco install git
```

---

## macOS

### Opção 1: Via Homebrew (Recomendado)

```bash
brew install git
```

> Se não tem o Homebrew instalado, acesse [brew.sh](https://brew.sh) primeiro.

### Opção 2: Xcode Command Line Tools

```bash
xcode-select --install
```

### Opção 3: Instalador oficial

Acesse [git-scm.com/download/mac](https://git-scm.com/download/mac)

---

## Linux

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install git
```

### Fedora

```bash
sudo dnf install git
```

### Arch Linux

```bash
sudo pacman -S git
```

---

## ✅ Verificando a instalação

Após instalar, abra o terminal e rode:

```bash
git --version
```

Você deve ver algo como:

```
git version 2.43.0
```

Se aparecer a versão, o Git está instalado corretamente! 🎉

---

## 💡 Qual terminal usar?

| Sistema | Terminal Recomendado |
|---------|---------------------|
| Windows | **Git Bash** (vem com o Git) ou **Windows Terminal** |
| macOS | **Terminal** nativo ou **iTerm2** |
| Linux | O terminal padrão da sua distro |

> **Dica para Windows:** O Git Bash permite usar os mesmos comandos que no Linux/macOS. É a melhor opção para iniciantes no Windows.

---

[➡️ Próximo: Configuração Inicial](02-configuracao.md)
