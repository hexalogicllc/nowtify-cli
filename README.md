# nowtify CLI

The `nowtify` command-line tool for **[nowtify.me](https://nowtify.me)** — get one SMS
when your coding-agent sessions (Claude Code or Codex, any machine) have been idle past
your threshold.

This repository hosts the **prebuilt CLI binaries** only — the application source is private.

## Install

**macOS / Linux**
```sh
curl -fsSL https://nowtify.me/install.sh | bash
```

**Windows (PowerShell)**
```powershell
irm https://nowtify.me/install.ps1 | iex
```

Then authorize this machine and wire your agent hooks:
```sh
nowtify login     # opens your browser — no key to paste
nowtify install   # detects Claude Code / Codex and merges the hooks
```
