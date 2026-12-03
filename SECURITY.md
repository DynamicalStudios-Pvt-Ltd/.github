# Security Policy

## Local-First Privacy Architecture

DynamicalStudios Private Limited designs desktop tools so sensitive runtime state stays strictly on your own machine:

- Persistent sessions (`data/webview_profile`), Phone Remote 6-digit PINs, Telegram tokens, backups, and screenshots are excluded from version control and never transmitted to DynamicalStudios servers.
- LAN Phone Remote access requires your 6-digit PIN (`X-Body-Pin`) and can be disabled anytime.

## Reporting a Vulnerability

If you discover a security vulnerability in any DynamicalStudios Private Limited repository:

1. **Do not** open a public issue with exploit details.
2. Open a private GitHub Security Advisory via the repository's **Security** tab (or contact the maintainers directly via GitHub).
3. Include clear reproduction steps and affected versions so we can issue a fix promptly.
