# APX Terminal Changelog

Tracking the evolution of APX Terminal. Updates are pushed automatically via the built-in updater.

---

## [v1.4.2] - July 15, 2026
*Stable Release*

> **Summary:** Terminal Search, Clickable Links, Notifications & Bell, SSH Auto-Reconnect, File Browser fixes, and UI polish.

### Terminal Search — Highlight
- **`[NEW]` Find in Terminal**: Access via `Cmd+F` (macOS) / `Ctrl+Shift+F` (Win/Linux). Amber highlight on all matches, orange on active match, position marker in right ruler, match counter, `Enter`/`Shift+Enter` to navigate, `Esc` to close. Translucent colors compatible with dark and light themes.

### Clickable Links
- **`[NEW]` URLs are now clickable**: Any URL printed in the terminal opens in your native browser on click. Hover to reveal underline.

### Notifications & Bell
- **`[NEW]` Bell & Smart Notifications**: Terminal bell (`\x07`) triggers tab flash + desktop notification when window is unfocused. "Command done" notification fires when output stops while you are in another app. Green indicator appears on background tabs with new output.

### SSH Auto-Reconnect
- **`[NEW]` Auto-reconnect on drop**: Disconnected SSH sessions reconnect automatically with exponential backoff (max 6 retries). A "reconnecting…" overlay with a Stop button appears during the attempt. Smart detection skips reconnect on manual close or initial connect failure.

### File Browser
- **`[UPD]` New Folder popup**: Centered properly to prevent clipping into the status bar.
- **`[UPD]` Better upload error messages**: "Permission denied" vs "No such file" clearly explain the difference between SFTP user permissions and sudo-root access inside a chroot.

### UI Polish
- **`[UPD]` Styling & Layout**: Thin borders across the app, comfortable terminal inner padding, clean session toolbar (borderless toggle, latency indicator), and Ops mode available in local terminal.
- **`[UPD]` AI Model Support**: Added latest AI models including GPT-5, Claude 4.5, Gemini 2.5, and more.
- **`[UPD]` Streamlined Toolbar**: Option to hide Explain Output AI, Security Audit AI, and Record Session buttons to reduce visual clutter.

### Bug Fixes
- **`[FIX]`** Resolved Ops error on action confirmation.
- **`[FIX]`** Fixed broken Ops replies and interactive prompt handling (git/sudo credentials) re-appearing after command completion.
- **`[FIX]`** Session toolbar disappears cleanly when the last tab is closed.

---

## [v1.4.1] - July 3, 2026
*Patch Release*

> **Summary:** Polish & fixes for Ops Console — approval interaction, garbled reply, terminal padding, and session toolbar.

### Polish & Fixes
- **`[FIX]`** Fixed an Ops error when the agent requested action confirmation.
- **`[FIX]`** Fixed a rare garbled-reply issue and interactive prompts re-appearing after command completion.
- **`[FIX]`** Added comfortable inner padding to terminal view; thinned and softened UI borders.
- **`[FIX]`** Session toolbar hides cleanly when the last tab closes.

---

## [v1.4.0] - July 3, 2026
*The Ops Console Update*

> **Summary:** Ops Console — operate servers in natural language. Server DNA, Proactive Monitoring, Interactive credentials, AI model support, inline extensions, and a new session toolbar.

### Ops Console — Highlight Utama
- **`[NEW]` Ops Console**: Surface adjacent to standard terminal shell. Select server → toggle Shell / Ops → converse naturally. Terminal executes in background while converting output into natural language. Per-server conversation state with memory, multi-step initiative, persistent chat history, Markdown rendering, Stop button, model selector, and inline action approval dialogs.

### Server DNA
- **`[NEW]` Server DNA**: On first interaction, AI quietly identifies server specs via side-channel (OS, kernel, uptime, CPU/RAM/disk, running services, web directories, last command) for instant context awareness.

### Proactive Monitoring
- **`[NEW]` Proactive Monitoring**: Background monitoring for connected SSH servers. Surfaces human-readable insight cards when thresholds are breached (disk capacity, memory pressure, high CPU load, stopped services) with an "Ask APX to investigate" button. Anti-noise: 15-minute cooldown. Configurable in Settings → AI.

### Take Over in Terminal
- **`[NEW]` Take Over in Terminal**: Every AI-executed command features a button to type it into the actual terminal, allowing manual execution of high-risk commands (`rm`, deployments, migrations).

### Session Toolbar
- **`[NEW]` New Session Toolbar**: Positioned under tabs; includes Shell / Ops toggle per terminal, real-time SSH latency indicator (ms), and server extension shortcuts with icons and tooltips.

### Inline Extensions
- **`[NEW]` Inline Server Extensions**: Server tools (Docker, Processes, Firewall, Cron, Logs, SSL, Disk, systemd, Env, Network, package manager, Security Scanner) open directly inside server tabs without spawning new tabs.

