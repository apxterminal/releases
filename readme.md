# APX Terminal — The AI-Native Terminal & Infrastructure Companion

> **The Terminal Perfected.** An end-to-end encrypted SSH client, local-first workflow manager, and intelligent AI companion designed for elite infrastructure operations and DevOps engineers.

![APX Terminal Preview](https://apxterminal.com/assets/Screenshot%202026-05-23%20at%2001.42.46.png)

---

## Download APX Terminal (Latest Version: v1.4.2)

Download the official release for your operating system. Free licenses are available via the key request form.

| Operating System | Package Architecture | Direct Download Link |
| :--- | :--- | :--- |
| **Windows** | Windows 10/11 (x64) | [**Download Setup (.EXE)**](https://dl.apxterminal.com/APX.Terminal.Setup.1.4.2.exe) |
| **macOS** | Apple Silicon (M1/M2/M3/M4) | [**Download Apple Silicon (.DMG)**](https://dl.apxterminal.com/APX.Terminal-1.4.2-arm64.dmg) |
| **macOS** | Intel Chip (Legacy x64) | [**Download Intel (.DMG)**](https://dl.apxterminal.com/APX.Terminal-1.4.2.dmg) |
| **Linux** | Debian / Ubuntu (.deb) | [**Download Debian Package (.DEB)**](https://dl.apxterminal.com/apx-terminal_1.4.2_amd64.deb) |
| **Linux** | Universal Linux (.AppImage) | [**Download Universal (.AppImage)**](https://dl.apxterminal.com/APX.Terminal-1.4.2.AppImage) |

> **Need a Free License?** Get a free APX Terminal license key delivered straight to your email by registering at [**Free License Request Portal**](https://yogastama.myr.id/pl/apx-terminal-free).

---

## Key Highlights & Architectural Overview

APX Terminal bridges traditional command-line interfaces with agentic artificial intelligence, real-time server telemetry, and local-first cryptographic security.

```
+-------------------------------------------------------------------------+
|                              APX TERMINAL                               |
| +-------------------------+ +-----------------------------------------+ |
| |  LOCAL-FIRST SSH VAULT  | |           OPS CONSOLE (AGENTIC)         | |
| |  - AES-256-GCM Keys     | |  - Natural Language Server Management  | |
| |  - Zero Cloud Telemetry | |  - Server DNA Side-Channel Discovery    | |
| +-------------------------+ +-----------------------------------------+ |
| +-------------------------+ +-----------------------------------------+ |
| |  MCP SERVER (25 TOOLS)  | |        14+ BUILT-IN EXTENSIONS          | |
| |  - Claude / Codex Bridge| |  - Security Scanner & Pentest Engine    | |
| |  - Inline Action Audits | |  - Real-Time CPU/RAM Sparkline Monitor  | |
| +-------------------------+ +-----------------------------------------+ |
+-------------------------------------------------------------------------+
```

### The Ops Console: Operate Servers in Natural Language
- **Natural Language Server Management**: Converse with your remote servers directly in plain text. The Ops Console runs commands securely in the background and synthesizes complex output into clear natural language explanations.
- **Server DNA Side-Channel Discovery**: On initial connection, APX quietly queries server state (OS, kernel version, active processes, uptime, CPU/RAM/disk usage, web directories) via side-channel SSH execution without polluting active terminal history.
- **Proactive Server Monitoring**: Background health checks monitor connected servers for resource bottlenecks (high CPU load, memory exhaustion, low disk space, stopped systemd services) and present human-readable insight cards with actionable next steps.
- **Take Over in Terminal**: Every AI-suggested command includes a single-click button to load it straight into the active terminal shell for manual user approval before execution.

### Model Context Protocol (MCP) Server Integration
- **25 Built-in MCP Tools**: Turn APX Terminal into an MCP server allowing external AI assistants (such as Claude Code, Codex, or local agents) to query system health, read logs, edit files, and execute shell commands.
- **Strict Approval Dialogs**: Every action triggered by an external MCP client presents a real-time inline approval prompt to prevent unintended execution.
- **Destructive Command Blacklist**: Built-in regex filters automatically block dangerous operations (`rm -rf /`, `mkfs`, `dd` to raw disks, fork bombs, and unverified pipe scripts).

### Zero-Trust Local-First Security & Vault
- **AES-256-GCM Encryption**: All SSH credentials, private keys, jump host configurations, and API credentials are stored strictly on your local machine using master password-derived AES-256-GCM encryption.
- **Zero Cloud Relay**: Connections route directly from your device to your server via standard SSH ports (`22`). No intermediate relay servers, no telemetry, and no mandatory cloud accounts.
- **Bring Your Own Key (BYOK)**: Connect directly to OpenAI (GPT-5, GPT-4o), Anthropic (Claude 4.5, Opus, Sonnet), Google Gemini (Gemini 2.5 Pro/Flash), DeepSeek (V3), Groq, or local Ollama/vLLM servers using your own private API keys.

---

## Built-in Extensions (14+ Suite Tools)

APX Terminal bundles essential DevOps and security tooling directly inside the interface without requiring third-party plugins:

| Extension Name | Description & Key Capabilities |
| :--- | :--- |
| **Security Scanner** | 100+ automated CIS/NIST compliance checks across SSH hardening, exposed services, permissions, database configurations, and kernel flags. Includes one-click Auto-Fix and PDF report export. |
| **Web/API Pentest** | 150+ active security checks covering OWASP Top 10 (CORS, SSL/TLS, JWT alg:none, BOLA/IDOR, SQLi, XSS, SSRF). Built-in crawler (up to 40 pages) and PDF executive report generation. |
| **Server Monitor** | Real-time multi-server dashboard with 25-point sparkline history for CPU, RAM, and disk utilization, updating every 3 seconds. |
| **Linux Packages** | Graphical package manager supporting `apt`, `dnf`, `yum`, `pacman`, and `apk` with search, installation, removal, and upgrade capabilities. |
| **Command Book** | Searchable reference library of 500+ standard administration commands across Linux, macOS, Docker, npm, Windows, and Git. |
| **SSH Key Manager** | Generate ed25519 / RSA 4096 key pairs, import keys, and deploy public keys directly to remote `~/.ssh/authorized_keys` in one click. |
| **Nginx & AWS Amplify** | Unified status dashboards to monitor web server virtual hosts and cloud deployment states directly within server tabs. |
| **Collaborative Share** | Stream live terminal sessions to a LAN web browser for real-time pair debugging without third-party web servers. |
| **Focus Mode** | Tab-level Pomodoro timers with native OS desktop notifications upon interval completion. |
| **Env Snapshot** | Single-click HTML report generator capturing full system specs, active ports, memory distribution, and running processes. |

---

## Terminal Power Tools & UX Features

- **Find in Terminal (`Cmd+F` / `Ctrl+Shift+F`)**: Translucent multi-match highlight, position ruler markers, match counter, and `Enter`/`Shift+Enter` navigation.
- **Clickable URLs**: Native URL detection in output with hover underline and one-click browser launch.
- **SSH Auto-Reconnect**: Automatic reconnection on drop with exponential backoff (max 6 retries) and live status overlay.
- **Split Panes**: Horizontal and vertical pane splitting with drag-to-resize dividers, tab detachment, and multi-server management.
- **Paced Multi-Line Paste**: Automated pacing for pasted shell scripts that pauses intelligently when interactive prompts (e.g., `git pull` credentials) are encountered.
- **Smart Command History (`Shift+Cmd+H`)**: Cross-session fuzzy search and host filtering.

---

## Installation Protocol

### 1. Extraction & First Launch
- **Archive Extraction**: Unzip the downloaded archive to access the installer executable or application package.
- **macOS Gatekeeper Note**: On initial launch on macOS, if prompted by security warnings, right-click `APX Terminal.app` and choose **Open**.
- **Windows SmartScreen Note**: If Windows Defender SmartScreen appears, click **More Info** → **Run Anyway**.

### 2. License Activation
1. Launch APX Terminal.
2. Navigate to **Settings** → **License**.
3. Paste your free or paid license key and click **Activate**.

---

## Documentation & Reference Links

- **Documentation**: [docs/index.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/docs/index.html)
- **Full Release Changelog**: [docs/changelog.md](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/docs/changelog.md) | [docs/changelog.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/docs/changelog.html)
- **Manifesto & Security Philosophy**: [manifesto.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/manifesto.html)
- **Licensing & Legal Terms**: [legal.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/legal.html) | [terms.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/terms.html) | [privacy.html](file:///Users/yogabagas/Documents/Wealth/apxterminal.com/website-landing/privacy.html)
- **Affiliate Program ($5 Commission per referral)**: [LemonSqueezy Affiliates](https://apxterminal.lemonsqueezy.com/affiliates)

---

### (c) 2026 APX Terminal. All rights reserved.
