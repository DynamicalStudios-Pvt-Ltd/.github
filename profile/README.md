<div align="center">
  <img src="https://raw.githubusercontent.com/DynamicalStudios-Pvt-Ltd/.github/main/assets/banner.svg" alt="DynamicalStudios Private Limited Banner" width="100%" />
</div>

<br/>

<div align="center">

[![Flagship Product](https://img.shields.io/badge/Flagship-Web--AI%20Body-ffffff?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body)
[![Latest Release](https://img.shields.io/github/v/release/DynamicalStudios-Pvt-Ltd/web-ai-body?style=for-the-badge&color=a78bfa&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/releases/latest)
[![User Guide](https://img.shields.io/badge/Docs-User%20Guide-38bdf8?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/docs/USER_GUIDE.md)
[![Architecture](https://img.shields.io/badge/Docs-Architecture-22c55e?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/docs/ARCHITECTURE.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-f472b6?style=for-the-badge&labelColor=000000)](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/LICENSE)

</div>

---

## 🏢 About DynamicalStudios Private Limited

**DynamicalStudios Private Limited** is an AI systems and software studio headquartered in **Hyderabad, India**, building **local-first autonomous desktop agents, multi-model collaboration tools, and interactive human-AI interfaces**.

### Leadership & Contact
- **Founder & CEO:** [**@Luckyonegamer**](https://github.com/Luckyonegamer) — Systems Architect & Lead Developer (`Hyderabad, India`)
- **Organization Home:** [github.com/DynamicalStudios-Pvt-Ltd](https://github.com/DynamicalStudios-Pvt-Ltd)
- **Community & Support:** [GitHub Discussions](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/discussions) · [Bug Reports](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/issues/new?template=bug_report.yml) · [Feature Requests](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/issues/new?template=feature_request.yml)

---

## ⚙️ Engineering Pillars

| Pillar | How We Build It |
| --- | --- |
| **1. Local-First Privacy** | Runtime state—logins (`data/webview_profile/`), 6-digit LAN PINs, backups, schedules, and screenshots—never leaves the user's machine. |
| **2. Zero-Lock-In Multi-AI** | Supports **Gemini, ChatGPT, Claude, Grok, DeepSeek, and Perplexity** inside built-in app windows or via our Chrome Extension. |
| **3. Safe, Reversible Action** | Pre-edit file checkpoints with 1-click **Undo**, Recycle Bin deletion, mid-run **Steer**, and instant **Stop** controls. |
| **4. Real OS Native Integration** | Windows UI Automation (`InvokePattern` / `ValuePattern`), offline Windows WinRT OCR, Win32 controls, System Tray, and Android ADB. |

---

## 🚀 Flagship Product: [**Web-AI Body**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body)

[**⬇️ Download `Web-AI Body.exe` (Windows 10/11)**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/releases/latest)

### Key Use Cases
- **Dual-Brain Coding & Testing (`Builder + Reviewer`):** Brain 1 writes files and executes tests locally; Brain 2 inspects real test output and pushes refinements across configurable rounds while you **Steer** mid-run.
- **Hands-Free Desktop Pilot (`"Hey Body"`):** Speak commands via always-on wake-word filtering, hear TTS updates from **Hina**, and let background UIA click buttons without stealing your cursor.
- **Pocket Control Anywhere:** Open the PIN-protected **Phone Remote PWA** over Wi-Fi for **Live Clickable Screen** access, or connect **Telegram Bot** (`sendPhoto` + commands) for mobile-data control.
- **Persistent Workflows:** Automate daily cleanups, `watch_folder` triggers, and 1-click **Routines** stored locally in `data/schedules.json`.

---

## 🧱 Architecture Diagram

```mermaid
flowchart LR
  User["User (Desktop / Mini HUD / Wake-Word Voice / Phone PWA / Telegram)"] --> Core["Web-AI Body Core (0.0.0.0:8765 · Tray · Scheduler)"]
  Core --> B1["Brain 1 · Builder (Gemini / ChatGPT / Claude / Grok / DeepSeek / Perplexity)"]
  Core --> B2["Brain 2 · Reviewer (Dual-Brain Loop)"]
  Core --> PC["Windows OS (UIA Background Clicks, WinRT OCR, PowerShell, Files + Undo, Git)"]
  Core --> Browser["Chrome Extension (Active Tab Read & DOM Click/Type)"]
  Core --> Mobile["Android Phone (ADB Tap, Swipe, APK Install, Screenshot)"]
```

---

## 📚 Documentation & Governance Index

- 📘 [**User Guide & FAQ**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/docs/USER_GUIDE.md)
- 🏗 [**Technical Architecture & API Reference**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/docs/ARCHITECTURE.md)
- 📝 [**Changelog (`v1.0.0`)**](https://github.com/DynamicalStudios-Pvt-Ltd/web-ai-body/blob/main/CHANGELOG.md)
- 🔒 [**Security & Vulnerability Policy**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/SECURITY.md)
- 🤝 [**Contributing Guidelines**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CONTRIBUTING.md)
- 📜 [**Code of Conduct**](https://github.com/DynamicalStudios-Pvt-Ltd/.github/blob/main/CODE_OF_CONDUCT.md)

---

## 🗺 Studio Roadmap

- [x] Standalone `Web-AI Body.exe` (`PyInstaller` + pure-black WebView2 + System Tray)
- [x] Built-in Multi-AI Windows + Dual-Brain Builder/Reviewer orchestration
- [x] Background UIA, offline WinRT OCR, 1-click Undo, Persistent Cron & Watchers
- [x] PIN-locked Phone Remote PWA + Live Clickable Screen + Telegram & ADB
- [ ] **Next:** Official API-Key (Gemini / OpenAI / Anthropic) & Local Ollama Brain backend
- [ ] **Next:** Signed Windows Installer & In-App Auto-Updater via GitHub Releases

---

### 🛠 Core Stack

![Python](https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-000000?style=for-the-badge&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows%2010%2F11-000000?style=for-the-badge&logo=windows&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-000000?style=for-the-badge&logo=githubactions&logoColor=white)

<div align="center">
  <sub>© 2026 DynamicalStudios Private Limited · Hyderabad, India</sub>
</div>