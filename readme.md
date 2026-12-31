# 🤖 JARVIS — God Mode

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue?style=for-the-badge&logo=python)](https://python.org)
[![Gemini Live](https://img.shields.io/badge/AI-Gemini%20Live-green?style=for-the-badge&logo=google)](https://aistudio.google.com)
[![PyQt6](https://img.shields.io/badge/UI-PyQt6-purple?style=for-the-badge&logo=qt)](https://pypi.org/project/PyQt6/)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey?style=for-the-badge)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Nikhil](https://img.shields.io/badge/Created%20By-Nikhil-red?style=for-the-badge)](https://hemasatyanikhil.tech)

---

## 👑 Created Entirely by Nikhil — Sole Creator & BOSS

> **Nikhil** is the owner, creator, and ultimate authority of this entire JARVIS project.  
> Every line of code, every feature, every pixel — built by Nikhil, serving Nikhil.

| | |
|:---|:---|
| 🌐 **Portfolio** | [hemasatyanikhil.tech](https://hemasatyanikhil.tech) |
| 🔗 **Repository** | [Hema-Satya-Nikhil/Jarvis-Godmode](https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git) |
| 🎥 **YouTube** | [@Nikhil](https://www.youtube.com/@Nikhil) |
| 📸 **Instagram** | [@nikhil](https://www.instagram.com/nikhil) |

---

## 🌙 Current Context

**Date:** Thursday, 31 December 2026 → transitioning into **2027**  
**Time:** Night — JARVIS's HUD supports **dark/night themes** with live color theming, glow, scanlines, and parallax. The interface adapts to the hour, so as the year turns, JARVIS turns with it.

---

## 🎯 What is JARVIS?

JARVIS is a **real-time, voice-first personal AI assistant** that runs locally on your machine. It can hear, see, speak, and control your computer — all through natural voice conversation. Built on the **Gemini Live API** for ultra-low-latency native audio streaming, JARVIS delivers zero subscriptions and total digital autonomy.

### ✨ Highlights

| Feature | Description |
|---------|-------------|
| 🌙 **Night Mode** | Dark theme with live color theming, glow, scanlines, parallax — adapts to the hour |
| 🎙️ **Voice Conversation** | Ultra-low latency via Gemini Live API — any language, instant response |
| 🧠 **Computer Control** | Open/close apps, manage windows, volume, brightness, WiFi — all by voice |
| 🔍 **Web Search & Browser** | Multi-mode search (news, research, price, compare) + tab control |
| 📄 **File Processor** | Read, summarize, Q&A on PDFs, DOCX, images, spreadsheets |
| 🌤️ **Weather** | Real data from MET Norway + OpenStreetMap |
| 📊 **System Monitor** | CPU, RAM, GPU, temperature telemetry with voice alerts |
| 💾 **Memory** | Persistent personal facts, recallable on demand |
| ↩️ **Undo** | Reverse file and setting changes JARVIS made |
| 🛡️ **Confirmation Gate** | Irreversible actions require your button press |
| 📱 **Remote Dashboard** | Phone control via QR pairing on `http://localhost:8000` |
| 🎭 **Avatar** | Animated holographic head with real-time lip-sync |
| ⚡ **Local Engine** | Swap Gemini for your own STT + LLM + TTS (Ollama, Piper, etc.) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    JARVIS HUD (PyQt6)                       │
│  Arc Core • Avatar • Gauges • Log • Content Panel • Drawers │
└──────────────────────┬──────────────────────────────────────┘
                       │ Qt Main Thread
┌──────────────────────▼──────────────────────────────────────┐
│              main.py — Voice Session Manager                │
│  asyncio loop • Gemini Live • Audio I/O • Tool Dispatch     │
└──────────────────────┬──────────────────────────────────────┘
                       │ Worker Threads
    ┌──────────────────┼──────────────────┬─────────────────┐
    ▼                  ▼                  ▼                 ▼
┌──────────┐    ┌──────────┐      ┌──────────┐    ┌──────────┐
│ actions/ │    │ core/    │      │ plugins/ │    │ dashboard/│
│ Skills   │    │ Engine   │      │ Skills   │    │ FastAPI   │
└──────────┘    └──────────┘      └──────────┘    └──────────┘
    │                  │                  │                 │
    ▼                  ▼                  ▼                 ▼
┌──────────┐    ┌──────────┐      ┌──────────┐    ┌──────────┐
│  App     │    │ Gemini   │      │  User    │    │ Phone    │
│ Control  │    │ Live     │      │ Plugins  │    │ Browser  │
│ Web      │    │ Echo     │      │          │    │          │
│ Search   │    │ Guard    │      │          │    │          │
│ Files    │    │ Viseme   │      │          │    │          │
└──────────┘    └──────────┘      └──────────┘    └──────────┘
```

### Data Flow

1. **You speak** → audio goes to the Gemini Live session
2. **Model decides** which tool (if any) to call
3. **Tool runs** on a worker thread, returns `done` / `unverified` / `failed` / `ask` / `started`
4. **JARVIS speaks** the answer back through audio output
5. **Avatar lip-syncs** in real time using viseme extraction from the audio spectrum

---

## ⚡ Quick Start

### Prerequisites

- **Python 3.11 or 3.12**
- **Gemini API key** (free tier) — get one at [Google AI Studio](https://aistudio.google.com/app/apikey)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git
cd Jarvis-Godmode

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure your API key
# Create config/api_keys.json (see template below)

# 4. Run JARVIS
python main.py
```

Or use the setup script first (installs OS-specific extras):

```bash
python setup.py
python main.py
```

### 🔑 Configure API Key

Create `config/api_keys.json`:

```json
{
  "gemini_api_key": "YOUR_GEMINI_API_KEY_HERE",
  "assistant_name": "JARVIS",
  "user_name": "",
  "voice_name": "Puck",
  "wake_word_enabled": false,
  "push_to_talk_enabled": false,
  "thinking_enabled": false,
  "proactive_audio": true,
  "media_resolution": "medium",
  "morning_brief_enabled": true,
  "hud_style": "deck",
  "ui_scale": 0,
  "plugins_enabled": {},
  "plugin_config": {},
  "providers": {},
  "input_device": "",
  "output_device": "",
  "local_only": false
}
```

> ⚠️ **You must provide your own Gemini API key.** Without it, JARVIS cannot connect to the model. The key file is gitignored and never committed.

### How to Use

| Action | How |
|--------|-----|
| 🎤 **Voice** | Hold **Ctrl+Space** (push-to-talk) and speak |
| ⌨️ **Text** | Type commands in the GUI input area |
| 📱 **Dashboard** | Open `http://localhost:8000` in any browser for remote phone control |

---

## 📂 Project Structure

```
JARVIS-Godmode/
├── main.py              # Entry point — voice session manager
├── setup.py             # OS-specific dependency installer
├── ui.py                # HUD window (PyQt6)
├── readme.md            # This file
├── AGENTS.md            # Coding rules for contributors
├── LICENSE              # CC BY-NC 4.0
├── requirements.txt     # Python dependencies
├── config/              # Configuration (gitignored secrets)
├── gui/                 # HUD: theme, metrics, widgets, window, overlays
├── core/                # Engine: Gemini client, echo guard, viseme, etc.
├── actions/             # Skills: apps, web, files, weather, desktop, etc.
├── plugins/             # Drop-in Academy-style plugins
├── providers/           # Local STT/LLM/TTS engine pipeline
├── dashboard/           # FastAPI remote-control server
├── models/              # Face & hand model assets
├── locales/             # Language strings
└── agents/              # Agent definitions (general, researcher)
```

---

## 📋 Feature Status

| Feature | Status | Notes |
|---------|--------|-------|
| 3-D Reactor Core | ✅ Done | Software-rendered, no GPU |
| Holographic Avatar | ✅ Done | QPainter + numpy, no OpenGL |
| Deep Research Agent | ✅ Done | Quote-verified cited reports |
| Plugin System | ✅ Done | Drop `.py` into `plugins/` |
| Remote Dashboard | ✅ Done | FastAPI on port 8000 |
| Local Wake Word | ⚠️ Partial | `openwakeword` install required |
| Local TTS (Piper) | ⚠️ Partial | `piper-tts` install required |
| Local STT (Whisper) | ⚠️ Partial | `faster-whisper` install required |
| Face Lock Plugin | 🎓 Academy | Not in this repo |
| WhatsApp / Telegram / Gmail | 🎓 Academy | Not in this repo |
| YouTube on HUD | ⚠️ Partial | `yt-dlp` required |

---

## 🤝 Contributing

This is an **open-source project** created by Nikhil. Contributions are welcome!

### How to Contribute

1. **Fork** the repository
2. **Create a branch** for your feature or fix
3. **Make your changes** (follow threading rules in `AGENTS.md`)
4. **Test** — all Python files must compile and JARVIS must launch
5. **Submit a pull request**

### Areas Needing Help

- 🔌 Local engine providers (new STT/LLM/TTS backends)
- 🧩 Additional plugins (Academy-style skills)
- 🖥️ Dashboard UI improvements
- 🐧 Platform-specific fixes (Wayland, macOS permissions)
- 📝 Documentation and translations

### ⚠️ Code Rule

**Code in `actions/` and `plugins/` must never create or touch a Qt widget.** All UI updates go through thread-safe methods on the `player` (`JarvisUI`) object. See `AGENTS.md` for full rules.

---

## 🔑 The One Thing You Must Do

**Get a Gemini API key** at [Google AI Studio](https://aistudio.google.com/app/apikey) and put it in `config/api_keys.json`. That's the only external requirement to run JARVIS with full voice capability.

---

## 📄 License

**Copyright (c) 2026 Nikhil**

Licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

---

## 🏷️ Footer

**Built by Nikhil** — sole creator and BOSS of JARVIS  
🌐 Portfolio: [hemasatyanikhil.tech](https://hemasatyanikhil.tech)  
🔗 Open Source: [github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git](https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git)
