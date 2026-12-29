# 同窗 Huddle — Local Multi-Agent AI Team Desktop Studio

> **Put Claude Code, Codex, Antigravity, DeepSeek, Qwen, Ollama & Custom CLIs into one structured local AI team chat.**  
> **Official Store Hub / 官网与商店入口**: https://netzillastudio.com/huddle/  
> **Download on itch.io (Free Demo + Pro)**: https://netzilla1130.itch.io/huddle

*This is the official **release notes, checksums & issue tracker** repository for 同窗 (Huddle). Core binaries and encrypted assets are closed-source proprietary software of Netzilla Studio.*

![Huddle Batch Yes/No Decisions](screenshots/01_zh_yesno_batch_ready.png)
![Huddle Right-Aligned Admin & Custom Avatars](screenshots/03_right_admin_comic_avatars.png)
![Huddle English UI](screenshots/04_en_light_1440.png)

## Official Download & Stores (Windows 10 / 11 · x64)

- **itch.io (Global · Free Download + `$29` Lifetime Pro Key)**: https://netzilla1130.itch.io/huddle
- **Mianbaoduo / 面包多 (Mainland China · `¥128` Lifetime Pro, instant auto key delivery)**: https://mbd.pub/o/bread/YZaZm5dwZg==
- **Gumroad ($29 lifetime Pro, key emailed within 12 hours)**: https://xilingren.gumroad.com/l/huddle-pro
- **Official Store Hub / 国内及海外全渠道入口**: https://netzillastudio.com/huddle/
- **Latest Release Notes & Checksums**: [`v0.2.3`](https://github.com/netzilla1130/huddle-releases/releases/latest)
- **SHA-256 (`Huddle-v0.2.3-win64.zip`, `273.3 MB`)**: `a03de3d362fb1d8b6c163e5efecb31d88b9a76f6f681ff23b17897179d24bb0a`

```powershell
# Verify downloaded archive integrity on Windows PowerShell
Get-FileHash .\Huddle-v0.2.3-win64.zip -Algorithm SHA256
```

## What's New in v0.2.3

- **New Pop-Art Comic App Icon**: Updated the official Huddle desktop icon, installer icon, favicon, and default brand mark.
- **Desktop Pro License Activation Fix**: Fixed desktop administrator write interceptor permissions for `/api/license` and `/api/license/activate` so offline Pro activation and deactivation work smoothly inside the desktop window.
- **One-Click Copy on Code Blocks**: Added a `Copy / 复制` button to every fenced code block without accidentally triggering the full-text report overlay.
- **Adapter & Indexing Improvements**: Honored custom Codex CLI binary paths, custom MiniMax data directories for quota polling, and shallow-first Markdown indexing for project knowledge folders.
- Before updating, close Huddle and back up `data/`. Keep your existing `data/` folder next to `Huddle.exe` to preserve settings and chats.

## Team features
- **Unified `[Yes | No]` (`是 / 否`) Batch Decision Controls**: Single-item PM questions send immediately; multi-item lists stage every decision inline (clicking `No` opens a centered modal with Enter-to-save and one-click alternative option chips) and send one structured reply together — plus one-click **Approve All & Send**.
- **WeChat-Style Right-Aligned Admin Chat & Comic Speech Tails**: Admin bubbles align right with crisp comic dialogue tails linking avatars to bubbles across Light, Warm, and Dark themes.
- **Custom & AI Self-Set Avatars (Included in Free Edition)**: Click any avatar (or `More → Custom Avatars`) to upload PNG/JPG/WebP/GIF/SVG, pick Emoji+color presets, or lock an agent's avatar. Unlocked AI agents can self-set their own avatar via `[SET_AVATAR: ...]` (with strict server-side SVG XSS sanitization).
- **Layout Polish**: Improved header readability at `1440px` EN and `1280×800` narrow viewports.

## Core Highlights
- **PM-First Multi-Agent Orchestration**: One PM breaks down work, delegates to specialists, folds long outputs into report cards, and prevents file collisions with Resource Locks.
- **Real-Time Admin Override**: Override any agent's model & thinking effort on the fly.
- **BYOK & 100% Local**: Zero telemetry, portable `data/` folder, supports local CLIs + any OpenAI-compatible API.
- **Free Edition + Offline Ed25519 Pro License**: Generous Free edition forever (`1` channel, up to `3` editable/swappable active agents, full batch Yes/No + custom avatars); one-time offline Pro key unlocks unlimited channels, unlimited agents, custom team logo, Tool Plugins & MCP JSON import, Self-Iteration Workshop, and sanitized Team Blueprints.

## Editions
- **Free**: Download & run right away from [itch.io](https://netzilla1130.itch.io/huddle) — no account required.
- **Pro (Lifetime)**: Available via [itch.io](https://netzilla1130.itch.io/huddle) · [Gumroad](https://xilingren.gumroad.com/l/huddle-pro) · [Official Store Hub](https://netzillastudio.com/huddle/#pricing).

## Feedback & Bug Reports
Please open an [Issue](https://github.com/netzilla1130/huddle-releases/issues) with your `Huddle.exe --version` output and steps to reproduce.

---
**本产品由乐斯拉工作室开发 · Originally developed by Netzilla Studio**