### AI Settings
- **`[NEW]` AI Response Styles**: Toggle between Concise, Balanced, or Detailed response modes in Settings.
- **`[NEW]` Blocked Commands**: Custom blacklist (regex) to block dangerous commands (`rm -rf /`, `mkfs`, `dd`, fork bombs, `curl | sh`, shutdown/reboot).

### Bug Fixes
- **`[FIX]`** Serialized AI response output per server to prevent overlapping text from parallel processes.
- **`[FIX]`** Fixed AI session restriction hallucinations caused by non-TTY `sudo` invocation.
- **`[FIX]`** Aligned tab borders and session toolbars cleanly.

---

## [v1.3.0] - July 2, 2026
*The MCP Update*

> **Summary:** MCP Server integration for AI clients, connection overlay, and smarter multi-line paste.

### MCP Server
- **`[NEW]` MCP Server Integration**: Connect external AI clients (Claude Code, Codex) directly to APX Terminal via Model Context Protocol. Exposes 25 tools across read, execute, manage, credentials, and files capability areas. Features in-app approval dialogs, permission scopes per token, destructive command denylist, and full activity logs. One-click setup config in Settings → MCP.

### Connection Experience
- **`[NEW]` Connection Overlay**: Full-screen overlay during SSH connection with status text, spinner, and `user@host:port`.
- **`[NEW]` Clear Error Messages**: Human-readable error states ("Connection timed out", "Authentication failed", "Host unreachable") with one-click Retry.

### Smarter Paste
- **`[NEW]` Paced Paste**: Multi-line paste execution with automated pacing. Automatically pauses when interactive prompts (such as `git pull` credentials) are encountered, then resumes after user entry.

### Polish & Fixes
- **`[FIX]`** Resolved rare blank-terminal render glitch when switching tabs.
- **`[FIX]`** Enforced consistent line spacing across terminal view.
- **`[FIX]`** Improved multi-line paste safety logic.

---

## [v1.2.1] - June 16, 2026
*The Security & Intelligence Update*

> **Summary:** Security Scanner & Web/API Pentest extensions, built-in Command Book, AI improvements, update notifications, and quality-of-life polish.

### Security Suite
- **`[NEW]` Security Scanner Extension**: 100+ checks across 10 security categories (auth, SSH hardening, exposed services, permissions, DB, containers, kernel). Includes per-finding Auto-Fix, CIS/NIST/CVE references, and PDF report export.
- **`[NEW]` Web/API Pentest Extension**: 150+ active checks for OWASP Top 10 (security headers, secrets, injection tests, CORS, SSL/TLS, JWT alg:none, BOLA/IDOR). Site crawler up to 40 pages, 4 scan profiles, and PDF report generation.

### Command Book
- **`[NEW]` Built-in Command Reference**: Searchable database across 6 categories (Linux, macOS, Docker, npm, Windows, Git). Click to copy or insert directly into active terminal.

### AI Improvements
- **`[NEW]` Predictive Commands**: Suggestion chips trigger after typing 2 characters based on history. Press `→` to accept.
- **`[NEW]` AI Command Prediction**: AI fallback suggestions after 2 seconds when no local history matches exist.
- **`[NEW]` Smarter AI Auto-Fix**: Error detection with suggested fixes (typo correction, automatic `sudo`, missing tool installation, `&&` chaining). Includes 10-second auto-dismissing progress bar.
- **`[NEW]` Persistent Chat History**: Per-server chat history persists across app restarts.
- **`[NEW]` Multi-Line Prompts**: `Shift+Enter` for newline, `Enter` to submit.

### Smart Update Notifications
- **`[NEW]` In-App Notices**: Direct banners, toasts, and popups for version notices, maintenance schedules, and feature announcements.

### Quality of Life & License
- **`[NEW]` 7 Built-in Themes**: Theme selector tab with live preview grid.
- **`[NEW]` Toggle IP Visibility**: Hide server IP addresses in sidebar.
- **`[NEW]` 14-Day Ultra Trial**: Free trial onboarding for new installs.
- **`[NEW]` License Logout & Upgrade Modal**: Deactivate licenses or view Pro vs Ultra plan comparison tables.
- **`[FIX]`** Fixed macOS auto-updater ZIP build target and Windows toolchain pipeline.
- **`[FIX]`** Guaranteed BYOK AI button visibility across all tier levels.

---

## [v1.1.20] - May 2026
*The Extensions Update*

> **Summary:** 4 new extensions, self-update mechanism, and quality of life improvements.

### New Extensions
- **`[NEW]` Server Monitor**: Real-time CPU, RAM, and disk metrics across multiple servers simultaneously with 25-point sparkline history.
- **`[NEW]` Linux Packages**: Package manager UI supporting `apt`, `dnf`, `yum`, `pacman`, and `apk`.
- **`[NEW]` Nginx Manager**: Single-panel Nginx status management across connected servers.
- **`[NEW]` AWS Amplify Manager**: Track Amplify deployments and app statuses in one unified view.

