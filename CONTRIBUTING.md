# Contributing to DynamicalStudios Private Limited

Thank you for helping improve our projects!

## How to Contribute

1. **Fork** the repository and create a descriptive branch (`feat/add-provider` or `fix/ocr-bounds`).
2. **Keep secrets & runtime data out of commits:** Never commit `data/`, `screenshots/`, `dist/`, or API keys.
3. **Test locally** on Windows 10/11 (`python -m py_compile` + launching `body_app.py`) before opening a Pull Request.
4. **Open a Pull Request** describing what changed and why.

## Coding Standards

- Keep modules focused and readable (`pc_tools.py`, `memory_store.py`, `brain_webview.py`, `telegram_bridge.py`).
- Avoid adding external dependencies when Windows built-ins or Python standard library handle the job cleanly.
