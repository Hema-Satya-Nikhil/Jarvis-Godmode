# ⚙️ JARVIS — God Mode
### The Ultimate Open-Source Personal AI Assistant — Created by Nikhil

> **Created entirely by Nikhil** — sole creator and BOSS of this project  
> 🌐 Portfolio: https://hemasatyanikhil.tech  
> 🔗 **Open Source:** https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git

---

## 🚀 What is JARVIS?

JARVIS is a real-time, voice-first personal AI assistant that runs **locally on your machine**. It can hear, see, speak, and control your computer — all through a natural voice conversation. Built on the Gemini Live API for ultra-low-latency native audio streaming, JARVIS delivers zero subscriptions and total digital autonomy.

## 🎯 How JARVIS Works

### Core Architecture

| Component | Role |
|-----------|------|
| **`main.py`** | Entry point. Holds the voice session on an asyncio event loop in a background thread. Manages the Gemini Live connection, audio I/O, tool dispatch, and the HUD window. |
| **`gui/` (PyQt6)** | The HUD window — lives on the Qt main thread. Displays the Arc Core, avatar, system gauges, activity log, content panel, and settings drawers. |
| **`actions/`** | Computer-control skills (open apps, web search, browser control, file processing, weather, reminders, desktop control, window management, etc.). Each skill self-describes via a `TOOL` dict and is auto-discovered at startup. |
| **`plugins/`** | Drop-in skill files. Academy-style plugins (WhatsApp, Telegram, Gmail, Face Lock, Gesture Control, etc.) load unchanged from this folder. |
| **`core/`** | Engine internals: Gemini client, echo guard, viseme/lip-sync, wake-word detection, system monitor, proactive routines, input lock, config manager, undo stack, confirmation gate. |
| **`providers/`** | Optional local engine pipeline: STT (Whisper), LLM (Ollama/LM Studio/llama.cpp/vLLM/OpenAI/Groq/etc.), TTS (Piper/system/ElevenLabs). Swappable via the UI without editing code. |
| **`dashboard/`** | FastAPI remote-control server on `http://localhost:8000` — control JARVIS from your phone via QR-code pairing. |

### Data Flow

1. You speak (or type) → audio/text goes to the Gemini Live session
2. The model decides which tool (if any) to call
3. The tool runs on a worker thread and returns a result (`done` / `unverified` / `failed` / `ask` / `started`)
4. JARVIS speaks the answer back through the audio output
5. The animated avatar lip-syncs in real time using viseme extraction from the audio spectrum

## ⚡ Quick Start

### Prerequisites
- Python 3.11 or 3.12
- A **Gemini API key** (free tier available) — get one at https://aistudio.google.com/app/apikey

### 1. Clone the repository
```bash
git clone https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git
cd Jarvis-Godmode
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure your API key
Create `config/api_keys.json` with your Gemini key:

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

> ⚠️ **You must provide your own Gemini API key.** Without it, JARVIS cannot connect to the model and will not start the voice session. The key file is gitignored and never committed.

### 4. Run JARVIS
```bash
python main.py
```

Or use the setup script first (installs OS-specific extras):
```bash
python setup.py
python main.py
```

### 5. Use it
- **Voice:** Hold **Ctrl+Space** (push-to-talk) and speak
- **Text:** Type commands in the GUI input area
- **Dashboard:** Open `http://localhost:8000` in any browser for remote phone control

## 🎛️ Features

- **Voice conversation** via Gemini Live API (ultra-low latency, any language)
- **Wake word:** "Hey Jarvis" (local detection, opt-in)
- **Push-to-talk:** Ctrl+Space global hotkey
- **Computer control:** Open/close apps, manage windows, volume, brightness, WiFi
- **Web search & browser control:** Multi-mode search (news, research, price, compare)
- **File processing:** Read, summarize, and Q&A on PDFs, DOCX, images, spreadsheets
- **Weather:** Real data from MET Norway + OpenStreetMap
- **System monitoring:** CPU, RAM, GPU, temperature telemetry with voice alerts
- **Background tasks & routines:** Scheduled briefings, check-ins, news watches
- **Memory:** Persistent personal facts, recallable on demand
- **Undo:** Reverse file and setting changes JARVIS made
- **Confirmation gate:** Irreversible actions require your button press
- **Remote dashboard:** Phone control via QR pairing on `localhost:8000`
- **Avatar:** Animated holographic head with real-time lip-sync
- **Local engine option:** Swap Gemini for your own STT + LLM + TTS (Ollama, Piper, etc.)

## 📋 Pending Implementations

The following features are planned or partially implemented and welcome contributions:

| Feature | Status | Notes |
|---------|--------|-------|
| Local wake-word model download | ⚠️ Partial | `openwakeword` install required; one-click from UI |
| Local TTS (Piper) | ⚠️ Partial | `piper-tts` install required; voices ~60 MB each |
| Local STT (Whisper) | ⚠️ Partial | `faster-whisper` install required; CPU-only |
| Face Lock plugin | ⚠️ Academy | Not in this repo; requires Academy membership |
| WhatsApp / Telegram / Gmail plugins | ⚠️ Academy | Not in this repo; requires Academy membership |
| YouTube video playback on HUD | ⚠️ Partial | `yt-dlp` required; direct URLs work |
| 3-D Reactor core | ✅ Done | Software-rendered, no GPU needed |
| Holographic avatar | ✅ Done | QPainter + numpy, no OpenGL |
| Deep research agent | ✅ Done | Quote-verified cited reports |
| Plugin system | ✅ Done | Drop `.py` into `plugins/` |
| Remote dashboard | ✅ Done | FastAPI on port 8000 |

## 🤝 Contributing

This is an **open-source project**. We welcome contributions from the community.

### How to contribute
1. **Fork** the repository
2. **Create a branch** for your feature or fix
3. **Make your changes** (follow the threading rules in `AGENTS.md`)
4. **Test** that all Python files compile and JARVIS launches
5. **Submit a pull request**

### Areas we especially need help with
- Local engine providers (new STT/LLM/TTS backends)
- Additional plugins (Academy-style skills)
- Dashboard UI improvements
- Platform-specific fixes (Wayland, macOS permissions)
- Documentation and translations

### Code rules (read before contributing)
See `AGENTS.md` — the most important rule: **code in `actions/` and `plugins/` must never create or touch a Qt widget.** All UI updates go through thread-safe methods on the `player` (`JarvisUI`) object.

## 🔑 Getting Started — The One Thing You Must Do

**Get a Gemini API key** at https://aistudio.google.com/app/apikey and put it in `config/api_keys.json`. That's the only external requirement to run JARVIS with full voice capability.

## 📄 License

Copyright (c) 2026 Nikhil

Licensed under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0).

---

**Built by Nikhil — portfolio: https://hemasatyanikhil.tech**  
**Open source: https://github.com/Hema-Satya-Nikhil/Jarvis-Godmode.git**