### Self-Update & Quality of Life
- **`[NEW]` Auto-Update**: Background update downloads with one-click restart.
- **`[IMPROVED]` AI Toolbar**: Persistent side-by-side Assistant, Explain, and Security buttons in status bar.
- **`[IMPROVED]` New Window Support**: Open secondary terminal windows via `File → New Window` (`⌘⇧N`).
- **`[FIX]`** Resolved empty session dropdown bug on extension tabs.

---

## [v1.1.18] - May 19, 2026
*The DevOps Update*

> **Summary:** 11 major features shipped. Zero subscriptions required.

### Features & Security
- **`[NEW]` SFTP File Manager Upgrade**: Inline row actions (Download, Tar.gz, Extract Here), editable path bar, recursive folder upload, and transfer progress bar.
- **`[NEW]` Split Pane Terminal**: Horizontal and vertical pane splitting with drag-to-resize dividers and tab detachment.
- **`[NEW]` Command Blocks**: Wrap command inputs and outputs into collapsible, timestamped blocks.
- **`[NEW]` Real-time Server Dashboard**: Live CPU / RAM / Disk / Network metrics updating every 3 seconds per server.
- **`[NEW]` SSH Key Manager**: Key pair generation (ed25519 / RSA 4096), public key export, and one-click deployment to `~/.ssh/authorized_keys`.
- **`[NEW]` Smart Command History**: Cross-session fuzzy search and host filtering (`Shift+Cmd+H`).
- **`[NEW]` Alert & Monitoring Rules**: Rule triggers for CPU > 80%, disk > 90%, or custom string matches with macOS notifications.
- **`[NEW]` Docker & Kubernetes Quick Connect**: Auto-detect running containers and Kubernetes pods to spawn interactive shell tabs.
- **`[NEW]` Collaborative Session Share**: LAN terminal sharing to browser over local HTTP stream.
- **`[NEW]` Workspace / Project Mode**: Group server connections into Workspaces with one-click "Launch All".
- **`[NEW]` AI Auto-Remediation**: Floating remediation bar on non-zero command exit codes.
- **`[SECURITY]` Encrypted Backup / Restore**: AES-256-GCM encrypted host list export/import.
- **`[FIX]`** Resolved splash screen initialization race condition and script load sequence crashes.

---

## [v1.1.17] - May 17, 2026
*Biggest Update Ever*

- **`[NEW]` AI Explain Output**: Instant translation of terminal output and stack traces into natural language.
- **`[NEW]` AI Runbook Generator**: Generate step-by-step terminal execution plans saved directly to Snippet Library.
- **`[NEW]` AI Security Audit**: Scan terminal command history for exposed credentials and dangerous commands.
- **`[NEW]` SSH Jumphost / Bastion Support**: Multi-hop SSH chain support (`Local → Bastion → Private Server`).
- **`[NEW]` Port Forwarding Manager**: Panel to manage local and remote SSH port tunnels.
- **`[NEW]` Config Sync**: Cloud storage host sync via iCloud Drive or Dropbox.
- **`[NEW]` Session Recording & Playback**: Record, replay, and export terminal sessions with exact timing.
- **`[NEW]` Focus Mode**: Built-in Pomodoro timer per tab.
- **`[NEW]` Environment Snapshot**: Generate single-click HTML reports of server environment metrics.
- **`[FEATURE]` Claude Themes**: Added Claude Dark and Claude Light terminal themes.

---

## [v1.1.16] - May 17, 2026
- **`[FIX]` Terminal Resize**: Fixed viewport text alignment, right overflow, and initial geometry setup.
- **`[FIX]` Copy & Paste**: Full clipboard integration (`Cmd/Ctrl+C`, `Cmd/Ctrl+V`, auto-copy selection).
- **`[FIX]` Session Cleanup**: Terminated background PTY processes on tab close.
- **`[IMPROVED]` Speed**: 5x faster AI command execution and optimized SSH algorithm handshake (`curve25519`, `aes128-gcm`).
- **`[FEATURE]` Plan & Confirm Mode**: Require user confirmation before AI command execution.

---

## [v1.1.7] - January 19, 2026
- **`[FIX]` Linux PTY**: Resolved `node-pty` native module crash on case-sensitive Linux filesystems.
- **`[IMPROVED]` SSH Agent Forwarding**: Removed Context Isolation restrictions blocking IPC forwarding.

---

## [v1.0.2] - January 18, 2026
- **`[NEW]` SSH Agent Forwarding**: Native toggle in connection settings.
- **`[FIX]` Large Paste Handling**: Prevented terminal freeze on pasting text blocks over 1MB.

---

## [v1.0.1] - January 10, 2026
- **`[FIX]` Windows Path Resolution**: Fixed blank screen on startup for Windows hosts.
- **`[IMPROVED]` Timeout Handling**: Improved resilience during OpenAI API request timeouts.

---

## [v1.0.0] - January 1, 2026
- **`[LAUNCH]` Initial Public Release**: Features Split Panes, Neural AI Agent, and Local Encryption Vault.

---

*Found a bug? Report it on [GitHub Issues](https://github.com/apxterminal/releases/issues).*
