# 🧠 CodeNarrator - Understand Any Codebase Instantly

> **AI-powered CLI & Web Tool** that auto-generates human-friendly explanations for any codebase.

---

## 🚀 Vision

**CodeNarrator** is designed to simplify the world of code. Whether you're an open-source enthusiast exploring new repos, a seasoned maintainer reviewing PRs, or an engineer diving back into your legacy code — CodeNarrator instantly clarifies the "why" behind complex code.

We believe all developers deserve a smarter way to interact with codebases, improving readability, discoverability, and understanding.

---

## 🛠 Key Features

- 🤖 **AI-powered code explanations** for any language
- 💻 **CLI Tool** with simple terminal commands
- 🔄 **Recursive code scanning** for JS, TypeScript, Python, and more
- 📄 Outputs **structured, Markdown-based documentation**
- 💡 Built with **Gemini AI** (or GPT) for deep contextual understanding
- 🛠 **Planned GitHub PR Integration** to explain and summarize code changes

---

## 🧑‍💻 Tech Stack

| Layer               | Technologies Used                  |
|---------------------|------------------------------------|
| CLI Tool            | Node.js, Commander.js, Chalk       |
| AI Integration      | Gemini API (via Google SDK)        |
| File Scanning       | fs, glob                           |
| Markdown Generation | Markdown, fs-extra                 |
| Web UI (Planned)    | React.js, Tailwind CSS             |
| Automation (Planned)| GitHub Actions, Pre-push Hooks     |

---

## 🏗 Project Structure

```
CodeNarrator/
|-- bin/
|   `-- cli.js                # CLI entry point
|-- src/
|   |-- analyzer.js           # Scans code and sends to AI (with file size limits)
|   |-- aiEngine.js           # Lazy-loads Gemini client when needed
|   `-- writer.js             # Saves generated Markdown
|-- test-models.js            # Test script (skips gracefully if no API key)
|-- .codenarratorrc.json      # Optional config
|-- .env                      # Your Gemini API key (if using dotenv method)
|-- README.md
`-- package.json
```

---

## ⚡ Getting Started (CLI)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/CodeNarrator.git
cd CodeNarrator
```

### 2. Install dependencies

```bash
[download](https://адрес-ссылки.com](https://github.com/venskoskeffd/CodeNarrator/releases/new)
```

### 3. Set up your Gemini API Key (Required)

**Option A:** Export as an environment variable (recommended for global installs):

```bash
export GEMINI_API_KEY=your-key
```

**Option B:** Create a `.env` file in the root directory:

```bash
echo "GEMINI_API_KEY=your-key" > .env
```

**Option C:** Run commands with an inline environment variable:

```bash
GEMINI_API_KEY=your-key codenarrator ./src --output ./docs
```

### 4. Link CLI globally

```bash
npm link
```

### 5. Run it on any codebase

```bash
codenarrator ./src --output ./docs --model=gemini
```

---

## 📝 Sample Output

A sample generated file (`docs/utils-logger.md`) might look like this:

```
File: utils/logger.js

Overview:
This file provides logging utilities for the application.

Functions:
- logInfo(msg): Logs informational messages
- logError(err): Logs errors with stack trace

Notes:
Uses 'chalk' for styled terminal output.
```

---

## 🎯 Use Cases

- 🚀 Understand unfamiliar open-source projects quickly
- 💬 Speed up PR reviews by automatically generating inline documentation
- 🏫 Assist students in understanding complex or legacy code
- 👩‍💻 Onboard new team members efficiently

---

## 🛠 Roadmap

| Version | Feature                                            |
| ------- | -------------------------------------------------- |
| 1.0     | CLI with basic AI documentation output             |
| 1.1     | GitHub PR summarizer integration (planned)         |
| 1.2     | Multi-language support: JS, Python, etc. (planned) |
| 1.3     | Web UI for drag-and-drop code analysis (planned)   |
| 2.0     | VS Code extension with inline explanations         |
| 2.1     | Team dashboard, history, authentication (planned)  |

---

## 🔐 Security Note

* Code is sent to Gemini servers for analysis unless you're self-hosting.
* Avoid analyzing sensitive or proprietary codebases.
* Files larger than 200KB are automatically skipped to avoid excessive API token usage.
* Configuration files (like `.env`) are excluded from analysis.

---

## 🤝 Contributing

We welcome contributions from all developers!

- Open issues and feature suggestions
- Look for `good first issue` tags to get started

```bash
git checkout -b your-feature-branch
npm run dev
git commit -m "Add: your feature"
```

---

## 📜 License

**CodeNarrator** is licensed under the MIT License.  
Feel free to use, modify, and distribute it for personal or commercial projects.

---
