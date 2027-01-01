# Changelog — 与行 ZeerGen

## v0.2.7 (2027-01-01)
- **Product Rename**: Formerly Huddle. Your existing data and license keys still work. Keys starting with `ZEERGEN-PRO-` or `HUDDLE-PRO-` both activate Pro.
- **Dictation & Read Aloud (Optional Pack)**: Local speech transcription (up to 45 s into draft, review before sending) and Read replies. Recognition and synthesis run on your PC; transcribed text still goes to the models you connect. Optional pack installs separately via `python install_voice.py` (Python 3.14 x64).
- **Dictate & Auto-Send (Pro)**: Pause ~0.7 s to auto-send in Pro chat-type scene rooms, Keep as draft, and interrupt readout by speaking.
- **Link / Import (Pro)**: Preview, import once, or stay continuously linked with up to 4 work channels (`#channelID` references).
- **Approval Cards**: Numbered structured proposals with dependencies, mutually exclusive options, conflict blocking before submission, re-votes, and corrections (ZH/EN).
- **Scene Rooms (Pro) & Preset Groups**: Nine scene templates; Product team preset in both editions, Friends / Study group / Life planning unlocked with Pro.
- **Hud Emoji**: 60 inline stickers.
- **More**: Channel Markdown export, channel leads with per-channel member names/roles, access controls for text-only API members, and improved CLI re-authorization prompts on network/login failures.

## v0.2.3 (2026-12-28)
- **New Pop-Art Comic App Icon**: Updated the official Huddle desktop icon,
  installer icon, favicon, and default brand mark to the new comic-bubble art.
- **Desktop Pro License Activation Fix**: Allowed `/api/license` &
  `/api/license/activate` through the desktop administrator write interceptor
  so offline Pro license activation and deactivation work smoothly inside the
  desktop window.
- **One-Click Copy on Code Blocks**: Added a `复制 / Copy` button to every
  fenced code block without accidentally triggering the full-text report view.
- **Adapter & Indexing Improvements**: Honored custom Codex CLI binary paths,
  custom MiniMax `adapter_opts` data directories for quota polling, and
  shallow-first Markdown indexing for project knowledge folders.

## v0.2.2 (2026-12-28)
- Fixed desktop avatar uploads, emoji changes, locking and reset for admins and AI members.
  The app now shows readable upload errors and keeps browser administrator checks in place.
- Huddle can check for updates on startup and open your original download channel.
  Click the version in the sidebar to check manually or turn off automatic checks.

## v0.2.1 (2026-12-27)
- **Unified Yes / No (`是 / 否`) Batch Decision Controls**: Replaced consent
  variants with compact `[ 是 | 否 ]` (`[ Yes | No ]`) segmented buttons.
  Single items send in one click; multi-item PM proposals batch cleanly with
  one-click `全选是并发送` (`Approve All & Send`), centered objection input modal
  for `否` (with quick-pick alternative chips and Enter-to-save), and
  `发送已选 (k/N)` so you never mis-send half-finished choices.
- **Right-Aligned Admin Chat & Comic Speech Bubbles**: Admin messages now
  align to the right (WeChat style) with geometric comic dialogue tails
  connecting every avatar and bubble across Light / Warm / Dark themes.
- **Custom & AI Self-Set Avatars (Free)**: Upload images or pick emoji+color
  presets for yourself and every AI member (click any avatar directly), plus
  let unlocked AI agents set their own avatar via `[SET_AVATAR: ...]`
  (emoji, local image path, or server-sanitized inline SVG).
- **EN Header Polish**: Wider room-title protection at 1440px in English UI.

## v0.2.0 (2026-12-27)
- **PM Yes/No Quick-Confirm Buttons**: Automatic inline one-click confirm buttons
  (`同意 / 行 / 好 / 可以` in Chinese, `Approve / OK` in English) after PM
  recommendations and Yes/No questions, sending a scoped reply while keeping
  disagreements one click away via the message `#id` tag.
- **Free & Pro Offline Ed25519 Licensing**: Generous Free Edition (1 channel +
  up to 3 editable/swappable AI agents + full chat & quick-confirm UX) plus
  buy-once Pro Edition verified 100% offline with zero telemetry or cloud login.
- **Complete Bilingual (ZH/EN) UI**: Full English UI localization across main
  chat, Command Deck, Onboarding card, Team Studio, and Upgrade modal.
- **Security Hardening**: Protected `license.json` and private key extensions
  from `/api/file/read`, gated legacy `/api/tools` write endpoint, and bundled
  EULA `LICENSE.txt` & `CHANGELOG.md`.

## v0.1.0 (2026-12-27)
- Initial closed-source Windows desktop release with custom team branding,
  multi-protocol AI agent connectors (Claude Code, Codex, Antigravity,
  OpenAI-compatible APIs, Custom CLI), Tool Plugins & MCP JSON import,
  Self-Iteration Workshop, and Sanitized Blueprint export/import.
