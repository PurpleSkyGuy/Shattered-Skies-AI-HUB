<div align="center">

# ⚡ Shattered Skies AI HUB

**Every top AI model. One window. Priced clearly.**

![Version](https://img.shields.io/badge/version-1.1.1-f0e08f?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-supported-6366f1?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-supported-6366f1?style=flat-square)
![Android](https://img.shields.io/badge/Android-supported-6366f1?style=flat-square)
![License](https://img.shields.io/badge/license-all%20rights%20reserved-fca5a5?style=flat-square&labelColor=000000&logo=shield&logoColor=dc2626)

</div>

---

## What it is

Shattered Skies AI HUB is a chat app for Windows, Linux and Android that puts ChatGPT, Claude, Gemini, DeepSeek, Grok and 10 more AI companies in a single interface, plus free local models running on your own PC. Instead of paying for several subscriptions, you pay only for what you use. The app routes each question to the cheapest model that can handle it, shows what a message will cost before you send it, and shows exactly what every reply cost.

Everything runs on your device. There are no accounts, no servers and no tracking. Your keys and chats never leave your machine except to reach the AI provider you chose.

---

## ✨ Highlights

- 🧠 **15 AI companies, hundreds of models**, plus a live list of every free model
- 🏠 **Local models** through Ollama or LM Studio: $0, and nothing leaves your PC
- 💰 **Cheapest-first routing** that learns from your 👍 / 👎
- 🔮 **Cost preview** before you send, on Budget, Balanced and Premium
- 🛑 **3-hour cap plus daily and monthly budgets** that step down to cheaper models
- 📈 **Savings report** and **price-drop alerts**
- 🌿 **Answer branching**, **second opinions**, **personas** and a **/ prompt library**
- 📌 **Pins, folders and tags**, 👻 **temporary chats** and **PDF export**
- 📎 **Files, PDFs and images**, read on your device
- 🎙️ **Voice in and out**, with dictation that works offline
- 🔄 **Auto-updates** on desktop

---

## 🧭 Smart model routing

| Mode | How it works |
|---|---|
| **Manual** | You pick the company and the model. Favorites are pinned at the top. Local models live here too. |
| **Auto-pick** | Reads your prompt (code, writing, reasoning, long document or quick fact) and how hard it is, then picks the best-suited company and price tier. No extra cost to decide. |
| **Cascade** | Starts with the cheapest suitable model and climbs only if the answer fails quality checks: empty, cut off, refused, too short, or code requested but missing. Hard prompts skip straight to Premium. |
| **Compare** | Sends one question to up to 3 free models side by side. Pick the answer you like and keep chatting from it. Always free. |

**Learns what you like.** Rate replies 👍 or 👎. Two net 👍 for a company on a kind of question adds it to Auto-pick's shortlist, and two net 👎 drops it. Ratings stay on your device and can be reset any time.

**Automatic fallbacks.** If a free model is busy or rate limited, the app retries other free models (0 to 5 tries, your choice). If a paid model fails, it steps down a tier instead of leaving you with an error. Every switch is shown in the reply.

**Retry with another tier.** One click re-asks at Budget, Balanced or Premium. Earlier answers are kept, so you can flip between them with ◀ 1/3 ▶.

**Second opinion.** One click asks a model from a different company to check the last answer and point out mistakes.

---

## 💰 Cost control

- **Cost preview:** a line under the message box estimates the cost before you send, shows which model Auto-pick would use, and prices the same message on Budget, Balanced and Premium
- **Price tiers:** Budget, Balanced and Premium, worked out per company from live prices, plus Free and Local
- **Per-reply cost and savings,** compared with the median Premium model
- **Top bar totals:** actual spend, Premium baseline, total saved and spend in the last 3 hours
- **3-hour spending cap:** at 70% of the cap Premium is turned off, and at 90% only Budget models run
- **Daily and monthly budgets:** a warning at 80%, Budget models only at 100% until midnight or the 1st
- **Savings report:** "This month: $3.20 spent, $41 saved vs Premium", plus today and all time
- **Price-drop alerts:** a note when a model gets 20%+ cheaper or a new one beats its tier
- **Context budget:** long chats send only the newest messages that fit your token budget and shorten very long older ones
- **Long-chat nudge:** one click starts a new chat seeded with a summary written by the cheapest available model
- **Usage page:** spend per day for the last 14 days, spend per model, tokens in and out, and price changes
- **OpenRouter credit:** the Credits button opens your balance page, and Settings shows your balance (when OpenRouter shares it) and your key's spending limit
- **Presets:** save a mode, model, short instruction and tier cap, and switch with one click

---

## 🔑 Models and keys

**One key covers everything.** An OpenRouter key unlocks every supported model, including free ones.

**Supported companies:** OpenAI (ChatGPT), Anthropic (Claude), Google (Gemini), DeepSeek, xAI (Grok), Mistral, Qwen, NVIDIA (Nemotron), Meta (Llama and Muse), Perplexity (Sonar), Moonshot (Kimi), Z.ai (GLM), MiniMax and Cohere (Command).

**Direct keys (optional):** add your own key for any of 14 providers to call them directly and skip the gateway fee. Keys are checked as you add them. You can also add any **custom OpenAI-compatible provider** by its address.

**Local models (desktop):** one-click setup for **Ollama** and **LM Studio**, or any local app at `http://localhost:PORT/v1`. No key, no cost, fully private.

**Live model list:** the catalog refreshes on its own (every 30 minutes by default), so new models show up without an app update.

---

## 💬 Chat experience

- **Streaming replies** with Markdown, tables and syntax-highlighted code with copy buttons
- **Stop** a reply mid-way (button or Esc) and keep what was written
- **Edit and resend** any message. Replies after it are replaced.
- **Personas:** pick a saved role per chat (Coding buddy, Editor, Teacher, or your own)
- **Prompt library:** type `/` for saved prompts like `/summarize`, `/fix-code`, `/eli5` and `/translate`, or add your own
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

- **Pinned chats** stay at the top
- **Folders** you can collapse, rename or remove
- **Tags** on any chat. Search `#tag` or click a tag to filter.
- **👻 Temporary chats** are never saved or backed up. Only their cost is recorded, so budgets stay right.
- **Search** across chat titles, tags and message text, with snippets of each match
- **Backup and restore** all chats as a JSON file (keys are never included)
- **Export** a single chat as Markdown or **PDF**
- **Auto-delete** chats older than a set number of days
- **Display:** font size (small, normal, large) and compact mode
- **Erase all data** in one click

---

## 📱 Android

- **Phone and tablet layouts:** stats, model pickers and modes get their own rows on narrow screens; tablets in landscape keep the chat list open
- **Update notice** in the app when a new APK is released
- **PDF export** saves a print-ready page you can share to Save as PDF
- Everything else works the same as desktop, except local models

---

## 🖥️ Desktop extras

- **System tray:** closing the window hides the app, and the tray menu reopens or quits it
- **Start with computer:** launches hidden in the tray (Windows and Linux)
- **Remembers** window size and position
- **Single instance:** opening it twice brings the existing window forward
- **Host allow-list:** direct-key calls can only reach known provider addresses. Custom addresses and local ports need your approval.
- **Auto-update** from this repo's releases

### ⌨️ Shortcuts

| Keys | Action |
|---|---|
| `Ctrl` + `N` | New chat |
| `Ctrl` + `K` | Search chats |
| `Ctrl` + `,` | Settings |
| `/` | Prompt library (at the start of a message) |
| `Ctrl` + `Enter` | Save an edited message |
| `Esc` | Stop the reply or close a window |

---

## 📱 Platforms

| Platform | Format | Status | Updates |
|---|---|---|---|
| Windows | Installer (.exe) | ✅ Ready | Automatic |
| Linux (incl. SteamOS) | AppImage | ✅ Ready | Automatic |
| Android (phones and tablets) | APK | ✅ Ready | In-app notice |
| Phone home screen | Web app | 🚧 Work in progress | On re-upload |

> 🚧 **The phone home-screen web app is still being tested.** Local models (Ollama, LM Studio) work on desktop only.

---

## 📦 Download

Get the latest build from **[Releases](../../releases/latest)**.

### Windows
1. Download `ShatteredSkiesAIHUB-Setup-x.x.x.exe`
2. Run it. If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the installer isn't code-signed).
3. Open **Settings**, paste your OpenRouter key (from openrouter.ai) or add a direct key, and start chatting. To try it at no cost, turn on **Include free models**, or add Ollama for local models.

### Android
1. On the phone, open **[Releases](../../releases/latest)** and download `ShatteredSkiesAIHUB-x.x.x.apk` under Assets. If Chrome warns about the file, tap **Download anyway**.
2. Tap the download (or find it in **Files › Downloads**).
3. If installing is blocked, tap **Settings** and turn on **Allow from this source** for Chrome or Files, then go back.
4. Tap **Install**. If Play Protect warns that the app is unrecognized, tap **More details › Install anyway** (it isn't on the Play Store).
5. Open the app, tap **Add key** and paste your OpenRouter key, or turn on **Include free models** in Settings to try it free.

The app checks for new versions once a day and offers the new APK in the app. Chats and settings carry over.

### Linux (incl. SteamOS)
1. Download `ShatteredSkiesAIHUB.AppImage`
2. Make it executable: right-click it, go to **Properties → Permissions** and turn on **Allow executing file as program** (or run `chmod +x ShatteredSkiesAIHUB.AppImage`)
3. Double-click it to run. If it doesn't start, install `libfuse2` (for example `sudo apt install libfuse2`), or run it with `--appimage-extract-and-run`.
4. **Steam Deck:** in Desktop Mode, add it to Steam with **Games → Add a Non-Steam Game** to launch it from Game Mode.

- **Tray icon on GNOME** needs a tray extension (such as AppIndicator); KDE and SteamOS show it already.
- **Auto-update** works when you launch the app from the AppImage file itself, not from an extracted copy.

---

## 🔒 Privacy

- API keys, chats, settings and images are stored **only on your device**
- No accounts, servers, analytics or tracking
- Requests go straight from your device to the AI provider you picked
- Local models never leave your computer
- Backups contain chats only, never keys or temporary chats
- PDF export runs offline, with no outside content loaded
- Free models may log prompts, so keep private data out of them

---

## 🔄 Updates

The desktop app checks this repo when it starts and every 6 hours. It downloads new versions in the background and shows **Restart now** when they're ready. If you choose Later, the update installs the next time you quit. Automatic checks can be turned off in **Settings → Updates**.

---

<div align="center">

This repository hosts release builds only.

🤖 **AI-assisted, not vibe-coded.** AI helped write the code. Every feature was planned, reviewed and tested by me.

**© 2026 Spears [Shattered Skies]. All rights reserved.**
No permission is granted to copy, modify, or distribute this software.

</div>
