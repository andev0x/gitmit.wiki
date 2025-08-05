<div align="center">
  <img src="https://raw.githubusercontent.com/andev0x/gitmit/refs/heads/main/assets/p1.png" alt="Gitmit" width="600"/>


[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://golang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Go Report Card](https://goreportcard.com/badge/github.com/andev0x/gitmit)](https://goreportcard.com/report/github.com/andev0x/gitmit)

</div>

# 🧠 Welcome to Gitmit Wiki

Gitmit is a lightweight command-line tool that analyzes your staged Git changes and suggests professional, structured commit messages following the [Conventional Commits](https://www.conventionalcommits.org) specification.

> ✨ Whether you're a solo developer or part of a team, Gitmit helps you commit with clarity, consistency, and confidence.

---

## 📚 Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Basic Usage](#basic-usage)
4. [Interactive Mode](#interactive-mode)
5. [Command Line Options](#command-line-options)
6. [Advanced Features](#advanced-features)
7. [Troubleshooting](#troubleshooting)
8. [Development & Contributing](#development--contributing)
9. [License & Credits](#license--credits)

---

## 🧭 Introduction

**Gitmit** analyzes your Git staged changes and generates commit message suggestions that follow the **Conventional Commits** standard (e.g., `feat:`, `fix:`, `refactor:`).

Key Benefits:

- ✅ Eliminates writer’s block when committing
- ✅ Enforces consistency across your commit history
- ✅ Works entirely offline with privacy in mind

---

## ⚙️ Installation

### Using Go
```bash
go install github.com/andev0x/gitmit@latest
```

### From Source
```bash
git clone https://github.com/andev0x/gitmit.git
cd gitmit
go build -o gitmit
sudo mv gitmit /usr/local/bin/
```

### Pre-built Binaries

Visit the [Releases](https://github.com/andev0x/gitmit/releases) page to download binaries for Linux, macOS, and Windows.

---

## 🚀 Basic Usage

1. Stage your changes:
```bash
git add .
```

2. Run Gitmit:
```bash
gitmit
```

3. Review the suggested commit message. You can accept, edit, or generate a new one interactively.

---

## 🧑‍💻 Interactive Mode

Gitmit provides an **interactive interface** that allows you to:

- Accept the suggested message
- Edit it inline
- Rerun analysis for alternate suggestions
- Abort the commit if needed

Explore the full interaction flow in the [Interactive Guide](../GUIDE.md#interactive-interface).

---

## 🛠️ Command Line Options

| Option         | Description                            |
|----------------|----------------------------------------|
| `--help`       | Show help information                  |
| `--version`    | Show the current version               |
| `--dry-run`    | Preview the suggested commit message   |
| `--verbose`    | Display full internal analysis details |

Example:
```bash
gitmit --dry-run --verbose
```

---

## 🧠 Advanced Features

- 🔍 **Diff Analysis**: Parses your actual changes, not just filenames
- 🧭 **Scope Detection**: Automatically infers affected scope/module
- 📋 **Fallback Suggestions**: Provides general templates if context is unclear
- 🧩 **Offline Mode**: All operations run locally for speed and privacy

---

## 🧩 Troubleshooting

Having issues using Gitmit? Check out the [Troubleshooting Guide](../GUIDE.md#troubleshooting) to solve:

- Missing suggestions
- Incorrect diff analysis
- Shell compatibility issues (e.g., zsh, fish)
- Installation errors

---

## 🤝 Development & Contributing

We welcome your contributions!

### Local Development Setup
```bash
git clone https://github.com/andev0x/gitmit.git
cd gitmit
go mod download
go test ./...
go build -o gitmit
./gitmit --help
```

Please refer to the [CONTRIBUTING.md](../CONTRIBUTING.md) for detailed guidelines on how to open issues, submit pull requests, or suggest features.

---

## 📄 License & Credits

Gitmit is open-sourced under the [MIT License](../LICENSE).

### Built With

- [Cobra CLI](https://github.com/spf13/cobra) — CLI framework
- [Fatih Color](https://github.com/fatih/color) — Colorful terminal output
- [Conventional Commits](https://www.conventionalcommits.org) — Commit standard inspiration

---

> 🧡 **Made with love by the open source community**  
> If you find Gitmit helpful, consider giving us a ⭐ on [GitHub](https://github.com/andev0x/gitmit)!