# Setup

Before Assignment 01, install Java and a plain text editor.
All exercises are compiled and run from the terminal; the [Command Line Basics](CLI.md) guide gives a quick introduction.

## Installing Java

Install **Eclipse Temurin 25** from the [Adoptium website](https://adoptium.net/).

### Windows

1. Go to [https://adoptium.net/](https://adoptium.net/).
2. Download the **Windows x64** `.msi` installer for **Temurin 25**.
3. Run the installer. During installation, make sure the option **"Add to PATH"** is enabled.
4. Open **Command Prompt**: press `Win + R`, type `cmd`, and press Enter.

### macOS

1. Go to [https://adoptium.net/](https://adoptium.net/).
2. Download the **macOS** installer (`.pkg`) for **Temurin 25**. Choose **aarch64** if you have an Apple Silicon Mac (M1/M2/M3/M4), or **x64** for an older Intel Mac.
3. Run the installer.
4. Open **Terminal**: press `Cmd + Space`, type `Terminal`, and press Enter.

### Linux

1. Go to [https://adoptium.net/](https://adoptium.net/).
2. Download the **Linux x64** `.tar.gz` archive for **Temurin 25**.
3. Extract and add to your PATH, or use your distribution's package manager. See the [Adoptium installation guide](https://adoptium.net/installation/linux/) for details.

### Verify Installation

Open a terminal and run:

```bash
java --version
javac --version
```

If something goes wrong, see the [FAQ: Java Installation and Setup](FAQ.md).

## Text Editors

You need a text editor to write Java code. Here are some options:

- **[Zed](https://zed.dev/)**: Fast, modern editor available for macOS, Windows, and Linux.
- **[Notepad++](https://notepad-plus-plus.org/)**: Lightweight editor for Windows. Simple and easy to use.
- **[VS Code](https://code.visualstudio.com/)**: Popular, free editor with Java support via extensions.
- **[micro](https://micro-editor.github.io/)**: Simple terminal-based editor. Easy to use, works on all platforms.
- **[IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/)**: Full-featured Java IDE, free community version available. **Not recommended for beginners:** it hides the compile/run process, its autocomplete does too much of the thinking for you, and its project structure adds unnecessary complexity for simple single-file exercises. Some video lectures may use this tool.

Any plain text editor will work. Do **not** use a word processor like Microsoft Word.
Before you start, disable all AI features in your editor, see [Disabling AI Features](README.md#disabling-ai-features).
