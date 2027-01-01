# 与行 ZeerGen — Local Multi-Agent AI Team Desktop Workspace

> **Put Claude Code, Codex, Antigravity, DeepSeek, Qwen, Ollama & Custom CLIs into one structured local AI team chat.**  
> **Official Store Hub / 官网与商店入口**: https://netzillastudio.com/zeergen/  
> **Download on itch.io (Free Edition + Pro)**: https://netzilla1130.itch.io/zeergen

*This is the official **release notes, checksums & issue tracker** repository for **与行 ZeerGen** (Formerly Huddle. Your existing data and license keys still work.). Core runtime binaries and encrypted UI assets are closed-source proprietary software of Netzilla Studio.*

![ZeerGen v0.2.7 Dictation & Read Aloud](screenshots/zeergen-voice-v027.png)
![ZeerGen v0.2.7 3-Member Product Team](screenshots/zeergen-team-v027.png)
![ZeerGen v0.2.7 English UI](screenshots/zeergen-en-team-v027.png)
![ZeerGen v0.2.7 Dark Mode](screenshots/zeergen-dark-v027.png)

## Official Downloads & Stores (Windows 10 / 11 · x64)

No binary installers are hosted in this repository. Get official packages from our stores:

- **itch.io (Global · Free Download + Pro, `$9.90` through January 14, then `$19.90`)**: https://netzilla1130.itch.io/zeergen
- **Mianbaoduo / 面包多 (Mainland China · Pro, `¥68` through January 14, then `¥128`, instant auto key delivery)**: https://mbd.pub/o/bread/YZaZm5dwZg==
- **Gumroad (Pro, `$9.90` through January 14, then `$19.90`, key emailed within 12 hours)**: https://xilingren.gumroad.com/l/huddle-pro
- **Official Store Hub / 国内及海外全渠道入口**: https://netzillastudio.com/zeergen/
- **Latest Release Notes & Checksums**: [`v0.2.7`](https://github.com/netzilla1130/zeergen-releases/releases/latest)

### SHA-256 Checksums (`v0.2.7`, Portable `.zip`, `234.9 MB`)
- **Free (`ZeerGen-Free-v0.2.7-win64.zip`)**: `56671f8545f6c6a8df1a418dec36ad0007be5553db135dccc4e46a155a74e9aa`
- **Pro (`ZeerGen-Pro-v0.2.7-win64.zip`)**: `df896ebf01855b1998524d23089c5fa505b4e99a7794db6cdccee2a3cdb7d30e`

```powershell
# Verify downloaded archive integrity on Windows PowerShell
Get-FileHash .\ZeerGen-Free-v0.2.7-win64.zip -Algorithm SHA256
Get-FileHash .\ZeerGen-Pro-v0.2.7-win64.zip -Algorithm SHA256
```

Extract the ZIP and run `ZeerGen\ZeerGen.exe`. Before updating from an older build, close the app and back up your `data/` folder next to the executable. Keys starting with `ZEERGEN-PRO-` or `HUDDLE-PRO-` both activate Pro offline.

## What's New in v0.2.7

- **Product Rename**: Now **ZeerGen (与行)**. Formerly Huddle. Your existing data and license keys still work.
- **Dictation & Read Aloud (Optional Pack)**: Record up to 45 s, transcribe locally into your draft, review before sending, and enable Read replies. Recognition and synthesis run locally; transcribed text still goes to the models you connect. No real-time voice calls yet.
- **Dictate & Auto-Send (Pro)**: Available in Pro chat-type scene rooms (pause ~0.7 s to auto-send, Keep as draft, interrupt readout by speaking).
- **Link / Import (Pro)**: Preview another work channel's summaries, tasks, and profiles; import once or stay continuously linked (up to 4 sources).
- **Approval Cards**: Structured numbered proposals with dependencies, mutually exclusive options, conflict blocking before sending, re-votes, and corrections (ZH/EN).
- **Scene Rooms (Pro) & Preset Groups**: Nine scene templates; Product team preset in both editions; Friends, Study group, and Life planning unlocked with Pro.
- **Hud Emoji**: 60 inline stickers.
- **More**: Channel Markdown export, channel leads with member names/roles, and access controls for text-only API members.

## Free vs Pro (One-Time Lifetime License)
- **Free (`$0` Forever)**: 1 work channel (with the Product team preset), up to 3 active AI members, full group chat, approval cards, Dictation & read aloud (optional pack: record, review, send), Hud emoji, 3 themes, ZH/EN UI, local Skills, Markdown export.
- **Pro (New Year price `$9.90` / `¥68` through January 14, then `$19.90` / `¥128`)**: Unlimited channels, 9 scene rooms, Friends / Study group / Life planning preset groups, Dictate & auto-send, Link / Import (up to 4 sources), unlimited AI members, custom team logo upload, Tool Plugins (CLI, scripts, webhooks), Self-Iteration Workshop, and Team Blueprint export/import (saved API keys left out, preview before saving).

## Privacy & Network
ZeerGen keeps your chats and settings on your PC and talks directly to the AI services you connect. It also goes online for these:
- **Update checks**: At startup it checks `dl.netzillastudio.com` for the latest version (sending only app version and store channel), and checks `registry.npmjs.org` (or `registry.npmmirror.com`) for new CLI tool versions at startup and about every six hours. If Claude Code is installed, ZeerGen runs it to read available models, and Claude Code connects to Anthropic on its own. One switch turns all of these off.
- **Quota lookup (optional, off in new installs)**: Stays on if upgrading from an earlier version; can be toggled off above the member list. Reads local CLI sign-in credentials (such as Claude Code and Codex) and sends them only to their own official services to display remaining quota.
- **Voice pack (optional)**: Downloads from Hugging Face and GitHub when you install it.

ZeerGen is not affiliated with Anthropic, OpenAI or Google. Product names belong to their owners.

## Voice Pack Attribution
Voice is optional and not bundled. With Python 3.14 x64 installed, quit ZeerGen and run `python install_voice.py` from the app folder, then restart.
The optional voice pack uses [SenseVoiceSmall](https://huggingface.co/FunAudioLLM/SenseVoiceSmall) by FunAudioLLM / FunASR, Alibaba Group ([ONNX int8 conversion by csukuangfj](https://huggingface.co/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17), [FunASR Model License v1.1](https://github.com/QwenAudio/SenseVoice/blob/main/MODEL_LICENSE.md)) and [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) by hexgrad (Apache 2.0).

## Feedback & Issues
Please open an [Issue](https://github.com/netzilla1130/zeergen-releases/issues) with your version info and steps to reproduce.

---
**本产品由乐斯拉工作室开发 · Originally developed by Netzilla Studio**  
https://netzillastudio.com/zeergen/
