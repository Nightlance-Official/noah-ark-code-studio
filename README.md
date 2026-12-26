<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Noah Ark Code Studio

**A lightweight, standalone Windows AI Coding IDE — Diff-First editing, 1-click Checkpoint Rollback, Fresh-Context Critic Pass, Local & Cloud BYOK, and a fair 30-day trial with a One-Time `v1.x` Offline License (all `v1.x` updates included, no monthly subscription).**

- **Latest Release (Windows 64-bit):** [Download `NoahArkCodeStudio`](https://github.com/Nightlance-Official/noah-ark-code-studio/releases/latest)
- **Official Website:** [nightlance.pages.dev](https://nightlance.pages.dev)
- **Purchase License Key / Official Page:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)
- **Companion Desktop Apps:** [Noah Ark AI Chat (Free Hub)](https://github.com/Nightlance-Official/noah-ark-ai-chat) · [Ark Image Gen](https://github.com/Nightlance-Official/ark-image-gen) · [Nightlance Downloader Pro](https://github.com/Nightlance-Official/nightlance-downloader)

---

## Screenshots

### Interactive Hunk-Level Diff Review (`Edit` Mode)
<img width="2880" height="1704" alt="Noah Ark Code Studio Diff Review" src="https://github.com/user-attachments/assets/3b1fcb13-063b-4c41-9762-d7ac2eed38fb" />

### `Auto (Safe)` Mode + Automatic Verification & Checkpoints
<img width="2880" height="1704" alt="Noah Ark Code Studio Auto Safe Mode" src="https://github.com/user-attachments/assets/941ec58b-5912-4d6f-b7f3-2aae7867a8cd" />

### 100% Offline Coding with Local Ollama
<img width="2880" height="1704" alt="Noah Ark Code Studio Offline Ollama" src="https://github.com/user-attachments/assets/5c0b4751-0462-4c8e-aeff-d7361c21a623" />

---

## Why Noah Ark Code Studio?

- **Fair 30-Day Trial & One-Time `v1.x` Offline License:** Try every feature free for 30 days—if the trial expires, the IDE switches cleanly to **Read-Only mode** without ever locking your project files or chat history. Unlock `v1.x` with a one-time Ed25519 **`v1.x` offline license key** (all `v1.x` updates included, no monthly fees, no cloud account login, and reinstalling Windows on the same motherboard/CPU still accepts your existing key).
- **Bring Your Own AI (Local + Cloud):** Code 100% offline with **Ollama**, **LM Studio**, or **llama.cpp**, or plug in your own API keys for **Google Gemini, OpenRouter, NVIDIA NIM, Groq, DeepSeek, OpenAI, Mistral AI**, and custom OpenAI-compatible endpoints.
- **Engineered for Code Quality & Safety:** Combines **Hunk-Level Diff Review**, **Fresh-Context Critic Pass**, **Automatic Checkpoints**, **Workspace Jail**, **Sensitive File Guards (`.env`, `.key`, `.pem`)**, and **Anti-Burn** cost/token guardrails so AI loops never corrupt files or drain API credits.

---

## Key Features

### 1. Three Controlled AI Coding Modes + Critic Pass
- **`Plan` Mode (Default):** Read-only project exploration, architecture analysis, and step-by-step implementation planning without modifying files.
- **`Edit` Mode (Diff-First):** Queues proposed multi-file changes as Unified Diffs in the **Diff Review** tab so you can inspect, accept, or reject individual hunks before touching disk.
- **`Auto (Safe)` Mode:** Runs controlled `Edit -> Test -> Fix` loops with strict safety layers:
  - Automatic **Checkpoint backup** before every file write.
  - **Dirty-Tab Guard:** Never overwrites a file with unsaved edits open in a tab (routes changes to Diff Review instead).
  - **Safe Command Allowlist:** Auto-runs only safe verification/test commands (with shell chaining/redirection blocked); all other commands require explicit confirmation.
  - **Web-Read Safety Downgrade:** Automatically steps down to manual confirmation if external web content was fetched during that turn.
  - **Consecutive Fail-Streak Breaker:** Halts and summarizes automatically after N failed verification attempts (`0–30`, default `8`).
- **Fresh-Context Critic Pass:** Optional independent review pass that audits proposed patches in a clean context window to catch subtle bugs or missed edge cases before finalizing.

### 2. Multi-Language IDE Workspace & Multi-Session Chats
- **10-Language Project Support:** Project explorer with `🔒` sensitive file indicators, multi-tab code editor with syntax highlighting across **10 programming languages**, automatic preservation of original line endings (`CRLF`/`LF`) and `UTF-8 BOM`, `Ctrl+F` find/replace, and `Ctrl+Shift+F` project-wide search/Regex.
- **Multi-Session Project Chats & `@file` Pinning:** Maintain multiple independent AI chat sessions per project, reference specific files directly via `@file`, and inspect full tool execution logs.
- **Hunk-Level Diff Viewer & Checkpoint Rollback:** Toggle individual diff hunks with SHA-256 original-file verification, detect external file modifications automatically (**External Drift Watcher**), and roll back any file from **Checkpoint History** in one click.

### 3. Safe Runner, Async Git Panel & Built-In Tools (8 Tools + MCP)
- **Safe Test & Command Runner:** Resolves your project's own Python/runtime environment (`.venv` / `venv` / `PATH`), scrubs API keys from subprocess environments, terminates full process trees via Windows Job Objects, caps output logs (`500–20,000` lines), and provides **Populate-Only** quick presets plus *"Send Error to AI"* (`<= 100` tail lines).
- **Non-Blocking Git Panel:** Runs `git` operations on background threads (zero UI freeze), assists with `git init` and `.gitignore` generation when `.venv` or `node_modules` are present, blocks accidental staging of `.env`/`.key`/`.pem` secrets, supports Stage/Unstage/Commit, and shows recent commit history.
- **8 Built-In Agent Tools + MCP Client:** Includes `list_project_files`, `read_project_file`, `search_project`, `propose_file_patch`, `run_project_command`, `get_datetime`, plus **opt-in** `web_search` and `read_url` (disabled by default with data-leak warnings and confirmation gates)—alongside **MCP Client** support for local Model Context Protocol tool servers.

### 4. Multi-Provider Resilience & Anti-Burn Controls
- **Auto Fallback & Rate-Limit Recovery:** Configurable model/provider **Auto Fallback** and cancellable `429` rate-limit countdowns keep coding workflows running reliably.
- **Fine-Grained Thinking & Token Limits:** Adjust Cloud reasoning effort (`minimal` to `xhigh`), view reasoning/token/latency summaries, and configure per-model Context (up to `1,048,576` tokens), Max Tokens, per-turn token limits, round checkpoints, OpenRouter USD caps, and Loop Breaker.
- **Desktop Polish:** Live **English | ไทย** UI switching, Pure Black (`OLED #000000`) / Dark / Light themes (`11–18 pt` font scaling), 2-tone audio alerts, taskbar flash, and isolated SQLite storage (`%LOCALAPPDATA%\NoahArkCodeStudio\`) with lock-safe `VACUUM`.

### 5. Standalone OR 1-Click Handoff from Noah Ark AI Chat
- Works completely standalone, or pairs automatically with [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat) via Windows Registry discovery—transferring your workspace folder, target file/line, active model, and sanitized conversation context in one click.

---

## Installation, Free Trial & `v1.x` Offline License Activation

1. Download the latest **`NoahArkCodeStudio_Setup`** installer from the [Releases page](https://github.com/Nightlance-Official/noah-ark-code-studio/releases/latest) and run the setup wizard (no separate Python installation required).
   > **Note on Windows SmartScreen:** Because this is an independent desktop release without a paid EV code-signing certificate, Windows may display a blue *"Windows protected your PC"* prompt on first run. Click **More info** -> **Run anyway** to proceed.
2. **Start Your 30-Day Free Trial:** Launch **Noah Ark Code Studio** to start using all features immediately for 30 days. If the trial period ends, the app switches to **Read-Only mode** (your files and history remain completely accessible).
3. **Activating a `v1.x` Offline License (All `v1.x` Updates Included, No Subscription):**
   - Open the **License Activation** window inside the app and click **Copy Machine ID** (`NCS-XXXX-XXXX-XXXX`).
   - Send your Machine ID to our official page to purchase a one-time `v1.x` license key: [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial).
   - Paste your received **License Key** (`NACS1....`) and click **Activate License** — unlocks `v1.x` with no expiration (all `v1.x` updates included) and verifies **100% offline** (reinstalling Windows on the same hardware continues to work with the same key).
4. **Updating to a newer version:** Use **Settings -> Check for Updates**, download the latest installer, and install directly over your current version. Your `license.key`, settings, project chats, and checkpoints in `%LOCALAPPDATA%\NoahArkCodeStudio\` are preserved automatically.

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **RAM:** 4 GB minimum (8 GB+ recommended; 16 GB+ if running local Ollama models)
- **Optional:** [Git for Windows](https://git-scm.com/) (for the Git panel), project language runtimes (Python/Node/etc.) for running your own tests, and [Ollama](https://ollama.com/) / [LM Studio](https://lmstudio.ai/) for local offline AI.

---

## License & Open Source Notices

Noah Ark Code Studio is proprietary commercial software offering a 30-day evaluation period and one-time per-machine **`v1.x` offline licensing** (all `v1.x` updates included, no subscription).

This application dynamically links to **Qt for Python (PySide6)** and **Qt6** libraries licensed under the **GNU Lesser General Public License v3.0 (LGPLv3)**. All Qt/PySide6 shared libraries (`.dll` / `.pyd`) remain separate, replaceable files inside the installation directory in compliance with LGPLv3 Section 4(d)(1). Full third-party notices are included in `THIRD-PARTY-LICENSES.txt` and viewable inside **Settings -> Open Source Licenses**.

---

## Contact & Support

- **Official Website:** https://nightlance.pages.dev
- **License Purchase & Official Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/noah-ark-code-studio/issues)
