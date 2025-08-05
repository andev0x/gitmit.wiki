<div align="center">
  <img src="https://raw.githubusercontent.com/andev0x/gitmit/refs/heads/main/assets/p1.png" alt="Gitmit" width="600"/>


[![Go Version](https://img.shields.io/badge/Go-1.21+-00ADD8?style=flat&logo=go)](https://golang.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Go Report Card](https://goreportcard.com/badge/github.com/andev0x/gitmit)](https://goreportcard.com/report/github.com/andev0x/gitmit)

</div>

# 🧠 Gitmit

Gitmit is a lightweight CLI tool that analyzes your staged changes and suggests professional commit messages following the Conventional Commits format.

## 🔍 Why Gitmit?

Ever struggled to write a clear and concise commit message? Gitmit simplifies this process by analyzing your changes and suggesting commit messages that adhere to industry standards.

## ✨ Features

- **Smart Analysis**: Understands your changes using `git status` and `git diff`
- **Conventional Commits**: Follows the standard format (e.g., `feat`, `fix`, `refactor`)
- **Interactive Mode**: Customize or accept suggestions interactively
- **Privacy First**: Operates entirely offline
- **Cross-Platform**: Works on Linux, macOS, and Windows

## 🚀 Installation

### Using Go Install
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

### Binary Releases
Download pre-built binaries from the [releases page](https://github.com/andev0x/gitmit/releases).

## 📖 Usage

### Basic Usage
```bash
# Stage your changes
git add .

# Run gitmit
gitmit
```

### Command Line Options
```bash
gitmit --help      # Show help message
gitmit --version   # Show version number
gitmit --dry-run   # Show suggestion without committing
gitmit --verbose   # Show detailed analysis
```

## 🤝 Contributing

We welcome contributions! Please see the [Contributing Guide](CONTRIBUTING.md) for details.

### Development Setup
```bash
# Clone the repository
git clone https://github.com/andev0x/gitmit.git
cd gitmit

# Install dependencies
go mod download

# Run tests
go test ./...

# Build the project
go build -o gitmit

# Run locally
./gitmit --help
```

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by [Conventional Commits](https://www.conventionalcommits.org/)
- Built with [Cobra CLI](https://github.com/spf13/cobra)
- Colored output by [Fatih Color](https://github.com/fatih/color)

---

**Made with ❤️ by the open source community**

If you find Gitmit useful, please consider giving it a ⭐ on GitHub!



-----------

# Gitmit Wiki

Welcome to the Gitmit Wiki! This space provides additional documentation and resources to help you understand and use Gitmit effectively.

## 📖 Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Usage](#usage)
4. [Interactive Interface](#interactive-interface)
5. [Troubleshooting](#troubleshooting)
6. [Contributing](#contributing)
7. [Advanced Features](#advanced-features)

## Overview
Gitmit is a CLI tool designed to simplify the process of writing commit messages. It analyzes your staged changes and suggests professional commit messages based on the Conventional Commits format.

## Installation
Refer to the [Installation Guide](../GUIDE.md#installation) for detailed instructions on installing Gitmit.

## Usage
Learn how to use Gitmit by following the [Usage Guide](../GUIDE.md#usage).

## Interactive Interface
Gitmit provides an interactive interface for customizing commit messages. See the [Interactive Interface Guide](../GUIDE.md#interactive-interface) for more details.

## Troubleshooting
Encountering issues? Check the [Troubleshooting Guide](../GUIDE.md#troubleshooting) for solutions to common problems.

## Contributing
Interested in contributing to Gitmit? Read the [Contributing Guide](../CONTRIBUTING.md) for guidelines and best practices.

## Advanced Features
Gitmit includes advanced features like scope detection, diff analysis, and commit type suggestions. Explore these features in the [Advanced Features Guide](../GUIDE.md#advanced-features).

---

For more information, visit the [Gitmit GitHub Repository](https://github.com/andev0x/gitmit).

