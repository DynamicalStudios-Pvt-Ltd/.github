<div align="center">
  <img src="https://raw.githubusercontent.com/DynamicalStudios-Pvt-Ltd/.github/main/assets/banner.svg" alt="DynamicalStudios Private Limited Banner" width="100%" />
</div>

<br/>

<div align="center">

[![Flagship Product](https://img.shields.io/badge/Flagship-Web--AI%20Body-ffffff?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body)
[![Latest Release](https://img.shields.io/github/v/release/DynamicalStudios-Pvt-Ltd/web-ai-body?style=for-the-badge&color=a78bfa&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/releases/latest)
[![Discussions](https://img.shields.io/badge/Community-Discussions-22c55e?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/discussions)
[![License: MIT](https://img.shields.io/badge/License-MIT-38bdf8?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/LICENSE)

</div>

---

## 🏢 About DynamicalStudios Private Limited

**DynamicalStudios Private Limited** is an AI software studio based in **Hyderabad, India**, focused on building **autonomous desktop agents, multi-model AI tooling, and human-friendly automation software**.

Our core philosophy is **local-first autonomy**: users shouldn't have to give up privacy, pay expensive per-token markups, or fight clunky terminal-only scripts just to let AI work across their Windows PC, browser, and mobile devices.

### Leadership
- **Founder & CEO:** [**@Luckyonegamer**](https://github.com/Luckyonegamer) (`DYNAMIC`) — Product Architect & Lead Builder, Hyderabad, India.

---

## 🚀 Flagship Product: [**Web-AI Body**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body)

[**⬇️ Download `Web-AI Body.exe` (Windows 10/11)**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/releases/latest)

**Web-AI Body** is our standalone pure-black Windows desktop agent that bridges web AI brains (**Gemini, ChatGPT, Claude, Grok, DeepSeek, and Perplexity**) directly to your operating system:

- **Built-in Multi-AI Windows:** Log in once inside the app (`data/webview_profile/`) — zero browser extensions required (optional Chrome Extension also included for active tab DOM control).
- **Dual-Brain Builder + Reviewer Mode:** Pair two different AIs (e.g., **ChatGPT + Claude** or **2× Gemini**) to write, run, test, and refine code automatically, with mid-run **Steer** and **Stop**.
- **Hina Interactive Companion:** Pure-black animated SVG desktop assistant with blinking, speech-synced TTS mouth animation, mood states, and playful clumsy reactions.
- **Background UI Automation & Offline OCR:** Click and type inside Windows apps via `UIAutomationClient` without hijacking your cursor, or read non-accessible screens with built-in **Windows WinRT OCR**.
- **Safety, Persistence & Remote Access:** Automatic file checkpoints + 1-click **Undo**, persistent **Cron & Folder Watchers**, `git_tool`, wake-word voice (`"Hey Body"`), PIN-protected **Phone Remote PWA + Live Clickable Screen**, **Telegram Bot** mobile-data bridge, and **Android ADB** support.

---

## 🧱 System Architecture

```mermaid
flowchart LR
  User["User (Desktop UI / Mini HUD / Wake-Word Voice / Phone PWA / Telegram)"] --> Core["Web-AI Body Engine (HTTP Bridge + Scheduler + Tray)"]
  Core --> B1["Brain 1 · Builder (Gemini / ChatGPT / Claude / Grok / DeepSeek / Perplexity)"]
  Core --> B2["Brain 2 · Reviewer (Dual-Brain Loop)"]
  Core --> PC["Windows OS (UIA Background Clicks, WinRT OCR, PowerShell, Files + Undo, Git)"]
  Core --> Browser["Chrome Extension (Active Tab Read & DOM Click/Type)"]
  Core --> Mobile["Android Phone (ADB Tap, Swipe, APK Install, Screenshot)"]
```

---

## 🗺 Roadmap

- [x] Standalone `Web-AI Body.exe` with pure-black WebView2 UI & System Tray
- [x] Built-in Multi-AI Brain Windows + Dual-Brain Builder/Reviewer orchestration
- [x] Background Windows UIA, offline WinRT OCR, 1-click File Undo, Persistent Cron & Watchers
- [x] PIN-locked Phone Remote PWA + Live Clickable Screen + Telegram & ADB
- [ ] **Next:** Official API-Key & Local Ollama Brain backend (commercial BYOK / SaaS-ready)
- [ ] **Next:** Windows Installer (`.msi` / Inno Setup) & In-App Auto-Updater via GitHub Releases

---

## 🔒 Security, Governance & Support

- **Local-First Guarantee:** Credentials, 6-digit remote PINs, session cookies, and screenshots remain strictly on the user's device and are never sent to external studio servers.
- 📄 [Security & Vulnerability Policy](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/SECURITY.md)
- 🤝 [Contributing Guidelines](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CONTRIBUTING.md)
- 📜 [Code of Conduct](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CODE_OF_CONDUCT.md)
- 💬 [Community Discussions](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/discussions)

---

### 🛠 Core Technologies

![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-000000?style=for-the-badge&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%2010%2F11-000000?style=for-the-badge&logo=windows&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=white)

<div align="center">
  <sub>© 2026 DynamicalStudios Private Limited · Hyderabad, India</sub>
</div>