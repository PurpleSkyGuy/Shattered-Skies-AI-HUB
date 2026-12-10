<div align="center">

# ⚡ Shattered Skies AI HUB

**Every top AI model. One window. Priced clearly.**

![Version](https://img.shields.io/badge/version-1.1.0-f0e08f?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-supported-6366f1?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-supported-6366f1?style=flat-square)
![Android](https://img.shields.io/badge/Android-WIP-86efac?style=flat-square)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-fca5a5?style=flat-square&labelColor=000000&logo=shield&logoColor=dc2626)

</div>

---

## What it is

Shattered Skies AI HUB is a private desktop and mobile chat app that puts ChatGPT, Claude, Gemini, DeepSeek, Grok and 10 more AI companies in a single interface. Instead of paying for several subscriptions, you pay only for what you use. The app routes each question to the cheapest model that can handle it, and it shows exactly what every reply cost.

Everything runs on your device. There are no accounts, no servers and no tracking. Your keys and chats never leave your machine except to reach the AI provider you chose.

---

## ✨ Highlights

- 🧠 **15 AI companies, hundreds of models**, plus a live list of every free model
- 💰 **Cheapest-first routing**, so simple questions never hit expensive models
- 📊 **Cost on every reply**, with savings measured against Premium models
- 🛑 **Spending cap** that automatically steps down to cheaper models
- 📎 **Files, PDFs and images**, read on your device
- 🎙️ **Voice in and out**, with dictation that works offline
- 🔄 **Auto-updates** on desktop

---

## 🧭 Smart model routing

| Mode | How it works |
|---|---|
| **Manual** | You pick the company and the model. Your favorite models are pinned at the top. |
| **Auto-pick** | Reads your prompt (code, writing, reasoning, long document or quick fact) and how hard it is, then picks the best-suited company and price tier. No extra cost to decide. |
| **Cascade** | Starts with the cheapest suitable model and climbs only if the answer fails quality checks: empty, cut off, refused, too short, or code requested but missing. Hard prompts skip straight to Premium. |
| **Compare** | Sends one question to up to 3 free models side by side. Pick the answer you like and keep chatting from it. Always free. |

**Automatic fallbacks.** If a free model is busy or rate limited, the app retries other free models (0 to 5 tries, your choice). If a paid model fails, it steps down a tier instead of leaving you with an error. Every switch is shown in the reply.

**Retry with another tier.** One click re-asks the last question at Budget, Balanced or Premium and replaces the answer.

---

## 💰 Cost control

- **Price tiers:** Budget, Balanced and Premium, worked out per company from live prices, plus Free
- **Per-reply cost and savings,** compared with the median Premium model
- **Top bar totals:** actual spend, Premium baseline, total saved and spend in the last 3 hours
- **3-hour spending cap:** at 70% of the cap Premium is turned off, and at 90% only Budget models run
- **Context budget:** long chats send only the newest messages that fit your token budget and shorten very long older ones, so every message doesn't re-send the whole chat
- **Big-message warning** with an estimated cost before you send
- **Long-chat nudge:** one click starts a new chat seeded with a summary written by the cheapest available model
- **Usage page:** spend per day for the last 14 days, spend per model, and tokens in and out
- **Presets:** save a mode, model, short instruction and tier cap, and switch with one click

---

## 🔑 Models and keys

**One key covers everything.** An OpenRouter key unlocks every supported model, including free ones.

**Supported companies:** OpenAI (ChatGPT), Anthropic (Claude), Google (Gemini), DeepSeek, xAI (Grok), Mistral, Qwen, NVIDIA (Nemotron), Meta (Llama and Muse), Perplexity (Sonar), Moonshot (Kimi), Z.ai (GLM), MiniMax and Cohere (Command).

**Direct keys (optional):** add your own key for any of 14 providers to call them directly and skip the gateway fee. Keys are checked as you add them. You can also add any **custom OpenAI-compatible provider** by its address.

**Live model list:** the catalog refreshes on its own (every 30 minutes by default), so new models show up without an app update.

---

## 💬 Chat experience

- **Streaming replies** with Markdown, tables and syntax-highlighted code with copy buttons
- **Stop** a reply mid-way (button or Esc) and keep what was written
- **Edit and resend** any message. Replies after it are replaced.
- **Favorites:** star models to pin them in a group at the top
- **Global instruction** sent with every chat, or a separate one per preset
- **Fine-tuning:** temperature, max reply length, send key (Enter or Ctrl+Enter)

### 📎 Files, PDFs and images
- Up to **6 attachments** per message, by button, drag and drop, or paste
- **Text and code files** in 40+ formats, up to 1.5 MB each
- **PDFs** are read as text on your device (up to 150 pages), so there's no upload fee
- **Images** (up to 4) are resized on your device and sent only to models that can see them. Auto-pick and Cascade pick a vision model for you.

### 🌐 Web search
- Optional, off by default, and turned off again after a restart
- Adds live search results to answers for about $0.007 per question

### 🎙️ Voice
- **Dictation:** uses the browser's speech service where it's available. Otherwise it records and transcribes **on your device** with a small Whisper model (about 40 MB, downloaded once, then works offline).
- **Listen:** reads any reply aloud

---

## 🗂️ Organize and customize

- **Chat history** saved locally, with rename and delete
- **Search** across chat titles and message text, with snippets of each match
- **Backup and restore** all chats as a JSON file (keys are never included)
- **Export** a single chat as Markdown
- **Auto-delete** chats older than a set number of days
- **Display:** font size (small, normal, large) and compact mode
- **Erase all data** in one click

---

## 🖥️ Desktop extras

- **System tray:** closing the window hides the app, and the tray menu reopens or quits it
- **Start with computer:** launches hidden in the tray (Windows and Linux)
- **Remembers** window size and position
- **Single instance:** opening it twice brings the existing window forward
- **Host allow-list:** direct-key calls can only reach known provider addresses, and custom ones need your approval
- **Auto-update** from this repo's releases

### ⌨️ Shortcuts

| Keys | Action |
|---|---|
| `Ctrl` + `N` | New chat |
| `Ctrl` + `K` | Search chats |
| `Ctrl` + `,` | Settings |
| `Ctrl` + `Enter` | Save an edited message |
| `Esc` | Stop the reply or close a window |

---

## 📱 Platforms

| Platform | Format | Status | Updates |
|---|---|---|---|
| Windows | Installer (.exe) | ✅ Ready | Automatic |
| Linux (incl. SteamOS) | AppImage | ✅ Ready | Automatic |
| Android | APK | 🚧 Work in progress | In-app notice |
| Phone home screen | Web app | 🚧 Work in progress | On re-upload |

> 🚧 **Android and the phone web app are still being tested.** Expect rough edges, and these builds may be missing from some releases.

---

## 📦 Download

Get the latest build from **[Releases](../../releases/latest)**.

### 🪟 Windows
1. Download `ShatteredSkiesAIHUB-Setup-x.x.x.exe`
2. Run it. If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the installer isn't code-signed).

### 🐧 Linux (incl. Steam Deck)
1. Download `ShatteredSkiesAIHUB.AppImage` and move it somewhere permanent, such as `~/Applications`
2. Make it runnable: right-click → **Properties → Permissions → Is executable**, or run `chmod +x ShatteredSkiesAIHUB.AppImage`
3. Double-click it to start
4. **Steam Deck Game Mode:** in Desktop Mode open Steam → **Games → Add a Non-Steam Game**, then browse to the AppImage

> If it won't open, install `libfuse2` (needed on some newer distros, such as Ubuntu 22.04+), or run it with `--appimage-extract-and-run`. If the window is blank, add `--no-sandbox`.

### 🚀 First run
Open **Settings**, paste your OpenRouter key (from openrouter.ai) or add a direct key, and start chatting. To try it at no cost, turn on **Include free models**.

---

## 🔒 Privacy

- API keys, chats, settings and images are stored **only on your device**
- No accounts, servers, analytics or tracking
- Requests go straight from your device to the AI provider you picked
- Backups contain chats only, never keys
- Free models may log prompts, so keep private data out of them

---

## 🔄 Updates

The desktop apps (Windows and Linux) check this repo when they start and every 6 hours. They download new versions in the background and show **Restart now** when they're ready. If you choose Later, the update installs the next time you quit. Automatic checks can be turned off in **Settings → Updates**.

---

<div align="center">

This repository hosts release builds only.

🤖 **AI-assisted, not vibe-coded.** AI helped write the code. Every feature was planned, reviewed and tested by me.

**© 2026 Spears [Shattered Skies]. All rights reserved.**
No permission is granted to copy, modify, or distribute this software.

</div>
