<div align="center">
  <img src="https://raw.githubusercontent.com/DynamicalStudios-Pvt-Ltd/.github/main/assets/banner.svg" alt="DynamicalStudios Private Limited Banner" width="100%" />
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

**DynamicalStudios Private Limited** is an AI systems and software studio headquartered in **Hyderabad, India**, building **local-first autonomous desktop agents, extensible multi-model orchestration systems, and interactive 3D human-AI companions**.

### Leadership & Contact
- **Founder & CEO:** [**Dynamic**](https://github.com/Luckyonegamer) — Systems Architect & Lead Developer (`Hyderabad, India`)
- **Organization Home:** [github.com/DynamicalStudios-Pvt-Ltd](https://github.com/DynamicalStudios-Pvt-Ltd)
- **Community & Support:** [GitHub Discussions](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/discussions) · [Bug Reports](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/issues/new?template=bug_report.yml) · [Feature Requests](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/issues/new?template=feature_request.yml)

---

## ⚙️ Engineering Pillars

| Pillar | How We Build It |
| --- | --- |
| **1. Hybrid Zero-Lock-In Brains** | Run free persistent **WebView2 / Chrome** AI sessions (**Gemini, ChatGPT, Claude, Grok, DeepSeek, Perplexity, Copilot, Le Chat, Qwen, or any Custom URL**), offline **Ollama**, or **OpenAI / Gemini / Anthropic** REST APIs side by side. |
| **2. Open Extensibility (`MCP` + `Plugins`)** | Native **Model Context Protocol (MCP)** stdio/HTTP JSON-RPC 2.0 client + drop-in **`plugins/*.py` SDK** + 1-click JSON **Community Routine Marketplace**. |
| **3. True Background & Self-Healing OS Engine** | Win32 **`CreateDesktopW`** isolated hidden desktops, **UIA Tree First** queries, `ImageChops` cropped screen diffs, offline **WinRT OCR** fallback, and **SQLite (`hina_selectors.db`)** self-healing selector memory. |
| **4. Adaptive 3D Companion Experience** | Bundled offline `Three.js` + `@pixiv/three-vrm` **Hina** with 8+ expressions, Hermes-style preference learning, custom prompts, Desktop Companion mode, and as-is **`.vrm` / `.glb` / `.gltf`** avatar support. |

---

## 🌸 Flagship Product: [**HINA v2.0.0**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA)

[**⬇️ Download `HINA.exe` (Windows 10/11)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/releases/latest) · [**📝 Release Notes (`v2.0.0`)**](https://github.com/DynamicalStudios-Pvt-Ltd/HINA/releases/tag/v2.0.0)

### What Makes HINA v2.0 Stand Out
- **Ecosystem Multipliers:** Connect **MCP servers** (GitHub, filesystem, Postgres, Slack), drop custom Python tools into `plugins/`, or share/import **`.json` Routine Packs** with 1-click installs inside **Routines**.
- **Parallel Swarm & Hidden Virtual Desktop:** Spawn up to 4 concurrent tool/LLM sub-agents (`spawn_subagents`) or isolate app workflows on a hidden Windows desktop (`CreateDesktopW`) without touching your cursor or active windows.
- **Persistent Learning & Macro Recording:** Click **`⏺ Rec`** (**Watch Me Once**) to capture a manual click workflow and convert it into an editable Routine, while SQLite + WinRT OCR repairs broken UI/DOM selectors automatically.
- **Instant Onboarding & In-App Updates:** 30-second first-launch wizard probes Ollama/WebUI/Plugins/Phone PIN automatically, paired with a GitHub Releases self-updater and Inno Setup installer script (`installer/HINA_Setup.iss`).
- **Dual-Brain & Anywhere Control:** Builder ↔ Reviewer loops with mid-run **Steer**, `"Hey Hina"` voice wake word, PIN-locked **Phone Remote PWA** (**Live Clickable Screen**), **Telegram Bot**, and **Android ADB**.

---

## 🧱 Architecture Diagram (v2.0)

```mermaid
flowchart LR
  User["User (Desktop 3D UI / Macro Recorder / Voice / Phone PWA / Telegram)"] --> Core["HINA v2.0 Core (0.0.0.0:8765 · Scheduler · Self-Updater)"]
  Core --> WebBrains["Free Browser Brains (WebView2 / Chrome Bridge · 9+ Providers & Custom URL)"]
  Core --> DirectLLM["Hybrid Direct LLM (Local Ollama + OpenAI / Gemini / Anthropic APIs)"]
  Core --> Ext["Ecosystem (MCP JSON-RPC 2.0 · plugins/*.py SDK · Routine Packs)"]
  Core --> Exec["OS & Background Engine (UIA Tree · Screen-Diff · CreateDesktopW · Parallel Subagents)"]
  Core --> Heal["Persistent Memory (memory.json Preferences + SQLite Self-Healing Selectors)"]
  Core --> Mobile["Chrome DOM Self-Healing & Android ADB"]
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

- [x] Standalone `HINA.exe` (`PyInstaller` + pure-black WebView2 + System Tray)
- [x] Interactive 3D Anime Hina Companion (`Three.js` + `.vrm`/`.glb`/`.gltf` as-is + Desktop Companion)
- [x] Built-in Multi-AI Windows + Custom Chatbot URLs + Dual-Brain Builder/Reviewer orchestration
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
