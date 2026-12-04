<div align="center">
  <img src="https://raw.githubusercontent.com/DynamicalStudios-Pvt-Ltd/.github/main/assets/banner.svg?v=og2" alt="DynamicalStudios Private Limited Banner" width="100%" />
</div>

<br/>

<div align="center">

[![Flagship Product](https://img.shields.io/badge/Flagship-HINA%20v2.0.0-ffffff?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/HINA)
[![Latest Release](https://img.shields.io/github/v/release/DynamicalStudios-Pvt-Ltd/HINA?style=for-the-badge&color=a78bfa&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/releases/latest)
[![User Guide](https://img.shields.io/badge/Docs-User%20Guide-38bdf8?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/docs/USER_GUIDE.md)
[![Architecture](https://img.shields.io/badge/Docs-Architecture-22c55e?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/docs/ARCHITECTURE.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-f472b6?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/LICENSE)

</div>

---

## 🏢 About DynamicalStudios Private Limited

**DynamicalStudios Private Limited** is an AI systems and software studio headquartered in **Hyderabad, India**, building **local-first autonomous desktop Bridge Agents, extensible multi-model orchestration systems, and interactive 3D human-AI companions**.

### Leadership & Contact
- **Founder & CEO:** [**Dynamic**](https://github.com/Luckyonegamer) — Systems Architect & Lead Developer (`Hyderabad, India`)
- **Organization Home:** [github.com/DynamicalStudios-Pvt-Ltd](https://github.com/DynamicalStudios-Pvt-Ltd)
- **Community & Support:** [GitHub Discussions](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/discussions) · [Bug Reports](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/issues/new?template=bug_report.yml) · [Feature Requests](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/issues/new?template=feature_request.yml)

---

## ⚙️ Engineering Pillars

| Pillar | How We Build It |
| --- | --- |
| **1. Hybrid Independent Brains** | Run free **WebView2 / per-tab Chrome** AI sessions (**Gemini, ChatGPT, Claude, Grok, DeepSeek, Perplexity, Copilot, Le Chat, Qwen, or Custom URL**), offline **Ollama**, and **OpenAI / Gemini / Anthropic** REST APIs independently for Brain 1 & Brain 2. |
| **2. Open Extensibility (`MCP` + `Plugins`)** | Native **Model Context Protocol (MCP)** stdio/HTTP JSON-RPC 2.0 client + drop-in **`plugins/*.py` SDK** + 1-click JSON **Community Routine Marketplace**. |
| **3. True Background & Self-Healing OS Engine** | Win32 **`CreateDesktopW`** isolated hidden desktops, **UIA Tree First** queries, `ImageChops` cropped screen diffs, offline **WinRT OCR** fallback, and **SQLite (`hina_selectors.db`)** self-healing selector memory. |
| **4. Clean AI Bridge UI & 3D Companion** | Collapsible dark AI workspace sidebar with persistent **`Chats & History`**, Hermes-style preference learning, custom prompts, Desktop Companion mode, and **`.vrm` / `.glb` / `.gltf`** avatar support as-is. |

---

## 🌸 Flagship Product: [**HINA v2.0.0**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA)

[**⬇️ Download `HINA.exe` (Windows 10/11)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/releases/latest) · [**📝 Release Notes (`v2.0.0`)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/releases/tag/v2.0.0)

### What Makes HINA v2.0 Stand Out
- **AI Bridge Sidebar Workspace:** Collapsible left navigation (`+ New Conversation`, `AI Brains & Ollama`, `Automations & Cron`, `Routines & Macros`, `Plugins, MCP & Workers`, `Phone Remote & Bot`, persistent `Chats & History`, bottom-pinned `Settings & Persona`) paired with clickable green/amber **Brain 1 ↔ Brain 2** top bridge indicators.
- **Ecosystem Multipliers:** Connect **MCP servers**, drop custom Python tools into `plugins/`, or share/import **`.json` Routine Packs** with 1-click installs.
- **Parallel Swarm & Hidden Virtual Desktop:** Spawn up to 4 concurrent tool/LLM sub-agents (`spawn_subagents`) or isolate app workflows on a hidden Windows desktop (`CreateDesktopW`) without touching your main screen.
- **Persistent Learning & Macro Recording:** Click **`⏺ Rec`** (**Watch Me Once**) to capture a workflow into an editable Routine, while SQLite + WinRT OCR repairs broken UI/DOM selectors automatically.
- **Anywhere Control:** 30-second first-launch Onboarding Wizard, In-App GitHub Updater, `"Hey Hina"` voice wake word, PIN-locked **Phone Remote PWA** (**Live Clickable Screen**), **Telegram Bot**, and **Android ADB**.

---

## 🧱 Architecture Diagram (v2.0)

```mermaid
flowchart LR
  User["User (Collapsible 3D AI Sidebar / Macro Recorder / Voice / Phone PWA / Telegram)"] --> Core["HINA v2.0 Bridge Core (0.0.0.0:8765 · Sessions · Updater)"]
  Core --> WebBrains["Independent Brain 1 & Brain 2 (WebView2 / Per-Tab Chrome · 9+ Providers & Custom URL)"]
  Core --> DirectLLM["Hybrid Direct LLM (Local Ollama + OpenAI / Gemini / Anthropic APIs)"]
  Core --> Ext["Ecosystem (MCP JSON-RPC 2.0 · plugins/*.py SDK · Routine Packs)"]
  Core --> Exec["OS & Background Engine (UIA Tree · Screen-Diff · CreateDesktopW · Parallel Subagents)"]
  Core --> Heal["Persistent Memory (conversations.json + memory.json + SQLite Self-Healing Selectors)"]
```

---

## 📚 Documentation & Governance Index

- 📘 [**User Guide & FAQ**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/docs/USER_GUIDE.md)
- 🏗 [**Technical Architecture & API Reference (`v2.0.0`)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/docs/ARCHITECTURE.md)
- 📝 [**Changelog (`v2.0.0`)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/blob/main/CHANGELOG.md)
- 🔒 [**Security & Vulnerability Policy**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/SECURITY.md)
- 🤝 [**Contributing Guidelines**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CONTRIBUTING.md)
- 📜 [**Code of Conduct**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CODE_OF_CONDUCT.md)

---

## 🗺 Studio Roadmap

- [x] Standalone `HINA.exe` (`PyInstaller` + collapsible pure-black AI Bridge Sidebar + Persistent Chat Sessions)
- [x] Interactive 3D Anime Hina Companion (`Three.js` + `.vrm`/`.glb`/`.gltf` as-is + Desktop Companion)
- [x] Independent Multi-AI Brains (`WebView2` / Per-Tab Chrome + Custom URL + Ready Brain 2 Qwen default)
- [x] Native MCP Client, `plugins/*.py` SDK & 1-click JSON Community Routine Marketplace
- [x] Hybrid Local Ollama + Official API (OpenAI / Gemini / Anthropic) Backend & Fast Router
- [x] Hidden Virtual Desktop (`CreateDesktopW`), Parallel Sub-Agents & UIA Tree / Screen-Diff Targeting
- [x] SQLite Self-Healing Selectors (WinRT OCR + Chrome DOM) & Watch-Me-Once Macro Recorder
- [x] 30-Second Onboarding Wizard, In-App GitHub Auto-Updater & Inno Setup Installer Recipe
- [ ] **Next:** Authenticode / Azure Trusted Signing certificate pipeline for zero-warning Windows SmartScreen installs

---

### 🛠 Core Stack

![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-000000?style=for-the-badge&logo=sqlite&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-000000?style=for-the-badge&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%2010%2F11-000000?style=for-the-badge&logo=windows&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=white)

<div align="center">
  <sub>© 2026 DynamicalStudios Private Limited · Hyderabad, India</sub>
</div>
